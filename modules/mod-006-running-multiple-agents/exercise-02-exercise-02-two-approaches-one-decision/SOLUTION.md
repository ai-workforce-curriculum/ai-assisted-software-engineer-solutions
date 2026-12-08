# Exercise 02 — Two Approaches, One Decision: Reference Solution

## 1. Solution overview

The exercise asks the learner to run **two agents on the same problem with deliberately different approaches**, then make a **single decision** about which branch to keep. The pattern is sometimes called "A/B delegation" or "best-of-N"; the shape that matters here is *parallelism for quality, not throughput*.

This is a different move from partitioning (exercise-01). Partitioning splits disjoint work across agents; comparison runs the *same* work twice to reduce the risk of committing a plausibly-wrong solution. The two costs are different too:

- **Partitioning pays 1× wall-clock and N× tokens** to finish N independent slices.
- **Comparison pays 1× wall-clock and 2× tokens** and ends with at least one branch discarded. The discard is not waste — it is the cost of knowing which branch is actually good.

The decision at the end — the "one decision" in the title — is where the learner's judgment shows up. Two branches rarely come back such that one is a clear winner; the usual output is "approach A is cleaner but approach B handles the edge case correctly." A good answer names the dimensions ahead of time, scores both branches against those dimensions, and picks (or synthesizes) on the basis of the scores — not on the basis of which diff was read first or which was shorter.

This solution walks a worked example — asking two agents for competing approaches to a rate limiter — and then shows the decision structure. The example is illustrative; the structure (brief with pinned variation, dimension-first scoring, explicit synthesis-vs-pick decision) generalizes to any A/B delegation.

---

## 2. Worked answer or implementation

### 2.1 The incoming work (grounding)

> **Task.** Add rate limiting to the public-facing `POST /api/signup` endpoint. Cap it to 5 signup attempts per IP per hour. Over the limit returns HTTP 429 with a `Retry-After` header. The rate-limit state must survive a single-server restart.

Two approaches are plausible on paper:

- **Approach A — Postgres-backed counter.** Store the per-IP counter in a small `signup_rate_limits` table. Upsert on every attempt. Persists across restart by default. Cheap ops; one more table to maintain.
- **Approach B — Redis-backed sliding window.** Use the existing Redis instance (already in the stack for session storage) with a sliding-window counter. Faster under load; requires Redis to be up for the endpoint to work.

Neither is obviously wrong. That is the right shape for an A/B delegation — if one approach were clearly better, you would just pick it and delegate the single implementation.

### 2.2 The pair of briefs

The two briefs are identical except for one pinned variation. Everything else — the acceptance criteria, the constraints, the negative acceptance — stays byte-identical so the only axis of variation is the approach.

**Shared sections (used in both briefs).**

> **Task.** Add rate limiting to `POST /api/signup`: 5 attempts per IP per hour; over the limit returns 429 with `Retry-After: <seconds>`; state survives a one-server restart.
>
> **Behavior.**
> - The 1st through 5th request per IP per hour return the existing signup behavior.
> - The 6th+ return `429 Too Many Requests` with `Retry-After` set to the seconds until the window resets.
> - After the window rolls over, counting resets.
> - On infrastructure failure of the limiter backend, the handler must **fail closed** (return 503), never implicit-allow unlimited signups.
>
> **Constraints.**
> - No change to the response shape of the non-rate-limited success path.
> - No new infra component (both approaches use something already in the stack).
> - Rate-limit check must run before any DB write and before password hashing.
> - IP is read from `X-Forwarded-For`'s first value as already done elsewhere (`src/http/clientIp.ts`).
>
> **Acceptance.**
> 1. Integration test: 5 sequential POSTs from the same IP succeed; the 6th returns 429 with a plausible `Retry-After` value; after the window advance (test uses a clock-injection seam), a 7th succeeds.
> 2. Integration test: when the limiter backend is simulated as down, the 1st attempt returns 503, not 200.
> 3. Existing `/api/signup` tests remain green with no edits.
> 4. Load bench: `bench/signup_ratelimit.ts` reports p95 added latency ≤ 10 ms vs. baseline over 1000 iterations.

**Variation for Approach A.**

> **Constraint (A-specific).** Implement the limiter with a Postgres-backed counter. Add migration `migrations/00NN_signup_rate_limits.sql`. The limiter must share the existing `pg` pool from `src/db/pool.ts`. Do not call out to Redis.

**Variation for Approach B.**

> **Constraint (B-specific).** Implement the limiter with the existing Redis client from `src/cache/redis.ts`, using a sliding-window counter. Do not add new tables or write to Postgres for rate-limit state.

Each agent gets one of the two briefs. Each produces a branch. Both branches are expected to pass the shared acceptance criteria — that is the baseline for the comparison to be meaningful at all.

### 2.3 The decision dimensions (named *before* reading either branch)

The dimensions below are declared up front, before the agents return, and are shared by anyone judging the two branches. Declaring them first is critical: deciding after reading is how `aesthetic preference` masquerades as `engineering judgment`.

| Dimension | Why it matters here | How to measure |
|---|---|---|
| **Correctness under acceptance** | Baseline. A branch that doesn't pass acceptance is not in the running. | Run both branches' tests; both must be green. |
| **Fail-closed behavior** | Rate limiters that implicit-allow under failure turn into a compliance incident. | Turn off the backend in a local integration test; expect 503, not 200. |
| **Observability** | A rate limiter you cannot observe is a rate limiter that silently breaks. | `grep` for a counter / metric / structured log emission per decision. |
| **Operational cost to the oncall** | One more backing store = one more thing to monitor, one more thing to page on. | Count: new infra, new alerts, new runbook entries. |
| **Behavior under a retry storm** | Signup endpoints get retried by misbehaving clients; the limiter must not collapse. | `bench/signup_ratelimit.ts` at a 10× load burst; look for p99 collapse. |
| **Reviewability of the diff** | A diff that reviewers cannot hold in their head gets rubber-stamped. | Lines added, files touched, number of distinct concepts introduced. |
| **Reversibility** | If this is the wrong choice, we need to roll it back cheaply. | Is removal a one-line config flip, a migration undo, or a cross-cutting rewrite? |

Dimension weights are not uniform. For *this* endpoint (public-facing, infrequent, correctness-critical), fail-closed behavior and reviewability dominate; latency and throughput dominate for a hot path. The weights are part of what the learner declares.

### 2.4 The two branches (illustrative scorecard after return)

A plausible scorecard once both branches land. The specific scores depend on what the agents actually produce; the shape of the scorecard does not.

| Dimension | Approach A (Postgres) | Approach B (Redis) | Winner |
|---|---|---|---|
| Passes acceptance | ✅ | ✅ | Tie |
| Fail-closed | ✅ 503 on pool error | ⚠ 503 on connection refused, but agent swallowed a Redis `TimeoutError` into a log-and-allow path | **A** |
| Observability | 2 log lines + 1 metric | 1 metric | Tie |
| Operational cost | +1 table, +1 nightly cleanup job | 0 new infra (Redis already monitored) | **B** |
| Retry-storm behavior | p99 doubles under 10× burst due to row-level lock contention | p99 flat | **B** |
| Diff size | 184 lines, 4 files | 92 lines, 2 files | **B** |
| Reversibility | Requires migration rollback + code revert | Redis key TTL means code revert alone is enough | **B** |

### 2.5 The decision — pick, synthesize, or re-run

Given the scorecard, the honest decision is **synthesize**, not just pick. The logic:

- B is mostly stronger, but B's fail-closed failure is disqualifying on its own. Rate limiter that allows unlimited signups on Redis flake is worse than the status quo.
- A is fail-closed correctly but worse on latency and diff size.

Three possible moves, in increasing cost:

1. **Pick B, patch the fail-closed bug.** Cheapest. Redis branch's `catch` block that logs and allows is replaced with a `catch` that returns 503. The patch is a few lines. B then dominates A on every dimension that remains.
2. **Pick A.** Safe fallback. Accepts the latency and diff-size cost in exchange for not re-touching B. Worth doing if the reviewer is not confident the Redis error handling has only the one obvious bug and would rather re-ship the simpler implementation.
3. **Re-run B with a sharper brief.** If the Redis branch has multiple subtle issues (not just the fail-closed one), the better move is to go back to the agent with a brief that has the fail-closed failure mode stated as an explicit test case. More tokens, cleaner outcome.

The exercise's "one decision" is which of these three moves to pick, written down with one sentence of reasoning. For this scorecard: **pick move 1 — take B, patch the fail-closed bug, discard A.** The patch is small, the dimension win is decisive on everything except that one bug, and the reversibility advantage is worth keeping.

### 2.6 Decision rationale — the rules behind this pattern

**Rule 1: Pin the variation axis. Keep everything else byte-identical.**

The two briefs differ only in the approach. If you also vary the acceptance criteria, the model, the context package, or the temperature, you learn nothing about which approach is better — you only learn that two different inputs produced two different outputs. The whole point of comparison is to isolate one variable.

**Rule 2: Name the dimensions before reading the diffs.**

Post-hoc dimensions are rationalizations. If you declare dimensions after seeing the branches, you will (unconsciously) pick dimensions where the branch you already liked wins. The hard move is to write the scorecard header before either agent returns.

**Rule 3: Synthesize is a legitimate verdict.**

Beginners pick one and discard the other. Experienced reviewers notice when "approach B with one specific element from A" dominates both. This is *not* the same as "merge both branches" — synthesis is a small deliberate patch on top of the winner, not a `git merge` of two divergent trees. Picking and patching reads like "pick B, then add A's error handler" — a short follow-up commit, not a conflict-ridden merge.

**Rule 4: Re-running is a legitimate verdict too, and often the cheapest.**

If both branches have the same subtle flaw — because the shared brief did not warn about it — the fix is to patch the *brief*, not the branches. Re-running once with a sharper brief is almost always better than hand-patching two bad branches.

**Rule 5: Two is almost always the right N.**

Three agents on the same job triples the comparison cost and roughly doubles the chance that one branch is obviously best — but you were already going to find that with N=2. N=3 pays off only when the solution space is truly ambiguous (e.g., architecture-level design exercise). For an implementation decision like this one, N=2 is the default.

### 2.7 What this exercise is deliberately *not* teaching

- **Not: "run every job twice."** The 2× token cost is only worth paying when the decision is risky or the branches are genuinely likely to diverge in instructive ways. For a routine bug fix, delegate once.
- **Not: "best-of-N is a substitute for a good brief."** If the brief is weak, both branches will be weak in different ways. Comparison does not rescue a bad delegation; it amplifies a decent one.
- **Not: "the shorter diff always wins."** Diff size is *one* dimension. The Postgres branch was longer and also more correct on fail-closed. Weighting depends on the endpoint's risk profile.
- **Not: "the human is replaceable by a judge-agent."** A judge-agent can rank branches on measurable dimensions (tests green? diff size?) but cannot weight them against the business risk of the endpoint. The judge is you.

---

## 3. Validation steps

A reviewer evaluating a learner's A/B delegation should check:

1. **Are the two briefs byte-identical except for the approach constraint?** Any other difference (model, acceptance criteria, context) invalidates the comparison. The learner should be able to produce a `diff brief-A.md brief-B.md` that shows only the approach lines changing.
2. **Was a scorecard written before the branches came back?** Ask the learner to show the timestamp or commit of the scorecard header. If it was written after reading the diffs, it was rationalized, not designed.
3. **Does every dimension have a measurement, not just a label?** "Observability" is not a measurement; "per-decision structured log present" is. Dimensions without measurements become aesthetic.
4. **Is the verdict one of {pick A, pick B, synthesize, re-run}, with one sentence of reasoning?** Not two paragraphs. The decision is the hard part; the writeup should not be.
5. **If the verdict is synthesize, is the patch small and specific?** Synthesis that is "merge both PRs and sort it out" is a merge, not a synthesis. Legit synthesis names the exact element of the losing branch that gets grafted onto the winner, as a follow-up commit.
6. **If the verdict is re-run, does the new brief explicitly address what both branches got wrong?** Re-run with the same brief is wishful thinking. The fix is in the brief, not in hope.
7. **Is the discarded branch actually discarded?** Keeping a dead branch around "just in case" clutters the repo and invites someone to resurrect it later without context. Close the branch; reference it in the decision writeup if you want the audit trail.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. Max 14. Passing: ≥ 11.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Pinned variation axis** | Briefs diverge on multiple axes. | Briefs diverge on one axis but context differs. | Byte-identical except the approach constraint. |
| 2 | **Dimensions declared before reading** | Decided after seeing diffs. | Declared but editable. | Declared up front, measured, not re-weighted post-hoc. |
| 3 | **Dimensions are measurable** | All subjective. | Mix of measurable and subjective. | Every dimension has a check a second reviewer could repeat. |
| 4 | **Explicit verdict** | "Not sure." | "Pick one," no rationale. | One of {pick A, pick B, synthesize, re-run} + one sentence of why. |
| 5 | **Synthesis is small and named** (if applicable) | "Merge both." | "Take some of A." | Named element + follow-up commit size. |
| 6 | **Re-run has a sharper brief** (if applicable) | Same brief. | Mentions what to fix. | New brief explicitly covers what both branches missed. |
| 7 | **Discarded branch is closed** | Left dangling. | Branch kept, unused. | Closed with a link in the decision writeup. |

Immediate fail conditions:

- Briefs differed on more than one axis (comparison is uninterpretable).
- Scorecard dimensions invented after the diffs returned.
- Verdict is "both are fine, merge both."
- No verdict at all.

---

## 5. Common mistakes

- **Rationalizing a favorite.** Learners quietly pick a winner after reading the diffs, then invent dimensions that justify the choice. The guard is to write the scorecard header first and timestamp it.
- **Varying more than one axis.** The learner writes brief A for Postgres with 5 requests/hour acceptance and brief B for Redis with 10 requests/hour acceptance "to test both approaches at scale." Now the comparison tells you nothing. One axis only.
- **Treating diff size as the whole game.** Short diffs are nice. Short diffs that silently fail-closed-wrong are not nice. Diff size is a dimension, not the dimension.
- **Running both branches and then picking "neither" without a re-run brief.** If both branches fail, the fix is a sharper brief, not giving up. Re-run with explicit test cases for what both branches missed.
- **Picking B because B's agent "seemed smarter."** The agent is a tool. The judgment is on the diff, not on the diff's author. The learner should not know which model or session produced which branch while scoring (blind the names in the scorecard).
- **N=3 or N=5 by default.** Running more than two agents is expensive and usually redundant. Save N>2 for genuinely open-ended design exercises, not implementation choices.
- **Keeping the loser alive.** The discarded branch creates optionality that no one has time to maintain. Close it, link it in the decision writeup for audit.
- **Not re-reading the acceptance criteria during scoring.** If you declared fail-closed as an acceptance criterion, a branch that fails it is disqualified, full stop — not scored low on one dimension and passed anyway.
- **Confusing this with partitioning.** Partitioning (exercise-01) splits work across agents. Comparison runs the same work on multiple agents. Mixing the two in one plan — "agent A does the DB layer with approach X, agent B does the API layer with approach Y" — makes the comparison meaningless because the layers aren't comparable.

---

## 6. References

- Exercise brief: `lessons/mod-006-running-multiple-agents/exercises/exercise-02-exercise-02-two-approaches-one-decision.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-006-running-multiple-agents` in the learning repository — the three exercises distinguish three distinct concurrent-agent patterns: partition (throughput), comparison (quality), and background triage (asynchronous handoff).
- Companion exercise, same module: `exercise-01-exercise-01-partition-by-subsystem` — parallelism for throughput, not quality. Keeping these two patterns distinct is a module-level learning outcome.
- Previous module in the sequence: `mod-003-reviewing-ai-generated-code` (same solutions repo) — the review stance used to score each branch here is the same stance taught there; the only new move is doing it on *two* branches with pre-declared dimensions.
- NIST AI Risk Management Framework (AI RMF 1.0), *Measure 2.5* (reliability, accuracy, and robustness assessed and documented) and *Measure 2.7* (AI system security and resilience examined and documented), which frame the practice of running competing system instances and comparing them against pre-declared evaluation dimensions rather than a single pass: https://www.nist.gov/itl/ai-risk-management-framework

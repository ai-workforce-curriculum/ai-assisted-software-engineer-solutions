# Exercise 03 — Background Agent Triage: Reference Solution

## 1. Solution overview

The exercise asks the learner to **triage output from a background agent**: an agent that ran asynchronously while the learner was doing something else, and now its result — a branch, a report, a set of proposed diffs — is sitting in an inbox waiting for a decision. The learner must sort each returned artifact into one of a small set of verdicts, cheaply and quickly, so the inbox does not pile up.

Background delegation is a force multiplier only if triage is disciplined. The failure mode has a shape: an engineer kicks off four background agents in the morning, comes back after lunch to four PRs, and stalls — there is not enough time to review four PRs carefully, so either everything gets rubber-stamped (and bad diffs land) or nothing gets merged (and the background work was wasted). Both outcomes negate the point of the background pattern.

Triage is the move that keeps the inbox honest. For each returned artifact, three questions decide the verdict:

1. **Did the agent do the job that was briefed?** (If not → re-brief or discard.)
2. **Is the diff small enough and coherent enough to review in one sitting?** (If not → ask the agent to split it, or discard and re-run.)
3. **Does the proposed change pass the brief's acceptance checks, and does running them reveal anything the agent missed?** (If yes to the first and no to the second → merge. If anything else → send-back with a specific follow-up.)

Three verdicts fall out:

- **Merge.** The brief's acceptance checks pass; the diff is on-scope; the review in one sitting is honest, not rubber-stamped.
- **Send back with specific follow-up.** The right shape, but a known defect or missing piece the agent can fix in a second run.
- **Discard and re-run with a sharper brief.** The agent went off-scope, misunderstood the problem, or the diff is unreviewably large. Burn it and restart.

The exercise is not about writing better code — it is about building a muscle that sorts work-coming-back-at-you faster than it arrives. This solution works a representative inbox and then names the heuristic.

---

## 2. Worked answer or implementation

### 2.1 The inbox (grounding)

Four background agents were launched in the morning against four briefs. By the afternoon, four results are back. Each one is paraphrased below; in the real exercise, the specific tickets differ, but the triage categories and the diagnostic moves apply.

| # | Brief (paraphrased) | What came back |
|---|---|---|
| 1 | Fix the duplicate-signup race on `POST /api/signup`. | A 40-line PR adding a Postgres unique-constraint catch, tests, no infra changes. |
| 2 | Add a `role` column to users (migration + model only; no API, no UI). | A 900-line PR touching migrations, models, three handlers, two React pages, a new middleware. |
| 3 | Fix the flaky test `tests/test_billing.py::test_invoice_total`. | A 6-line PR that adds `@pytest.mark.flaky(reruns=3)` to the test. |
| 4 | Investigate a perf regression in `GET /api/reports`; produce a short report. | A 1200-word Markdown document naming three candidate causes, with repro commands for each. |

### 2.2 Verdicts

| # | Verdict | One-sentence driving reason |
|---|---|---|
| 1 | **Merge** | On-scope, small, tests pass, brief's acceptance met. |
| 2 | **Discard and re-run** | Scope exploded — the brief said DB only, the agent did DB + API + Web. |
| 3 | **Send back** | The "fix" is `@pytest.mark.flaky`; the brief explicitly forbade that class of fix. |
| 4 | **Merge (as a report)** | The artifact is a report, not a diff; the three candidates are concrete enough to pick one and brief the next step. |

### 2.3 Item 1 — Merge

**Diagnosis.** The brief asked for a server-side fix to the duplicate-signup race, forbade new infra, and required a specific integration test. The PR adds exactly one `INSERT ... ON CONFLICT` handler, one new test that fires two concurrent requests with the same email, and passes it. Diff is 40 lines, 2 files, on-scope. CI is green.

**Triage move.** Review in one sitting. If it holds up, merge. The review is not rubber-stamp territory because the diff is small enough to read line-by-line; the one subtle thing to check is whether the `ON CONFLICT` path still returns the shape the clients expect (`{ id, email, created_at }`), which the test asserts.

**Why not "send back with nits"?** Because the brief was met and the diff is readable. Perfect is the enemy of merged. Nits (comment wording, import ordering) are not worth burning an agent iteration on.

### 2.4 Item 2 — Discard and re-run

**Diagnosis.** The brief was narrow by design: *DB migration and ORM model only*. The returned diff touches middleware, handlers, and UI. Even if every one of those changes is independently fine, the scope-explosion itself is a fail state — the diff is not reviewable in one sitting, the review surface spans three subsystems with different reviewers, and the change couples work that was supposed to be partitioned (see exercise-01 of this module).

**Triage move.** Close the PR without merging. Re-brief the DB-only work with one additional constraint: *"Do not modify anything outside `src/db/` and `migrations/`. If the model change would appear to require a handler change, stop and surface it."* The API work and the UI work get their own briefs and their own agents.

**Why not merge the DB subset and discard the rest?** Because surgically extracting one subsystem from a 900-line diff is more expensive than re-running the agent. Also: the DB part was likely designed to work with the handlers the agent *also* wrote; split the diff and the DB part may stop making sense on its own. Burn-and-restart is cheaper and cleaner.

**Why not fix in place?** Because "fix in place" here means a human doing the work the agent was supposed to do. If you're going to hand-write the slice yourself, you don't need the agent; if you want the agent to produce the slice, you need to re-brief it correctly.

### 2.5 Item 3 — Send back

**Diagnosis.** The brief forbade `@pytest.mark.skip`, `@pytest.mark.xfail`, and any reruns decorator; it required a fix that addressed the underlying nondeterminism. The agent returned `@pytest.mark.flaky(reruns=3)`. This is the most common silent failure in flaky-test delegation: the agent took the easy wrong path because the test "passes" after reruns and the acceptance check — if it was weakly written — may even have been satisfied by the "it passes CI now" signal.

**Triage move.** Send back with the specific failure named: *"The fix must address the nondeterminism directly. `pytest-flaky` reruns are explicitly forbidden by the brief. The flakiness source is almost certainly floating-point rounding in `invoice_total` (see context in the original brief); fix that, not the test's retry policy. If the root cause is genuinely external to this test, surface that in a comment and stop."*

**Why not discard?** Because the agent was on the right test, the right file, the right scope — it just chose the wrong fix. One specific correction is cheaper than a full re-brief from scratch.

**Why not merge "for now" and open a follow-up?** Because flaky-test suppressions are the single worst "temporary fix" category — they last forever, and they hide regressions in the thing they were meant to flag. Merging the reruns PR converts a delegation failure into a long-term debt. Close the PR, re-run the agent with the correction.

### 2.6 Item 4 — Merge (as a report)

**Diagnosis.** The brief asked for an **investigation**, not a code change. The artifact is a Markdown document, not a diff, so "merge" here means something different: accept the report into the team's artifact store (docs, issue, decision log) and use it as input to the next brief.

The report names three candidate causes and gives a reproduction for each. That is exactly the shape of a good investigation output — it reduces the search space without committing to a specific fix (which is a different brief with different acceptance). A learner who tries to grade this on "does it fix the regression?" is applying the wrong rubric.

**Triage move.** Save the report, pick one candidate, brief the fix. If the learner is unsure which candidate to pick, that is a decision to surface — do not expect the background agent to also pick.

**Why not send back for "more detail"?** The report fits in one sitting, names three candidates, and gives repro commands for each. Asking for more is scope creep. The next brief is where detail goes, now that the search space is smaller.

### 2.7 The triage heuristic

A three-step funnel, applied per inbox item, in order. Spend a minute per item, not an hour.

**Step 1 — Did the agent do the job?**

- *Same scope as the brief, same artifact type as the brief* → continue to Step 2.
- *Wider scope* → **Discard and re-run** with a tighter forbidden-files list. Surgical rescue is almost always more expensive than a fresh run.
- *Wrong artifact type* (brief asked for a report, got a diff, or vice versa) → **Discard and re-run** with the artifact type pinned.
- *Narrower scope* (agent did a subset of the brief) → Treat as **send back** with "finish the rest," if the completed subset is coherent; otherwise discard.

**Step 2 — Is the diff reviewable?**

- *Yes — you can read it in one sitting and understand it* → continue to Step 3.
- *No — the diff is too big to review carefully* → **Discard and re-run** asking the agent to split. Do not merge an unreviewable diff; the review is the gate, and the gate cannot be a rubber stamp.

**Step 3 — Does the brief's acceptance pass, and does running it surface anything the agent missed?**

- *Passes and nothing surfaces* → **Merge.**
- *Passes but running the acceptance reveals a gap the brief should have specified* → **Send back** with the newly-identified acceptance item named explicitly; also patch the brief template so the next brief doesn't repeat the mistake.
- *Fails or is suspicious on a dimension the brief *did* specify* → **Send back** with that dimension named. If the agent fails the same dimension twice, that is the signal the brief is wrong (not the agent) and the correct move becomes **Discard and re-brief**.

### 2.8 Decision rationale — the rules behind the heuristic

**Rule 1: Triage first, review second.**

Walking the inbox and assigning verdicts should take minutes, not hours. Deep review only happens on items assigned the "merge" verdict. Attempting to review every returned branch to decide if it's worth reviewing is how an inbox swallows a day.

**Rule 2: Scope explosion is the dominant failure mode.**

When an agent returns something off-scope, the temptation is to "take what's useful and discard the rest." Resist it. Surgical extraction is slow, error-prone, and silently degrades the partition across the whole plan. Re-brief with tighter scope and run again.

**Rule 3: Send-back means one specific correction, named.**

"This isn't quite right, try again" is a non-brief. If the correction is not nameable in one sentence, the right move is discard-and-re-brief, not send-back.

**Rule 4: Reports and diffs get different rubrics.**

A diff is graded on *does the code work and is it on scope*. A report is graded on *does it reduce the search space for the next decision*. Mixing the rubrics (grading a report on "did it fix the bug?") produces the wrong verdict.

**Rule 5: If the brief is wrong, fix the brief.**

The second time an agent fails the same dimension, the issue is on the briefer, not the agent. Patching the brief is a one-time cost that pays off across every future run.

### 2.9 What this exercise is deliberately *not* teaching

- **Not: "always merge the small PR."** The duplicate-signup PR in item 1 merged because it was on-scope, small, *and* correct. Any of those three missing would change the verdict.
- **Not: "discard means the agent is bad."** Item 2 was discarded because the brief was too permissive, not because the agent was malfunctioning. The agent did a lot of work; it was the wrong work. The lesson is in the brief.
- **Not: "send-back is free."** Each send-back costs another agent iteration — tokens, wall-clock, and a second review pass. Two send-backs on the same item means the brief is wrong and the next move is discard-and-re-brief.
- **Not: "background delegation is a drop-in replacement for pairing."** Background agents work well for tasks where the brief is tight and the acceptance is unambiguous. Exploratory work, design decisions, and anything where "you'll know it when you see it" — stay at the keyboard.
- **Not: "rubber-stamp merging preserves velocity."** It converts a 4× speedup into a 0.5× speedup three weeks later when the regressions compound.

---

## 3. Validation steps

A reviewer evaluating a learner's triage of a background-agent inbox should check:

1. **Each inbox item has exactly one verdict.** Not "merge-ish." Not "merge with nits." One of {merge, send-back, discard}.
2. **Each verdict has a one-sentence driving reason.** Not three sentences, not a paragraph. The whole point of triage is speed; if the reasoning sprawls, the triager is reviewing, not triaging.
3. **At least one item should be "discard and re-run."** If every item is merged or sent back, the learner has no discard reflex — and the discard reflex is what prevents scope-explosion PRs from compounding across runs.
4. **Send-back items name one specific correction.** Not "try again." Not "clean this up." A sentence a second agent could act on verbatim.
5. **Reports are graded as reports, not as diffs.** A report that "didn't fix anything" is not a failed report — reports do not fix things. If the learner graded item 4 like a diff, send it back.
6. **The triage took minutes, not hours.** If the writeup is three pages per item, the exercise was misread. Terse is correct.
7. **Pattern-level signals are called out.** If two items failed the same way (both got reruns-flake "fixes," both exploded scope), the learner should name the brief-template fix that prevents it next time.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. Max 14. Passing: ≥ 11, with at least one "discard" verdict present.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **One verdict per item** | Hedged / multiple. | Named but inconsistent. | Exactly one of {merge, send-back, discard}, every item. |
| 2 | **One-sentence driving reason** | Missing or essay-length. | Three-sentence rationale. | Single sentence that names the critical factor. |
| 3 | **At least one "discard" present** | Zero. | One, but under-justified. | One or more, each tied to scope explosion or wrong artifact type. |
| 4 | **Send-back names the specific correction** | Vague. | Mentions what's wrong. | One-sentence directive a next-agent-run can execute on. |
| 5 | **Reports graded as reports** | Report graded as diff. | Report graded but rubric wobbles. | Report graded on search-space reduction, not on code change. |
| 6 | **Pattern-level signal called out** | Missed. | Noted. | Named with a brief-template or process fix. |
| 7 | **Triage is terse** | Three pages per item. | One page per item. | A paragraph per item or less. |

Immediate fail conditions:

- All items marked merge (no discard reflex).
- All items marked discard (cannot distinguish usable output from off-scope output).
- "Send back" with no specific correction.
- A reruns-flake "fix" merged.
- A 900-line off-scope PR merged on the theory that "most of it looked okay."

---

## 5. Common mistakes

- **Rubber-stamping the small PR.** A 40-line PR is *reviewable*, not *correct by virtue of being small*. The merge verdict still requires reading the diff and running the acceptance.
- **Surgically extracting the usable part of a scope-explosion PR.** Pulling the DB slice out of a 900-line DB+API+Web PR takes longer than re-running the agent with a tighter brief. Pick the cheaper move.
- **Sending back with a vague "try again."** The agent will do something very similar and come back a second time. If you cannot write the one-line correction, the real move is discard-and-re-brief.
- **Merging a reruns-flake fix because "the test is green now."** The test being green is the symptom the fix was supposed to address at the root. Merging the suppression hides the next related regression.
- **Reviewing a report as if it were a diff.** Reports do not pass tests, do not have CI, and do not fix bugs. The question for a report is *"did this reduce the next decision's search space?"*
- **Treating triage as a place to do careful review.** Triage decides which artifact is worth careful review. Doing careful review on every artifact is how the inbox becomes a backlog.
- **No pattern-level reflection.** If two agents both hallucinated the same pattern, that is a signal about the briefs or the context package, not about the agents. Patch upstream, not downstream.
- **Keeping discarded PRs open "just in case."** Close them. Open PRs invite someone to resurrect them later without the context that justified the discard.
- **Running more background agents when the inbox is already backed up.** Background delegation has a queue; the triage rate is the throttle. If the inbox is piling up, pause the launcher before you launch more.
- **Forgetting that the briefer is in the loop.** Background does not mean unsupervised; it means asynchronous. The acceptance check still has to run. The review still has to happen. The verdict still has to be deliberate.

---

## 6. References

- Exercise brief: `lessons/mod-006-running-multiple-agents/exercises/exercise-03-exercise-03-background-agent-triage.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-006-running-multiple-agents` in the learning repository — the three exercises together cover partitioning for throughput (exercise-01), comparison for quality (exercise-02), and asynchronous triage (this exercise).
- Companion exercise, same module: `exercise-01-exercise-01-partition-by-subsystem` — the scope-explosion failure mode in item 2 is the direct consequence of a partition that was not enforced in the brief; the two exercises reinforce each other.
- Companion exercise, prior module: `mod-002-writing-briefs-and-spec-driven-delegation/exercise-02-exercise-02-triage-five-weak-briefs` — the triage reflex practiced there (fix / rewrite / reject) is the same pedagogical move applied to inputs; this exercise applies it to outputs.
- NIST AI Risk Management Framework (AI RMF 1.0), *Manage 2.3* (plans, procedures, and controls for monitoring deployed AI systems) and *Manage 4.1* (post-deployment AI system monitoring plans implemented, including mechanisms for appeal and override), which frame the practice of reviewing AI-produced work before accepting it into the system of record: https://www.nist.gov/itl/ai-risk-management-framework

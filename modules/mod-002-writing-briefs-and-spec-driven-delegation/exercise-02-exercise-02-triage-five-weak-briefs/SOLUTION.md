# Exercise 02 — Triage Five Weak Briefs: Reference Solution

## 1. Solution overview

The exercise asks the learner to triage five weak briefs — not rewrite all five from scratch, but to decide, for each one, whether it can be **fixed in place**, needs a **full rewrite**, or should be **rejected and sent back to the requester**. This mirrors the real question an engineer faces when a ticket arrives in the backlog: is this brief something I can hand to an agent after a quick cleanup, or is the underlying work not yet understood well enough to delegate?

Triage is not the same as rewriting. Rewriting answers *"what would a good brief say?"* Triage answers *"should this brief exist at all in its current form?"* The judgment the exercise trains is cheap-vs-expensive:

- **Fix in place** is cheap. One or two targeted edits — add an acceptance check, name the file, forbid a dependency — and the brief can be delegated.
- **Rewrite** is medium-cost. The intent is clear but the brief is the wrong shape; it needs restructuring into the five-section format before anyone can act on it.
- **Reject** is expensive to the requester but cheap to you. The brief is not actually ready: the underlying decision has not been made, the scope spans multiple jobs, or the thing being asked for would cause harm. No amount of wording will fix it; the requester must come back with a different ask.

This solution walks through five representative weak briefs, assigns a triage verdict to each, and names the one specific thing that drove the verdict. The categories, verdicts, and reasoning are generalizable; the exact briefs in the learning file may differ, but the diagnostic moves apply.

---

## 2. Worked answer or implementation

### 2.1 Triage summary

| # | Brief (paraphrased) | Verdict | Driving reason |
|---|---|---|---|
| 1 | "Clean up the auth module." | **Reject** | No specific defect, capability, or structural change — this is a wish, not a job. |
| 2 | "Add a search bar to the dashboard." | **Fix in place** | Shape is right; needs scope, placement, and acceptance tightened. |
| 3 | "Make the API faster." | **Rewrite** | Real goal exists but the brief is prose; needs a target metric and a scope. |
| 4 | "Migrate us off library X to library Y across the whole codebase." | **Reject** (as currently written) | Scope spans multiple jobs with shared risk — decompose before delegating. |
| 5 | "Fix the flaky test in `test_billing.py`." | **Fix in place** | Narrow and local; just needs the reproduction and the no-skip constraint. |

### 2.2 Brief 1 — "Clean up the auth module."

**Verdict: Reject.**

**Diagnosis.** "Clean up" is not a task. The requester has looked at the auth module and come away with a vague feeling of discomfort, but has not identified a single concrete change. An agent handed this brief will do one of three things, none of them good: rename files, reshuffle imports, or rewrite into a different structure the author did not ask for. Each of these produces a diff that no reviewer can judge, because the brief did not say what "cleaner" was supposed to mean.

**Recommended action.** Send it back with a concrete question: *"Pick one concrete problem in `src/auth/` and file a brief about that one problem. Candidate framings: 'the session-expiry check is duplicated across four handlers' (refactor), 'session tokens leak into logs' (bug), 'we need to rotate signing keys' (feature). Which?"*

**Why not rewrite?** Because rewriting would require the triager to make the decision the requester owes. Doing so quietly invents a job and locks the requester out of the choice. Reject with specificity, not with "this is bad" — offer the shape a good brief could take.

### 2.3 Brief 2 — "Add a search bar to the dashboard."

**Verdict: Fix in place.**

**Diagnosis.** The genre is clear (feature), the surface is clear (dashboard), and a reader can roughly picture the end state. What is missing is cheap to add: *which* fields does the search query, *where* on the dashboard does the bar live, and *what* counts as a successful match. Those three questions can be answered with a 2–3 minute conversation; they do not require re-deciding anything.

**Minimal fixes (in place).**

- Add one sentence under task: *"Search by user name, user email, and organization name. Partial, case-insensitive substring match."*
- Add placement: *"Right-aligned in the dashboard header bar, same component family as the existing filter chip."*
- Add acceptance: *"Typing 'ali' in the search bar surfaces every user whose name or email contains 'ali' (case-insensitive) within 300 ms on a test dataset of 10k users."*
- Add constraint: *"Client-side filtering is fine for the current dashboard size; do not introduce a search backend."*

**Why not reject?** The author knows what they want; they just under-specified it. Rejecting would be theatre.

**Why not rewrite from scratch?** The shape is already right. Rewriting would be busywork and would signal to the requester that filing a short brief was a mistake — not the lesson you want to teach.

### 2.4 Brief 3 — "Make the API faster."

**Verdict: Rewrite.**

**Diagnosis.** There is a real problem underneath, but every clause is too loose to delegate. "The API" has fifty endpoints. "Faster" is unquantified. There is no latency target, no endpoint target, no workload profile, no acceptance check. An agent handed this will spend hours speculating, add a cache somewhere, and return a diff whose effect cannot be measured.

Unlike Brief 1, this one is *not* a wish — someone profiled the system and noticed something slow. But the brief as written buries that signal. The fix is not a few edits; the five-section structure needs to be built out from zero.

**Rewritten brief (illustrative).**

> **Task.** Reduce p95 server-side latency of `GET /api/reports` on the production workload shape from its current ~800 ms to under 300 ms.
>
> **Behavior.**
> - The endpoint continues to return the identical JSON shape and identical row ordering.
> - Behavior under filters is unchanged: all 14 filter query-string parameters continue to work with their current semantics.
>
> **Constraints.**
> - No change to the public API contract (query-string shape, response shape, status codes).
> - No change to the database schema. Indexes may be added.
> - No new infrastructure (no new cache service, no new queue). An in-process cache keyed per request is fine.
> - Measurement must use the existing `bench/reports_bench.py`, not a hand-rolled microbenchmark.
>
> **Acceptance.**
> 1. `python bench/reports_bench.py` reports p95 under 300 ms over 1000 iterations, against the production-shape fixture in `bench/fixtures/reports_prod.json`.
> 2. All existing `/api/reports` tests pass unchanged.
> 3. Explain plan on the primary query shows an index-backed scan, not a sequential scan.
> 4. Load-test replay against staging (`scripts/replay.py`) shows no regression on any other endpoint's p95.
>
> **Context.**
> - Handler: `src/api/reports.py`, function `list_reports`.
> - Current bottleneck (per profiling): the N+1 query in `src/reports/query.py::fetch_rows`, triggered when `include_org=true` is set.
> - Bench harness: `bench/reports_bench.py`; prod-shape fixture is already checked in.

**Why not fix in place?** Because the original brief had no scope, no target, no measurement, and no acceptance — i.e., no section of the five-section template existed. "Fixing in place" would be a full rewrite under a false label.

**Why not reject?** Because the intent *is* real — someone has data that the endpoint is slow. The job is well-defined once scoped; it just hasn't been scoped in writing. Rejecting a known-good job for lack of paperwork sends the wrong signal.

### 2.5 Brief 4 — "Migrate us off library X to library Y across the whole codebase."

**Verdict: Reject (as currently written) — decompose first.**

**Diagnosis.** This is three or four jobs pretending to be one. "Migrate across the whole codebase" bundles together: the API-boundary swap, the per-call-site conversion, the test rewrites, the type-definitions change, and the rollback plan if Y turns out to be worse than X. Each of those has different risk, different reviewers, and different acceptance. Handed to an agent as one job, the diff will span hundreds of files and nobody will review it carefully.

A big-bang migration brief fails even if the agent writes it perfectly, because a diff that large cannot be judged by a human.

**Recommended action.** Send back a decomposition proposal, not a rewrite. Something like:

> This isn't one brief; it's a program. Propose splitting into:
>
> 1. Introduce Y alongside X behind a thin internal adapter. Zero call sites migrate.
> 2. Migrate module A (smallest, lowest-risk) to call Y via the adapter; document any pattern changes needed.
> 3. Migrate module B using the pattern from (2).
> 4. …
> N. Remove X and the adapter.
>
> Each step is a separate brief and a separate review. We can delegate the per-module steps (2…N-1) to an agent once the adapter pattern is proven in (2).

**Why not just rewrite as-is?** Because the rewrite would still be one unreviewable brief. Rewriting cannot fix "scope that spans multiple reviews."

**Why not fix in place?** Same reason — the problem is scope, not wording.

**When would this be delegable?** Only after (1) is done and a pattern is proven. That is a planning move, not a wordsmithing move.

### 2.6 Brief 5 — "Fix the flaky test in `test_billing.py`."

**Verdict: Fix in place.**

**Diagnosis.** The scope is narrow (one file), the artifact is named, and the goal is observable (test stops being flaky). What is missing is small: which test, how flakiness is being measured, and — critically — the constraint that the fix must not be `@pytest.mark.skip`.

**Minimal fixes (in place).**

- Name the specific test: *"Fix the flaky test `tests/test_billing.py::test_invoice_total_rounds_correctly`."*
- Add a reproduction: *"The test fails ~1 in 20 runs on CI; reproduces locally with `pytest -p no:randomly tests/test_billing.py::test_invoice_total_rounds_correctly --count 50` (pytest-repeat). The failure is an off-by-one cent."*
- Add acceptance: *"Run the test 100 times locally (`pytest --count 100 …`) with zero failures; 20 consecutive green CI runs on the test branch."*
- Add the critical constraint: *"The fix must address the underlying nondeterminism (floating-point rounding, time-of-day dependency, or test isolation). Skipping, marking `xfail`, or widening the assertion tolerance are not acceptable fixes."*

The last point is the one that most often gets left out of flaky-test briefs, and it is the one that most often matters. Without it, an agent will cheerfully add `@pytest.mark.flaky(reruns=3)` and call it done.

**Why not reject?** Because the job is clear and localized.

**Why not rewrite?** Because the structure is already right; you're adding ingredients, not re-cooking.

### 2.7 Decision rationale — the triage heuristic

The pattern across these five decisions is a two-question funnel:

**Question 1: Is there a single, specific job here at all?**

- If no — if the brief is a mood ("clean up," "improve") or a program that spans multiple reviewable chunks — the answer is **reject**. No amount of rewriting creates a job where one doesn't exist.
- If yes, go to question 2.

**Question 2: Does the brief, as written, already have the right shape?**

- If yes but some fields are missing — **fix in place**. Add the missing ingredients and go.
- If no — the real job is buried under prose, or the structure is wrong — **rewrite** into the five-section template.

Two-question funnel, three verdicts. The verdict should drop out in under a minute per brief; triage is not the place to spend an hour.

---

## 3. Validation steps

A reviewer evaluating a learner's triage of five briefs should check:

1. **Each verdict is one of {fix, rewrite, reject}.** A verdict like "maybe fix, maybe rewrite" means the learner did not actually triage.
2. **Each verdict comes with a one-sentence driving reason.** Not three sentences — one. If the learner cannot compress the reason to a sentence, the verdict is not sharp enough.
3. **Reject verdicts include a suggested next move for the requester.** Rejecting with no path forward is just "no," which is unhelpful. Good rejects say "come back with X."
4. **Fix-in-place verdicts include the actual proposed edits.** Not "add acceptance criteria" but the specific acceptance sentence the learner would add. Triage that cannot show its work is just taste.
5. **Rewrite verdicts include the five-section rewrite.** Rewriting is the medium-cost verdict; if the learner marked a brief for rewrite and then did not rewrite it, they chose the wrong verdict.
6. **At least one reject appears.** If the learner thinks all five weak briefs are rescuable, they haven't learned the hardest lesson of the exercise — that some briefs should not be delegated at all.
7. **Verdicts match the brief shape, not personal preference.** A refactor brief that is well-shaped but boring is still a "fix in place," not a "rewrite." The verdict is about the brief, not about whether the triager finds the work interesting.

---

## 4. Rubric or review checklist

Score per brief: 0 / 1 / 2 on verdict quality; 0 / 1 / 2 on reasoning quality. Max per brief: 4. Max across five briefs: 20. Passing: ≥ 16, with at least one "reject" verdict present.

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| **Verdict** | Hedged or missing. | A verdict but not well-matched to the brief. | Clear verdict matched to the shape of the problem. |
| **Reasoning** | "Because it's bad." | Names one gap. | Names the *driving* reason (why this verdict and not either of the other two). |

Additional pass/fail criteria across the submission:

- **Pass requires at least one "reject"** with a specific path back for the requester.
- **Pass requires at least one "fix in place"** that shows the actual edits proposed, not a summary.
- **Pass requires at least one "rewrite"** that produces a full five-section brief.

Immediate fail conditions:

- All five briefs rated "fix in place" (the learner has no reject reflex).
- All five briefs rated "reject" (the learner cannot distinguish an under-specified brief from an unsalvageable one).
- No specific edits or rewrites shown — only verdicts.

---

## 5. Common mistakes

- **Rewriting every brief.** Learners who are good at writing briefs want to show off; they rewrite all five. This defeats the exercise. The skill being trained is deciding what to spend rewriting energy on — not demonstrating that you can rewrite.
- **Rejecting weak-but-rescuable briefs.** Sending back a brief for lacking a single acceptance line signals to the requester that filing briefs is a losing proposition. Reserve "reject" for briefs that are not actually jobs.
- **Fixing in place when the structure is wrong.** If every section of the five-section template is empty, you are not editing — you are writing from scratch. That is a rewrite, not a fix.
- **Not noticing scope-that-spans-reviews.** Big-bang migrations are the classic trap. A brief can be beautifully written and still be too large to review. Size is a triage signal.
- **Rejecting without a path forward.** "This is too vague, send back" is not triage; it is punting. Good rejects name the specific decision the requester still owes.
- **Triaging on aesthetic preference, not shape.** "I don't like this feature" is not a triage criterion. "This brief has no acceptance" is.
- **Skipping the 'driving reason'.** The sentence "this verdict and not either of the other two" forces the learner to think about the alternatives. Without it, verdicts are stated rather than reasoned.
- **Treating 'flaky test' briefs as low-stakes.** Flaky-test briefs that forget to forbid `@skip` are the single most common silent failure in this exercise. The agent does the easy wrong thing and the brief author never notices.

---

## 6. References

- Exercise brief: `lessons/mod-002-writing-briefs-and-spec-driven-delegation/exercises/exercise-02-exercise-02-triage-five-weak-briefs.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning) — supplies the specific five briefs; triage categories (fix / rewrite / reject) and the two-question funnel apply regardless of which five briefs ship.
- Companion exercise, same module: `exercise-01-exercise-01-brief-three-genres` (same solutions repo) — the three-genre briefs are the shape that "fix in place" and "rewrite" verdicts aim at.
- Module overview: `mod-002-writing-briefs-and-spec-driven-delegation` in the learning repository — introduces the five-section brief template referenced throughout this triage.
- NIST AI Risk Management Framework (AI RMF 1.0), *Govern 1.6*, which frames the practice of documenting intended behavior and acceptance before running an AI system on a task — and, by extension, the practice of refusing to run the system on work that is not ready: https://www.nist.gov/itl/ai-risk-management-framework

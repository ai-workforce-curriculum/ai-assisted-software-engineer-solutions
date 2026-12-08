# Exercise 01 — Loop Decision Rubric: Reference Solution

## 1. Solution overview

The exercise asks the learner to produce a **loop decision rubric**: a short, portable instrument that answers one question every time a task lands on the desk — *do I drive this from the keyboard, or do I hand it to the agent loop?* The rubric has to be fast enough to run in under a minute (otherwise it costs more than the decision is worth), specific enough that two engineers scoring the same task reach the same answer, and honest enough to recommend "keyboard" when the loop would be the more fun but slower path.

A strong answer produces three things:

1. A **small, named set of decision factors** — fewer than ten, each with a short definition and a concrete signal you can observe in under a minute.
2. A **scored rubric** — each factor contributes to a composite score with an explicit cutoff for "loop," "keyboard," or "split."
3. A **worked set of calibrations** — three to five real-looking tasks scored against the rubric with the decision annotated, so a reader can see how the instrument behaves on edge cases.

The rubric below is deliberately generic across stacks and domains. The learner is expected to copy it, rename a factor or two, and keep it checked into their own repo as `docs/loop-rubric.md`. The goal is not a universal law; it is a *shared decision aid* within one team.

The decision frame draws on the NIST AI Risk Management Framework (AI RMF 1.0) — in particular *Govern 1.2* ("The characteristics of trustworthy AI are integrated into organizational policies") and *Map 3* ("AI capabilities, targeted usage, goals, and expected benefits and costs are understood"). The rubric is the Map-3 artifact for a single task: a documented understanding of expected benefits and costs *before* work starts.

---

## 2. Worked answer or implementation

### 2.1 The seven decision factors

Each factor is a 0 / 1 / 2 score. 0 argues for the keyboard. 2 argues for the loop. 1 is neutral. The rubric is deliberately short — seven factors is the ceiling at which a working engineer will actually fill it out instead of skipping it.

| # | Factor | 0 — keyboard | 1 — mixed | 2 — loop |
|---|---|---|---|---|
| 1 | **Specifiability.** Can I write a brief the agent could follow without me watching? | I would have to supervise every step; the spec is the work. | I can write *most* of the brief; a few decisions have to happen in context. | I can write a brief in a paragraph and the acceptance criteria write themselves. |
| 2 | **Verifiability.** Can I check the result in less time than it takes to do it myself? | The only way to know it's right is to redo it. | Tests cover the golden path; I still have to read the diff carefully for edge cases. | A test, a linter, a type-check, or a visible run-through tells me pass/fail in a minute. |
| 3 | **Reversibility.** If the agent does the wrong thing, how expensive is unwinding it? | Irreversible side effects (prod data, public release, external message). | Reversible with effort (migration, dependency bump, large refactor). | Fully contained to a branch I can throw away. |
| 4 | **Blast radius.** Who else is affected by a wrong answer? | A customer, a teammate on call, a public API. | A teammate who will read tomorrow's PR. | Only me; untracked worktree or scratch branch. |
| 5 | **Pattern fit.** Is this a shape the agent has done many times? | Novel to the agent's training window, or the project's idiom diverges. | A familiar shape used in an unfamiliar way. | The agent has done this exact shape a thousand times (CRUD endpoint, test backfill, type narrowing, typo fix). |
| 6 | **Context cost.** How much of this project's state does the agent need in its head to be useful? | More than fits comfortably in one briefing; requires repeated clarification. | A handful of files, one or two conventions, one subsystem's shape. | Self-contained; the brief and the open file are enough. |
| 7 | **Keyboard cost.** How long would it take me to just type the fix? | Under 15 minutes end-to-end. | 15–60 minutes. | More than an hour, or it's night and I'd rather supervise than type. |

**Composite score.** Sum the seven values. Max 14, min 0.

| Range | Recommendation |
|---|---|
| **10–14** | Loop. Delegate to the agent with a brief; review the diff before merge. |
| **6–9** | Split. Decompose the task; loop the sub-tasks that score high and keyboard the ones that score low. |
| **0–5** | Keyboard. The agent's cost exceeds its contribution for this task. |

The cutoff numbers are calibrated on the assumption that the median task you face scores ~8 (mixed). Teams whose tasks skew smaller or whose agent is weaker should lift the "Loop" threshold; teams whose tasks skew larger or whose agent is stronger should lower it. The *shape* of the rubric is portable; the thresholds are per-team.

### 2.2 Worked calibrations

Five realistic tasks, each scored. The scores are not the point — the *reasoning per factor* is the point.

**Task A — "Rename `customerId` to `accountId` across the codebase."**

| Factor | Score | Note |
|---|---|---|
| Specifiability | 2 | Brief is one sentence; acceptance is "tests and type-check still green." |
| Verifiability | 2 | Type-check and tests tell you in a minute. |
| Reversibility | 2 | Branch; revert if wrong. |
| Blast radius | 2 | Only me, before review. |
| Pattern fit | 2 | Mechanical rename; done a million times. |
| Context cost | 1 | Needs to understand which `customerId` means "account" vs. the CRM customer (two usages). |
| Keyboard cost | 1 | Doable by hand in 30 min; tedious. |

**Total: 12 → Loop.** This is the archetypal case for delegation. Fully specifiable, verifiable, reversible; the only non-trivial factor is disambiguating two usages and the agent can ask.

**Task B — "Fix flaky test `test_checkout_webhook_retry`."**

| Factor | Score | Note |
|---|---|---|
| Specifiability | 0 | The spec is "figure out why it's flaky" — the investigation *is* the task. |
| Verifiability | 1 | Can confirm the test passes 100× in a row; cannot confirm the *root cause* was fixed. |
| Reversibility | 2 | Branch; revert if the fix was wrong. |
| Blast radius | 1 | A wrong fix hides a real bug; shipped, that could burn a teammate. |
| Pattern fit | 1 | Agents are passable at flaky tests; often mask the symptom with `sleep()`. |
| Context cost | 2 | Needs the webhook handler, the retry policy, the test helper, the clock seam. |
| Keyboard cost | 1 | 30–45 min of investigation for an experienced engineer. |

**Total: 8 → Split.** Loop the first pass ("read these four files and tell me the three most likely root causes"). Then keyboard the decision about which one to fix and whether the fix is cosmetic or real. This is the pattern mod-005 (decomposition) is built around.

**Task C — "Rotate the Stripe webhook signing secret in production."**

| Factor | Score | Note |
|---|---|---|
| Specifiability | 2 | There's a runbook. |
| Verifiability | 2 | Webhook events either validate or don't. |
| Reversibility | 0 | Production secret; a wrong rotation drops real webhooks. |
| Blast radius | 0 | A customer sees it. |
| Pattern fit | 1 | Agents can edit the config file, but the rotation is a human runbook. |
| Context cost | 1 | Needs to know where the secret is read from (two services). |
| Keyboard cost | 2 | Rotation window plus verification is 20–30 min across two consoles. |

**Total: 8 → Split.** The *editing* can be loop (update the two config files, open a PR). The *rotation* itself — the T4 action in the blast-radius map from [mod-007 exercise 01](../../mod-007-secure-use-of-coding-agents/exercise-01-exercise-01-blast-radius-map/SOLUTION.md) — is keyboard-and-human. Delegate the reversible half; keep the irreversible half.

**Task D — "Why is the dashboard P95 up from 300ms to 1.4s since Tuesday?"**

| Factor | Score | Note |
|---|---|---|
| Specifiability | 0 | Investigation is the work. |
| Verifiability | 1 | You can confirm a fix brings P95 back, not that a given hypothesis is "correct." |
| Reversibility | 1 | A code fix is reversible; a hypothesis is already consumed attention. |
| Blast radius | 1 | A wrong fix shipped to prod is customer-visible. |
| Pattern fit | 1 | Agents can grep logs; cannot infer "probably the index invalidation from the Tuesday migration." |
| Context cost | 0 | Needs the whole dashboard query path plus recent deploys plus the DB access pattern. |
| Keyboard cost | 0 | 2+ hours; the investigation builds model for the next time, too. |

**Total: 4 → Keyboard.** Open-ended performance investigation is the shape that most consistently defeats delegation. Consider using the agent as a *tool* (grep these 500 lines of logs for timestamps aligned to deploys), not as a *driver*.

**Task E — "Write unit tests for the new `discountCode.parse()` function."**

| Factor | Score | Note |
|---|---|---|
| Specifiability | 2 | Function signature + the discount-code grammar is the spec. |
| Verifiability | 2 | Tests either pass against a correct impl or they don't; mutation testing can audit coverage. |
| Reversibility | 2 | Test file; delete if wrong. |
| Blast radius | 2 | Self-contained. |
| Pattern fit | 2 | Backfilling tests is the agent's strongest shape. |
| Context cost | 1 | Needs the function and the type definitions; one or two files. |
| Keyboard cost | 1 | 20–40 min of boilerplate. |

**Total: 12 → Loop.** This is a textbook case. The agent's weakness here is *writing tests that describe the implementation instead of the behavior*; the brief should name the behavior separately from the function body.

### 2.3 Decision rationale — why these factors and not others?

Three questions have to be answered every time the rubric is used: *can the agent take this on at all?* (factors 1 and 5), *can I catch it if it goes wrong?* (factors 2, 3, and 4), and *is it worth the overhead?* (factors 6 and 7). Every factor earns its slot by being the cheapest observable signal for one of those three questions.

Four candidates were considered and rejected:

- **"Agent confidence."** Rejected: the agent's self-reported confidence is uncorrelated with correctness in the shapes that fool it (prompt injection, hallucinated APIs, subtly wrong conversions).
- **"Task size in lines."** Rejected: proxy for several other factors already in the rubric and badly biased against "small but subtle" tasks (the webhook flaky test is ~5 lines; it scores Split).
- **"Risk of hallucination."** Rejected: redundant with Pattern Fit and Verifiability; adding a factor that requires an expert judgment ("is this model likely to hallucinate here?") defeats the "under a minute" constraint.
- **"How much I enjoy typing this."** Rejected on reflection. Keyboard Cost catches the duration; delegating well-understood tedium is not a vice.

The rubric also deliberately **omits a cost-per-token axis**. Tokens are measured in exercise 02; folding them into the factor list makes the rubric longer without changing most decisions. Teams for which per-task token cost is a live constraint should add it as an eighth factor.

### 2.4 Running the rubric in practice

Three operational notes carry the rubric from a document to a habit:

- **Score in your head unless you disagree with yourself.** The rubric is a mental model, not a form. The moment your initial gut call (loop vs. keyboard) conflicts with the sum, pull out the table, score, and surface the disagreement.
- **Score before the agent, not after.** Scoring after the loop started is confirmation bias. Pre-register the decision — if the rubric said keyboard and you looped anyway, exercise 02's retrospective will catch it.
- **Name the split at the factor level.** When the rubric lands in Split, the useful thing is not "I'll split it" — it's "factor 1 is 0 so I keep the investigation; factor 2 is 2 so I loop the mechanical change." That maps directly to the decomposition pattern from mod-005.

The rubric composes with the artifacts from earlier modules:

- Exercise 02 of this module is the *retrospective* against this *prospective* decision — it measures whether the rubric was right.
- Exercise 03 of this module ("abandon and switch") is the *mid-loop* decision — it recovers from a rubric that was right at T=0 but wrong at T=20 minutes.
- The blast-radius map from mod-007 is the ceiling on factors 3 and 4 — a task that the map shows cannot be bounded is a keyboard task regardless of its other scores.

---

## 3. Validation steps

A reviewer evaluating a learner's rubric walks these checks in order:

1. **Factor count is small.** Seven ± two. More than nine and the rubric will not survive contact with a real workday.
2. **Every factor has an observable signal.** Open the factor and ask the learner "what do I look at to score this?" If the answer is "it depends," the factor is not actionable.
3. **Factors are not redundant.** Pair up factors; if two factors always move together on the learner's calibration tasks, collapse them.
4. **The rubric produces a decision, not a description.** A rubric that scores a task and then says "consider the context" has not made a decision. The composite score must map to loop / split / keyboard with no additional reasoning.
5. **Calibration tasks span the three recommendations.** At least one worked task per bucket. A rubric that only shows "loop" examples cannot be trusted on keyboard-recommended tasks.
6. **Split tasks name the split.** For every Split, the learner says which sub-task is loop and which is keyboard. "Split" without a split plan is just indecision.
7. **Irreversibility floors the score.** Any task with a 0 in factor 3 (Reversibility) or factor 4 (Blast Radius) is either Keyboard or Split, regardless of how high the other factors score. A rubric that recommends Loop on a prod-reaching task has a weighting bug.
8. **Thresholds are owned.** The learner has stated the 10 / 6 / 0 cutoffs explicitly and justified any deviation from the reference.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. 10/14 passes.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Factor set is minimal and distinct** | More than ten factors or significant overlap. | Reasonable set, one or two redundancies. | 5–8 factors, each with a distinct observable signal. |
| 2 | **Factors cover the three decision questions** | Only covers "can the agent do it?" (capability). | Covers capability + verifiability, omits overhead. | Capability, verifiability, overhead — all three are represented. |
| 3 | **Scoring produces a decision** | Rubric ends with "it depends." | Produces a recommendation with free-text caveats. | Composite score maps deterministically to loop / split / keyboard. |
| 4 | **Irreversibility floors the result** | A task with real blast radius can still score Loop. | Soft guidance only. | Any 0 in reversibility/blast-radius forces Split or Keyboard. |
| 5 | **Calibrations span all three buckets** | Only one bucket represented. | Two of three. | At least one worked example in each of Loop, Split, Keyboard. |
| 6 | **Splits are concrete** | "Split it somehow." | Splits named at task level. | Splits named at factor level — "factor 1 is 0 so … , factor 2 is 2 so …". |
| 7 | **Thresholds are owned** | Numbers copied from the reference with no reflection. | Numbers used with a one-line justification. | Thresholds justified against the team's task-size distribution and agent strength. |

Immediate fails (any one fails the submission):

- No cutoff at all — the rubric scores but does not decide.
- "Agent self-confidence" used as a scored factor.
- Loop recommended on a task with irreversible side effects.
- Fewer than three calibration tasks, or calibrations that all land in the same bucket.
- Rubric takes longer than the task itself. A rubric must be cheaper than a wrong delegation.

---

## 5. Common mistakes

- **Too many factors.** A ten-factor rubric is a form, not a tool. The learner will skip it under pressure. Keep it under nine.
- **Collapsing verifiability into reversibility.** They are different: a reversible task can still be unverifiable (you can undo the change, but you don't know whether to), and a verifiable task can be irreversible (you can prove it worked, but the damage if it hadn't would be real).
- **Scoring after the fact.** A rubric used after the loop is a rationalization engine. Pre-register the decision; audit it in exercise 02.
- **"Keyboard cost = 0" treated as decisive.** A ten-minute task is often cheap enough to type regardless of other factors. The rubric should recommend Keyboard on tiny tasks even when the other factors argue for Loop.
- **Missing the Split bucket.** A binary rubric (Loop / Keyboard) loses the most valuable move: delegating the mechanical half and keeping the judgment half. Half the real-world answers live here.
- **Agent affinity bias.** The rubric was built while in a honeymoon period with a new tool and over-weights Loop. A good rubric produces Keyboard calls regularly; if yours never does, re-score last week's tasks and look at the delta.
- **Treating "I don't know how to specify this" as a Loop problem.** Specifiability is factor 1 for a reason. If you can't write the brief, delegating to an agent that reads the brief will not help.
- **Confusing "the agent can try" with "the agent can finish."** Pattern Fit is about *completion*, not *attempt*. Agents attempt almost anything; the rubric rewards shapes they finish correctly.
- **No "two humans" exception.** Some tasks look ideal for the loop but touch shared production state (T4 in the blast-radius map). The rubric must float those back to Keyboard or Split regardless of score, or defer to the blast-radius map as an overriding gate.

---

## 6. References

- Exercise brief: `lessons/mod-008-the-keyboard-back-judgment/exercises/exercise-01-exercise-01-loop-decision-rubric.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-008-the-keyboard-back-judgment` in the learning repository — introduces the "keyboard-back judgment," the costs the loop actually pays, and the split between prospective (this exercise), retrospective (exercise 02), and mid-loop (exercise 03) decisions.
- Companion exercise: `mod-008-the-keyboard-back-judgment/exercise-02-exercise-02-cost-your-last-five-tasks` (same solutions repo) — retrospective cost accounting that calibrates the rubric's thresholds against actual task history.
- Companion exercise: `mod-008-the-keyboard-back-judgment/exercise-03-exercise-03-abandon-and-switch` (same solutions repo) — the mid-loop "abandon" criteria that recover when the prospective rubric's call turns out wrong.
- Related module: `mod-005-decomposing-larger-work-for-agents` in the learning repository — the decomposition pattern that the Split recommendation maps to.
- Related solution: `mod-007-secure-use-of-coding-agents/exercise-01-exercise-01-blast-radius-map` (same solutions repo) — the tiered blast-radius ceiling that overrides the rubric's score on T4-reaching tasks.
- NIST AI Risk Management Framework (AI RMF 1.0), *Govern 1.2* and *Map 3.1–3.5* — "characteristics of trustworthy AI are integrated into policies" and "AI capabilities, targeted usage, goals, and expected benefits and costs are understood," which this rubric operationalizes at the per-task level: https://www.nist.gov/itl/ai-risk-management-framework.
- OWASP Machine Learning Security Top 10 — practitioner terminology continuity for the capability-vs-verification framing: https://owasp.org/www-project-machine-learning-security-top-10/.
- MITRE ATLAS — adversary tactics catalogue used elsewhere in this curriculum; referenced here because the blast-radius floor cross-references it: https://atlas.mitre.org/.

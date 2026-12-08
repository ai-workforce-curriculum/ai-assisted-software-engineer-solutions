# Exercise 02 — Cost Your Last Five Tasks: Reference Solution

## 1. Solution overview

The exercise asks the learner to take **the last five tasks they ran through a coding agent** and cost them honestly — the clock time, the token spend, the context-switch tax, the rework — and report, for each task, whether the loop was a net win over the counterfactual of typing it themselves. The output is a short retrospective; the goal is to calibrate the loop decision rubric from [exercise 01](../exercise-01-exercise-01-loop-decision-rubric/SOLUTION.md) against what actually happened.

This is the exercise that catches **agent-affinity bias**: the quiet tendency, after adopting a tool, to assume it is paying off without ever checking. It is also the exercise that stops a team from running the *opposite* bias — abandoning the loop after one bad week without noticing the four weeks it saved them.

A strong answer produces three things:

1. A **cost ledger** — a table with one row per task, columns for every meaningful cost, and a computed "net over keyboard" column.
2. A **classification** — each task labeled *win* / *wash* / *loss* against the keyboard counterfactual, with the dominant cost that drove the label.
3. A **rubric calibration** — a short write-up that compares the retrospective labels to what the exercise 01 rubric would have predicted, naming any threshold or factor-weighting change the data suggests.

The reference solution walks a worked example — a plausible "last five tasks" ledger for a mid-career full-stack engineer — and then shows the calibration. The example is illustrative; the structure (ledger, counterfactual, label, rubric check) generalizes to any five-task retrospective.

The accounting frame draws on the NIST AI Risk Management Framework (AI RMF 1.0) — *Measure 2.7* ("AI system performance or assurance criteria are measured qualitatively or quantitatively and demonstrated for conditions similar to deployment") and *Measure 4.2* ("Measurement results … are reviewed and documented"). The retrospective is the Measure-4.2 artifact for the previous week of agent use.

---

## 2. Worked answer or implementation

### 2.1 The cost ledger — columns and how to fill each

A cost column is only worth including if it meets two tests: (a) it is observable without reconstructing the session from memory, and (b) it moves the decision on at least one of the five tasks. The seven columns below meet both.

| Column | What to record | How to measure |
|---|---|---|
| **Task** | One-line description — the brief you'd give a teammate. | From your PR title, issue tracker, or commit summary. |
| **Rubric call (ex-ante)** | What the exercise 01 rubric scored this task *before* starting: Loop / Split / Keyboard. | From the pre-decision you made (or would have made) at T=0. |
| **Mode (ex-post)** | What you actually did: Loop (agent drove), Split (agent + keyboard), Keyboard (you drove). | From your own recollection + git history + the agent transcript. |
| **Clock, your side** | Wall-clock minutes you were *actively* engaged — briefing, reading diffs, correcting, merging. | Your session clock. Exclude background wait where you did other work. |
| **Clock, agent side** | Wall-clock minutes the agent spent generating + running tools, net of your active time. | The transcript timestamps. If you multitasked productively, this is time saved, not time spent. |
| **Token / $ cost** | The run's token or dollar spend, rounded. | Your harness's usage report. If you cannot get it, log "unknown" and fix the instrumentation before the next retrospective. |
| **Rework cycles** | Count of "I had to redo the brief and go again" rounds. | The transcript — each new turn that supersedes previous work counts as 1. |
| **Review minutes** | Time spent reading the diff before merge — includes reading, not editing. | A timestamp pair around your review. |
| **Keyboard counterfactual (min)** | Honest estimate of how long you would have taken typing it yourself. | Your judgment, calibrated against a similar task you *have* done by keyboard recently. |
| **Net over keyboard (min)** | `Keyboard counterfactual − (Your clock + Review)`. Positive = the loop saved time. | Arithmetic. |
| **Label** | **Win / Wash / Loss** against keyboard. | Decision rule in §2.3. |
| **Dominant cost** | The single column most responsible for the Loss / Wash. | Judgment; only filled on non-wins. |

Two columns the rubric deliberately does **not** include, with reasons:

- **"Quality delta."** Sometimes the agent's output is better or worse than yours; usually you cannot tell within the retrospective window. Let shipped bugs show up in the *next* retrospective; this one costs the work that already happened.
- **"How I felt about the task."** Mood is a real signal but a lagging one. Record it in a private journal if you like; keep it out of the team-visible ledger.

### 2.2 The worked example — one engineer's last five tasks

These are plausible tasks a mid-career engineer at a web-app team might log. Numbers are illustrative and are the sort of honest-estimate values a learner would write down, not benchmark data. Token costs are rounded dollar estimates at mid-2026 pricing and will need to be replaced with the learner's actual usage.

| # | Task | Rubric call | Mode | Your clock | Agent clock | $ | Rework | Review | Keyboard counterfactual | Net | Label |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Rename `customerId` → `accountId` across 40 files, keep type-check green. | Loop | Loop | 8 min | 6 min | $0.20 | 0 | 6 min | 45 min | **+31 min** | Win |
| 2 | Investigate P95 regression on `/dashboard` since Tuesday's deploy. | Keyboard | Split (loop first) | 55 min | 18 min | $0.80 | 2 | 10 min | 90 min | **+25 min** | Win |
| 3 | Fix flaky `test_checkout_webhook_retry`. | Split | Loop | 40 min | 12 min | $0.60 | 2 | 15 min | 35 min | **−20 min** | Loss |
| 4 | Backfill unit tests for `discountCode.parse()`. | Loop | Loop | 12 min | 9 min | $0.35 | 0 | 8 min | 40 min | **+20 min** | Win |
| 5 | Add a feature flag + new endpoint for the invite-link flow. | Split | Loop | 65 min | 25 min | $1.10 | 3 | 20 min | 70 min | **−15 min** | Wash |

### 2.3 The classification rule

```
if Net ≥ Keyboard * 0.25   → Win
if Net ≤ −Keyboard * 0.15  → Loss
else                        → Wash
```

Why asymmetric? The counterfactual estimate has a known upward bias — people over-estimate the keyboard time because they're imagining the worst case. Marking anything positive as a Win would hide that bias. Requiring at least 25% of the counterfactual to call a Win, and 15% negative to call a Loss, puts honest friction into the labeling.

Applied to the five rows above: tasks 1, 2, 4 are clear Wins. Task 3 saved negative time (loop cost 25 extra minutes), labeled Loss. Task 5 cost 15 minutes net — about 20% of the counterfactual — but with 3 rework cycles and a Split rubric that got Looped anyway; the magnitude is Wash, the *lesson* is a Loss. Prefer the magnitude rule unless an extra column (here: Rework = 3 against a Split rubric) argues for the harsher label; task 5 lands as Wash.

### 2.4 Dominant-cost diagnosis

For each non-Win, the dominant-cost column names what you would change on the *next* task of similar shape.

- **Task 3 (flaky test Loss).** Dominant cost: **Rework (2 cycles) + Review (15 min)**. The agent's first fix was a `sleep(0.1)` cosmetic patch; the second masked a race by retrying the HTTP client. Both were plausible-looking and only the third pass found the actual clock skew in the webhook test helper. The rubric had this at Split; looping it fully was the error. Lesson: when Specifiability scores 0, honor the Split.
- **Task 5 (feature-flag Wash).** Dominant cost: **Review (20 min) + Rework (3 cycles)**. The brief was underspecified ("add the invite-link endpoint"); each rework was a clarification the brief should have resolved up front. The agent took 25 minutes of wall-clock; you spent 65 minutes of your own time, most of it on clarifications. Lesson: for tasks that score Split, invest the brief-writing time before invoking the agent.

### 2.5 Rubric calibration — comparing ex-ante to ex-post

| Rubric said | Actual mode | Label | What the data suggests |
|---|---|---|---|
| Loop | Loop | Win | Rubric correct; no change needed. |
| Keyboard | Split (loop first) | Win | Rubric *under-weighted* loop here; loop was useful as an evidence-gatherer even for a keyboard task. Consider adding a factor: "could the agent accelerate the *investigation*, even if it can't do the fix?" |
| Split | Loop | Loss | Rubric correct; the engineer ignored it. No rubric change; lesson is operational. |
| Loop | Loop | Win | Rubric correct. |
| Split | Loop | Wash | Rubric correct; engineer ignored it. Second datapoint for the same operational lesson. |

The retrospective's two lessons map back to the rubric cleanly:

1. **Add a factor or refine an existing one.** Task 2 was a Keyboard call that benefited from loop-as-tool. Factor 5 ("Pattern Fit") is about *completion*, not *assistance*; add a note to the rubric that a Keyboard call can still invite the agent in as an evidence-gathering sub-step. This is the split from exercise 01 stated more precisely.
2. **Honor Split calls.** Two Splits were looped (tasks 3 and 5); both were non-Wins. The lesson is not about the rubric but about the operator. The retrospective's job is to make that operator cost visible — the learner is encouraged to commit this ledger into a `docs/retro/YYYY-MM-DD.md` so next quarter's retrospective has a baseline.

### 2.6 Decision rationale — why five tasks, why these columns?

Three design choices in this exercise are worth naming:

- **Five tasks, not a week's worth.** Five is small enough to actually fill in from memory and large enough to detect a bias. Teams with heavier agent use should do this exercise *weekly* with the last five, not quarterly with the last fifty. Signal shows up at five; forgetting kicks in by twenty.
- **Honest counterfactuals, not benchmarks.** The point is not to be scientifically accurate about keyboard time; it is to be *less self-deceiving* than before. The exercise 02 bar is "my estimate is defensible to a teammate I'd pair with," not "my estimate survives peer review."
- **The Dominant Cost column is required on non-Wins and empty on Wins.** Wins do not teach much; Losses and Washes do. Forcing one named cost per non-Win is what converts a ledger into a lesson.

### 2.7 A ledger template you can copy

```markdown
# Agent Retrospective — Week of <YYYY-MM-DD>

| # | Task | Rubric call | Mode | Your clock | Agent clock | $ | Rework | Review | Keyboard counterfactual | Net | Label | Dominant cost |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | | | | |
| 2 | | | | | | | | | | | | |
| 3 | | | | | | | | | | | | |
| 4 | | | | | | | | | | | | |
| 5 | | | | | | | | | | | | |

## Rubric calibration
- Agreements (ex-ante matched ex-post, and outcome was a Win):
- Rubric was right, operator overrode it:
- Rubric was wrong — proposed change:

## Operational lessons
1.
2.
```

### 2.8 Two things to watch for while filling it in

- **You will remember the wins more clearly than the losses.** Pulling the transcript (or the git log, or the chat history) for each of the five is non-negotiable; from memory alone the ratio drifts Win-ward every time.
- **Agent clock is time *saved*, not time *spent*, only if you spent it on productive work.** If the agent was running for 20 minutes while you refreshed Slack, that is not a 20-minute saving. Record agent clock honestly as "wait time that unlocked parallel work" vs. "wait time I filled with nothing."

---

## 3. Validation steps

A reviewer evaluating a learner's retrospective walks these checks in order:

1. **Five tasks are listed, each identifiable.** Each row names a real task the reviewer could trace to a PR, commit, or issue. "A thing I did on Tuesday" is not a task.
2. **Every column is filled or explicitly "unknown."** Blank cells are not allowed — either the data was there and the learner omitted it, or the instrumentation is missing and should be called out so the next retrospective has it.
3. **Keyboard counterfactuals are defensible.** Ask the learner "how did you pick 45 minutes for row 1?" The answer should reference a comparable keyboard task they have done recently.
4. **Labels follow the rule.** Apply the Win / Wash / Loss rule to each row; the learner's label must match or they must justify the override from a named extra column.
5. **Dominant costs are named on non-Wins.** Every Wash and every Loss has exactly one dominant cost. No "various reasons."
6. **The rubric-calibration section exists and names a concrete change, or justifies none.** A retrospective that concludes "the rubric was fine everywhere" after five tasks is suspiciously tidy. Either defend it or name a factor-weighting delta.
7. **The retrospective fits on one page.** If it's longer, half of it is description of the tasks rather than analysis. Compress.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. 10/14 passes.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Ledger is complete** | Rows missing columns; no token data at all. | Most columns; one or two "unknown" entries flagged for instrumentation. | Every row, every column; explicit "unknown" where instrumentation is missing. |
| 2 | **Counterfactuals are honest** | Round numbers with no grounding. | Numbers with implicit comparison. | Numbers explicitly referenced to a comparable recent keyboard task. |
| 3 | **Labels follow the rule** | Labels inconsistent with the Net column. | One override with justification. | Labels match the rule, overrides (if any) cite a specific column. |
| 4 | **Dominant cost named on every non-Win** | Missing or vague ("various"). | One named cost but with extra qualifications. | Exactly one named column per Loss / Wash. |
| 5 | **Rubric calibration performed** | No comparison between ex-ante rubric and ex-post label. | Comparison but no concrete change. | Comparison + either a specific rubric change or a defended "no change." |
| 6 | **Operational vs. rubric lessons separated** | Mixed into one bullet list. | Partially separated. | Explicit sections: "rubric needs change" vs. "operator needs to follow rubric." |
| 7 | **Retro fits one page** | Multi-page writeup. | Dense but over a page. | One page, tight. |

Immediate fails (any one fails the submission):

- Zero Losses reported across five tasks. Possible but suspicious — require evidence or re-score.
- "Token cost: unknown" for every row with no plan to fix the instrumentation.
- Labels do not match the Win / Wash / Loss rule and the override is not justified.
- No calibration section at all. The exercise exists to calibrate the rubric; omitting that section is leaving out the point.

---

## 5. Common mistakes

- **Over-generous keyboard counterfactuals.** The honest counterfactual is "I'd write this in 20 minutes," not "it could take an hour." Inflated counterfactuals turn every delegation into a Win and make the retrospective useless.
- **Forgetting the review minutes.** The agent's output costs *your* reading time; a 10-minute agent run that produces a diff you read for 20 minutes is a 20-minute human-time cost, not a 10-minute saving.
- **Only counting the happy-path time.** The rework cycles are the cost center on non-Wins; rolling them into "your clock" without logging the count erases the lesson.
- **Scoring in aggregate.** "Overall, the loop saved me time" is not a retrospective. The point is the *per-task* diagnosis, because the next task is one task, not an aggregate.
- **Mixing retrospective and planning.** Retrospective describes last week; planning changes next week. Keep the ledger about what happened; put proposed changes in the calibration section only after the labels are in.
- **No calibration against the rubric.** A retrospective that doesn't tie back to exercise 01's rubric is an accounting exercise without a feedback loop. The calibration is what makes the rubric improve over time.
- **Treating one bad task as a trend.** Five tasks is the minimum sample. One Loss does not mean "stop using the agent"; three in a row of the same shape does.
- **Hiding the retrospective.** The cheapest way to kill this discipline is to keep the ledger private. Commit it to the repo (`docs/retro/`) so the pattern is visible across the team.
- **Scoring from memory alone.** Memory is Win-biased. Pull the transcript and the git log before writing the ledger.

---

## 6. References

- Exercise brief: `lessons/mod-008-the-keyboard-back-judgment/exercises/exercise-02-exercise-02-cost-your-last-five-tasks.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-008-the-keyboard-back-judgment` in the learning repository — introduces the "keyboard-back judgment" and the prospective/retrospective/mid-loop decision split that this exercise is the retrospective leg of.
- Companion exercise: `mod-008-the-keyboard-back-judgment/exercise-01-exercise-01-loop-decision-rubric` (same solutions repo) — the prospective rubric this retrospective calibrates.
- Companion exercise: `mod-008-the-keyboard-back-judgment/exercise-03-exercise-03-abandon-and-switch` (same solutions repo) — the mid-loop decision that this retrospective's rework-cycle column surfaces costs for.
- NIST AI Risk Management Framework (AI RMF 1.0), *Measure 2.7* and *Measure 4.2* — "AI system performance or assurance criteria are measured" and "measurement results are reviewed and documented," which this retrospective operationalizes at the per-task level: https://www.nist.gov/itl/ai-risk-management-framework.
- OWASP Machine Learning Security Top 10 — practitioner taxonomy used elsewhere in the curriculum; referenced here for the terminology continuity on operator cost: https://owasp.org/www-project-machine-learning-security-top-10/.
- MITRE ATLAS — adversary tactics catalogue referenced across the curriculum; not a primary input to the retrospective but aligned with the "cost of a wrong delegation" framing used in the Dominant Cost column: https://atlas.mitre.org/.

# Exercise 03 — Abandon and Switch: Reference Solution

## 1. Solution overview

The exercise asks the learner to **pre-register abandon criteria for a coding-agent loop**, then run a short loop against those criteria, and **actually abandon** it — not finish-with-apologies, not iterate-one-more-time — when the criteria fire. The output is twofold: a reusable *abandon protocol*, and a short demonstration that the protocol fires correctly on at least one real loop.

This exercise closes the triangle that runs through the module:

- [Exercise 01](../exercise-01-exercise-01-loop-decision-rubric/SOLUTION.md) is the **prospective** decision — rubric at T=0.
- [Exercise 02](../exercise-02-exercise-02-cost-your-last-five-tasks/SOLUTION.md) is the **retrospective** decision — label at T=after-the-loop.
- Exercise 03 is the **mid-loop** decision — the stop sign at T=now, while the loop is still running.

The failure mode this exercise exists to kill is **sunk-cost persistence**: 40 minutes into a loop, the agent is "almost there," so you keep going. The 40 minutes are gone either way. The question is whether the next 20 are better spent finishing-by-keyboard, re-briefing, or switching tools. Without pre-registered criteria, the answer defaults to "keep looping" because that is the cheapest decision in the moment and the most expensive over the week.

A strong answer produces four things:

1. A **pre-registered abandon protocol** — a short checklist of concrete triggers that force a stop and a named alternative when they fire.
2. A **switch matrix** — what to switch *to* when abandoning, keyed on why the loop failed.
3. A **worked example** — one real (or realistic) loop where the protocol fires, with the trigger and the chosen switch documented.
4. A **recovery policy** — a one-paragraph rule for what the learner does with the partial work from the abandoned loop so that the abandon is productive, not destructive.

The protocol below draws on the NIST AI Risk Management Framework (AI RMF 1.0) *Manage 2.4* ("Mechanisms are in place and applied, and responsibilities are assigned and understood, to supersede, disengage, or deactivate existing AI systems that demonstrate performance or outcomes inconsistent with intended use") and *Govern 1.5* ("ongoing monitoring and periodic review of the risk management process … are planned"). Abandon is the per-task instance of *supersede / disengage / deactivate*; pre-registering it is the per-task instance of *ongoing monitoring*.

---

## 2. Worked answer or implementation

### 2.1 The abandon protocol — six triggers, each a full stop

Pre-registered triggers are written down *before* the loop starts. When a trigger fires, the correct move is **stop, write a one-line note, pick a switch from §2.2, and act** — not "one more try."

| # | Trigger | How to notice | Why it's decisive |
|---|---|---|---|
| 1 | **Three failed attempts at the same subgoal.** | The agent has produced three successive outputs that each fail the same acceptance check (a test case, a type-check, a visual criterion). | Three same-shape failures correlate strongly with a brief or context defect. Attempt four is almost never the breakthrough; attempts 5–10 are a tax on both of you. |
| 2 | **Hallucinated API or symbol survives one correction.** | The agent cited a function/flag/endpoint that doesn't exist; you pointed it out; the next turn cited a *different* non-existent symbol. | The model's internal map of the codebase has drifted. Further turns compound the drift. Reload context or switch. |
| 3 | **Clock cost has reached the keyboard counterfactual.** | Your active minutes on this loop equal what exercise 02's counterfactual column would have predicted for keyboard mode. | Every additional minute from here is a pure loss against the counterfactual; the loop has already failed the cost comparison. |
| 4 | **Rework count ≥ 3.** | You've re-briefed the agent three times because the previous brief underspecified the task. | The task's Specifiability (exercise 01 factor 1) was scored too high. The right move is to split the task, not to clarify a fourth time. |
| 5 | **The agent is confidently changing out-of-scope files.** | A rename task is touching migrations; a test backfill is touching production code; a doc change is touching CI configuration. | Scope drift of this kind is a signal the agent has misunderstood the task frame, not just a detail. A sharper brief rarely recovers; a reset does. |
| 6 | **You feel you need to defend the loop.** | You find yourself explaining to the agent (or to a coworker, or to yourself) why "it's basically there." | The moment the defense starts, the decision has already been made emotionally. Make it formally. |

The six triggers are deliberately a mix of **quantitative** (1, 3, 4) and **qualitative** (2, 5, 6). Quantitative triggers catch the obvious cases; qualitative ones catch the ones that only reveal themselves in the texture of the turn. A protocol built only of counters is one a determined operator can rationalize around; a protocol built only of vibes is one a stressed operator can forget. Both forms earn their place.

### 2.2 The switch matrix — what to switch *to*

Abandoning without a destination is just quitting. Each trigger maps to a default switch. The learner is expected to override when the context demands it, but the default is the forcing function.

| Primary trigger | Default switch | Why |
|---|---|---|
| 1 — Three same-subgoal failures | **Split the task**; keyboard the subgoal that keeps failing, loop the rest. | The failing subgoal is the one the agent cannot see enough context to solve. Isolate it. |
| 2 — Hallucinated-symbol compound | **Reset context, re-brief with the relevant files pinned.** If it recurs, switch mode. | A context problem; new session with the right files pinned often recovers it. If not, the shape isn't right for the loop. |
| 3 — Clock parity with counterfactual | **Keyboard the remainder.** | You've proven, to yourself, that keyboard would have been at least as fast. Finish the task the proven way. |
| 4 — Rework ≥ 3 | **Decompose, then loop the parts.** | The brief was wrong-shaped. Fix the shape (mod-005 decomposition) before trying again. |
| 5 — Out-of-scope edits | **Reset the branch**, write a tighter brief, re-run. If it recurs on the new brief, keyboard it. | Scope drift is usually the brief's fault; a tighter brief usually solves it. Twice means the task frame itself is wrong. |
| 6 — Defending the loop | **Stop, walk away for five minutes, then re-decide with no fingers on the keyboard.** | The six-trigger protocol is designed so that when you reach trigger 6 you almost always find that trigger 1–5 has already fired. |

Three operational notes about the switch matrix:

- **"Switch to a different model" is not on the matrix by default.** It's attractive and often ineffective — the same shape that failed on model A tends to fail on model B for the same reason. Add it only after the defaults have been tried; if a learner reaches for it first, that's a tell that the diagnosis is shallow.
- **The matrix bottoms out at Keyboard.** Every path, followed twice, lands on Keyboard. That is the architectural point: the loop is one tool, and this protocol is the discipline that keeps the tool from pretending to be the whole toolbox.
- **"Try one more turn" is not an option.** If the trigger has fired, one more turn is a continuation of the loop under a new name. The point of pre-registration is that "one more" costs more than the already-high sunk cost suggests.

### 2.3 Worked example — a loop that should be abandoned

The scenario is a plausible retrospective of a 45-minute loop. Trigger numbers refer to §2.1.

> **Task.** Fix the rendering bug in the mobile navigation menu: on iOS Safari, tapping the hamburger icon dismisses the menu instead of opening it when the viewport is narrower than 375px.
>
> **Rubric call (ex-ante).** Factors 1 (Specifiability) = 1, 2 (Verifiability) = 1 (visual test), 3 (Reversibility) = 2, 4 (Blast radius) = 2, 5 (Pattern fit) = 1 (mobile-Safari-specific CSS/JS bugs are not the agent's strongest shape), 6 (Context cost) = 1, 7 (Keyboard cost) = 1. Sum = **9 → Split.**
>
> **Mode (ex-post).** Loop. The operator figured they'd try a quick loop first and split if it failed.

**Turn-by-turn.**

- **T0–T05.** Brief. Agent reads `components/MobileNav.tsx`, `styles/mobile.css`, proposes a `useEffect` cleanup fix. Operator: looks plausible, asks to see the fix applied.
- **T05–T12.** Agent applies the fix. Operator runs the test. Still broken. (Attempt 1, failed.)
- **T12–T20.** Agent proposes adjusting the touch event handlers. Operator applies. Still broken. (Attempt 2, failed.)
- **T20–T30.** Agent proposes rewriting the `onClick` as `onTouchEnd` with a `preventDefault`. Operator applies. Now the menu opens but doesn't close. (Attempt 3, fails a different acceptance criterion. **Trigger 1 fires.**)
- **T30–T38.** Operator ignores trigger 1 (sunk cost). Asks the agent to also handle close. Agent touches `pages/_app.tsx`, `components/Layout.tsx`, `components/MobileNav.tsx`, and adds an entry to `tailwind.config.js`. The hamburger now opens on first tap but a stale ref keeps it stuck after navigation. (**Trigger 5 fires** — out-of-scope edits across four files for what should be a MobileNav-local bug.)
- **T38–T45.** Operator notices they are typing "the agent is basically there, just one more…" into the chat. (**Trigger 6 fires.**)

**Abandon decision at T=45 minutes.**

Primary trigger: **1** (three attempts at the same subgoal). Secondary: **5** and **6**.

Default switch from §2.2: **Split the task; keyboard the failing subgoal.** The failing subgoal is "diagnose why iOS Safari's touch model dismisses the menu"; everything else (the CSS adjustments, the tests, the clean-up of out-of-scope edits) is still reasonable for the loop.

**Recovery (per §2.5).** Reset the branch (`git reset --hard origin/main`). Open the MobileNav component in the browser with iOS Safari devtools attached. Diagnose with the keyboard. Once the root cause is named, write a one-sentence brief ("apply this one-line change to MobileNav.tsx: …") and loop *that*.

**Retrospective entry (per exercise 02).** Row for this task in the next weekly ledger: Rubric call = Split, Mode = Loop, Label = **Loss**, Dominant cost = Rework (3 cycles) + out-of-scope edits (4 files). Lesson: honor Split calls.

### 2.4 Decision rationale — why pre-register?

Three reasons the protocol is written *before* the loop, not during:

- **Sunk cost blinds you in the moment.** The learner knows at T=0 that three failures is a stop; at T=25 with two failures in the rear-view, the third failure feels like "we're close." Pre-registration binds the T=0 self.
- **Writing it down forces specificity.** "I'll stop when it's clear it's not working" is not a protocol. Writing down "three same-subgoal failures" is specific enough to fire without judgment in the moment.
- **The protocol is reusable across tasks.** A protocol discovered mid-loop is one person's lesson; a protocol written down is the team's. Commit it as `docs/abandon-protocol.md`.

Three alternative designs considered and rejected:

- **"Abandon on first failure."** Rejected — the agent *should* get corrections; a first failure is usually a brief gap, not a loop failure. Trigger 1's three-attempt threshold is deliberate.
- **"Stop at a fixed clock budget (e.g., 30 minutes always)."** Rejected — budgets ignore the task size. A rename task across 40 files should never take 30 minutes; a flaky-test investigation might legitimately use 60. Trigger 3 (clock parity with counterfactual) scales with the task.
- **"Ask the agent if it thinks it's stuck."** Rejected — agents rarely volunteer that they're stuck, and asking them creates a sycophantic "yes you should keep going" pressure. The protocol is operator-side.

### 2.5 Recovery policy — what to do with the partial work

When a loop is abandoned, the partial work falls into one of three categories. Pre-registering what to do with each prevents the recovery from becoming its own mini-loop.

| Category | Policy |
|---|---|
| **Safe to keep.** Edits were well-scoped and are either correct or trivially correctable. | Cherry-pick the useful hunks to a new branch before the reset. Explicitly list them in the new brief. |
| **Mixed.** Some hunks are fine, others are the drift that triggered the abandon. | Reset the branch. Do not try to "salvage" from a compromised state — the time to triage is more than the time to redo cleanly. |
| **Unsafe.** Agent edited unrelated files, deleted lines you did not expect, or left partial refactors. | Reset the branch. Note the drift in the retrospective (Dominant cost = out-of-scope edits). Rewrite the brief with an explicit "do not touch outside `path/X`" constraint. |

Default to **reset** when in doubt. Cherry-picking under time pressure after an abandon has a high rate of carrying the defect forward, especially for the Mixed category — the defect is often not where you think it is.

A crucial note on the Unsafe row: before resetting, verify that the agent has not pushed or published. In the blast-radius map from [mod-007 exercise 01](../../mod-007-secure-use-of-coding-agents/exercise-01-exercise-01-blast-radius-map/SOLUTION.md), T3+ actions (pushes, comments, workflow edits) are already supposed to be human-initiated — but the abandon moment is a good time to confirm the T2 ceiling held.

### 2.6 A protocol card you can copy

```markdown
# Abandon Protocol — my team

Pre-registered before every loop. Trigger any one: stop.

Triggers:
1. Three failed attempts at the same subgoal.
2. Hallucinated symbol survives one correction.
3. My active clock has reached the keyboard counterfactual.
4. I've re-briefed three times.
5. Agent is editing files outside the task's scope.
6. I'm defending the loop.

Default switches:
1 → Split the task. Keyboard the failing subgoal.
2 → Reset context, re-brief with files pinned. If it recurs, switch mode.
3 → Keyboard the remainder.
4 → Decompose, then loop the parts.
5 → Reset branch, tighter brief, re-run. Twice: Keyboard.
6 → Walk away five minutes. Re-decide.

Recovery:
Default to `git reset --hard`. Cherry-pick only if the hunks are
obviously safe. Confirm no T3+ action shipped.

Retrospective:
Log the abandon as a row in the next weekly cost retro.
Dominant cost = the trigger that fired first.
```

---

## 3. Validation steps

A reviewer evaluating a learner's abandon-and-switch submission walks these checks in order:

1. **Triggers are pre-registered, not retrofitted.** The protocol file's git history shows it was committed *before* the demonstration loop. Retrofitted triggers are rationalization, not protocol.
2. **Each trigger is observable without judgment at 2 a.m.** A tired operator at the end of a long day should be able to notice "trigger fired" without calling in a second opinion. If a trigger needs a discussion to recognize, it's a vibe, not a trigger — rewrite it.
3. **Each trigger has a default switch.** No trigger is allowed to fire and leave "figure it out" as the next step. If a learner's trigger has no switch, the trigger will not fire in practice.
4. **The demonstration shows the protocol firing.** If the learner cannot show a loop where the triggers fired, either the triggers are too loose (should have fired, didn't) or the learner selected a loop where they were always going to win. Ask for one that actually hit a trigger.
5. **The switch was taken, and the recovery was documented.** "I abandoned and then kept looping under a new prompt" is not an abandon. The new branch should look materially different from the abandoned one — not one more turn of the same conversation.
6. **The abandoned loop appears as a Loss in the retrospective.** Exercise 02's ledger is where this gets re-graded. An abandon that does not show up as a Loss or a Wash is probably not an abandon.
7. **Reset is the default recovery.** If the learner cherry-picked without listing which hunks and why, treat it as a reset that was not performed. The time to inspect a compromised branch is after the acute task is done.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. 10/14 passes.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Triggers are concrete and observable** | Vibes only ("stop when it's clearly stuck"). | Mix of concrete and vague. | 5–7 specific triggers, each with an "how to notice" line. |
| 2 | **Both counters and qualitative signals present** | Only one kind. | Three of one, one of the other. | At least two of each; qualitative ones named precisely enough to fire. |
| 3 | **Every trigger has a default switch** | Triggers list but no actions. | Most triggers mapped. | Full switch matrix; each trigger → one named switch. |
| 4 | **Switches bottom out at Keyboard** | Protocol never arrives at Keyboard; it just loops under a new prompt. | Keyboard is one option among many, no pressure toward it. | Every path, followed twice, lands at Keyboard. |
| 5 | **Protocol is pre-registered** | Committed after the loop. | Committed near but before the loop. | Committed days-to-weeks before the demonstrated loop; git history proves it. |
| 6 | **Demonstration loop actually abandoned** | Learner claims abandon but kept iterating. | Abandoned on the second try. | First trigger fired → abandon → recovery per policy. |
| 7 | **Recovery policy articulated and followed** | No recovery; broken branch left behind. | Recovery discussed, not consistently followed. | Reset-by-default; cherry-picks explicitly named; T3+ confirmation performed. |

Immediate fails (any one fails the submission):

- Triggers that depend on asking the agent whether it is stuck.
- "One more turn" available as a default switch anywhere in the matrix.
- No demonstration loop at all — a protocol without a firing is a wish.
- Protocol committed in the same PR as the demonstration — pre-registration must be earlier.
- Partial-work recovery that ships the compromised branch to `main`.

---

## 5. Common mistakes

- **Thresholds too loose.** "Stop after ten failures" is not a threshold; it's a license. Three is the right number for trigger 1; higher and it will never fire.
- **No qualitative triggers.** Protocols made only of counters miss the shapes that hurt most — scope drift, hallucination, defending-the-loop. Include at least two signals that cannot be measured by a counter.
- **Switches that are more loops.** "Switch model" and "re-prompt harder" are both "keep looping" in disguise. The matrix must contain at least one path to Keyboard to be a real abandon protocol.
- **Trigger 6 treated as decorative.** "I'm defending the loop" sounds soft and is the most-fired trigger in practice. Take it seriously — it is usually the correct warning the counters have not caught yet.
- **No recovery policy.** An abandon without a recovery plan tends to produce half-reverted branches that cost the next day to clean up. Reset-by-default is the cheap policy; cherry-pick is the expensive one.
- **Running the protocol mentally but not writing anything down.** The point of pre-registration is the writing-down. An unwritten protocol does not survive its first hard loop.
- **Shipping the compromised branch.** When a loop is abandoned for out-of-scope edits (trigger 5), the branch that showed the behavior is not trustworthy. Open a new branch from `main` and start over; do not merge the compromised one "with just a quick review."
- **Abandoning the agent, not the loop.** The abandon protocol is about *this task's loop*, not the agent as a tool. A week of abandons on bug-investigation tasks is a signal to adjust the rubric (factor 1 or 5), not to stop delegating altogether.
- **Not logging the abandon in the retrospective.** Exercise 02's ledger is where abandons become lessons. An abandon not logged is a lesson lost.

---

## 6. References

- Exercise brief: `lessons/mod-008-the-keyboard-back-judgment/exercises/exercise-03-exercise-03-abandon-and-switch.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-008-the-keyboard-back-judgment` in the learning repository — introduces the mid-loop "abandon" decision as the third leg of the keyboard-back judgment (alongside the prospective rubric and the retrospective cost accounting).
- Companion exercise: `mod-008-the-keyboard-back-judgment/exercise-01-exercise-01-loop-decision-rubric` (same solutions repo) — the prospective rubric; this protocol fires when its call turns out wrong at runtime.
- Companion exercise: `mod-008-the-keyboard-back-judgment/exercise-02-exercise-02-cost-your-last-five-tasks` (same solutions repo) — the retrospective where every abandon is logged as a Loss or Wash with a Dominant Cost.
- Related solution: `mod-007-secure-use-of-coding-agents/exercise-01-exercise-01-blast-radius-map` (same solutions repo) — the T2 ceiling the recovery policy confirms before resetting a branch.
- Related module: `mod-005-decomposing-larger-work-for-agents` in the learning repository — the decomposition pattern the trigger-4 switch invokes.
- NIST AI Risk Management Framework (AI RMF 1.0), *Manage 2.4* and *Govern 1.5* — "mechanisms to supersede, disengage, or deactivate" and "ongoing monitoring and periodic review," which this abandon protocol operationalizes at the per-task level: https://www.nist.gov/itl/ai-risk-management-framework.
- OWASP Machine Learning Security Top 10 — practitioner taxonomy referenced for terminology continuity; the Excessive Agency (LLM06:2025) category maps directly to the out-of-scope-edits trigger: https://owasp.org/www-project-machine-learning-security-top-10/.
- MITRE ATLAS — adversary tactics catalogue; the abandon protocol's "reset branch" recovery is aligned with ATLAS's impact-containment framing: https://atlas.mitre.org/.

# Exercise 03 — Fan-Out Replan Drill: Reference Solution

## 1. Solution overview

The exercise simulates what happens *after* a plan survives contact with the real world. The learner has already split work into agent-sized tasks (as in exercise 01) and fanned several agents out in parallel. Some agents succeed. Some produce diffs that conflict with each other. Some stall or go off-mission and burn tokens without committing anything useful. The learner's job is **not to re-run the original plan louder** — it is to inspect the actual state, decide what to keep, what to throw away, and what to re-cut, and produce a *replan* that reaches the destination from where the fleet is now, not from where the fleet was supposed to be.

Fan-out replans are the moment where most delegators lose discipline. There are three failure modes:

1. **Sunk-cost merging.** Four agents produced partial work; the learner merges all four even though the diffs overlap, because "they ran, so we should use them." The merged result is incoherent.
2. **Blanket rollback.** One agent misbehaved, so the learner kills all agents and starts over from the original plan. Hours of good work are discarded.
3. **Silent re-fan-out.** The learner notices two agents produced conflicting work, kills them both, re-fans the same two tasks to two new agents, and gets the same conflict a cycle later.

A strong replan avoids all three. It explicitly classifies each agent's output (land, revise, discard), identifies *why* the collisions happened (shared file? shared symbol? shared assumption?), and produces a new, smaller task graph that is provably collision-free. The craft is in being decisive about discards and concrete about the new partition.

A strong answer produces:

1. A **status table** classifying each parallel agent's output (land / revise / discard) with a one-line reason.
2. A **collision map** naming the resource contention that caused the mess (file, symbol, invariant, API boundary).
3. A **new partition** of the remaining work such that no two agents can touch the same contended resource.
4. A **convergence plan**: at what point the fan-out serializes to a single reviewer and why.
5. A **budget decision**: what we spent, what we'd spend to continue, and the choice to continue or escalate.

---

## 2. Worked answer or implementation

### 2.1 The scenario (reference instance)

The team is adding structured logging across a Python monorepo. The original plan (shaped like exercise 01) was:

| # | Agent task | Expected diff | Owner |
|---|---|---|---|
| A | Introduce a shared `logging_utils.py` under `services/common/` exporting `get_logger()`. | ~1 file | agent-A |
| B | Migrate `services/billing/` to `get_logger()`. | ~15 files | agent-B |
| C | Migrate `services/orders/` to `get_logger()`. | ~22 files | agent-C |
| D | Migrate `services/accounts/` to `get_logger()`. | ~18 files | agent-D |
| E | Migrate shared libs under `services/common/` to `get_logger()`. | ~8 files | agent-E |
| F | Update the Grafana log-based alert JSON to consume the new field. | ~3 files | agent-F |

All six were fanned out concurrently. The learner now returns after lunch to the following reality:

- **Agent A** produced `services/common/logging_utils.py` — exports `get_logger(name)`. Clean diff, passing tests. **Status: done.**
- **Agent B** produced a diff across `services/billing/` — 12 of 15 files migrated — but imported `get_logger` from `services.common.logging` (the singular, not `logging_utils`). Import error. **Status: diff exists, tests red.**
- **Agent C** produced a diff across `services/orders/` — all 22 files migrated — but *also* edited `services/common/logging_utils.py` to add a new keyword argument `extra_fields`. The diff compiles; tests pass. **Status: diff exists, tests green, but it edited shared code outside its scope.**
- **Agent D** produced a diff across `services/accounts/` — identical pattern to C: migrated the files, but *also* edited `services/common/logging_utils.py` to add an orthogonal new feature (JSON formatter switch). The two edits to `logging_utils.py` conflict. **Status: diff exists, tests pass against D's own edits only, merge-conflict with C.**
- **Agent E** stalled: produced a plan comment, no code, ate ~40% of a context budget. **Status: no diff.**
- **Agent F** produced a diff to `ops/grafana/*.json` that references the new log field — but the new log field doesn't exist yet in A's exported utility (nobody emits it). **Status: diff exists, nothing to alert on.**

### 2.2 Status table

| Agent | Output | Classification | Reason |
|---|---|---|---|
| A | `logging_utils.py` with `get_logger()` | **LAND** | On-scope, tests green, no contention. |
| B | 12/15 files in `services/billing/` + import typo | **REVISE** | On-scope but wrong import path. One-line fix, not a re-spawn. |
| C | 22/22 files in `services/orders/` + edit to shared file | **REVISE (split)** | Service migration is landable; shared-file edit is out-of-scope and conflicts with D. Split the diff. |
| D | 18/18 files in `services/accounts/` + edit to shared file (different feature) | **REVISE (split)** | Same story as C. |
| E | None | **DISCARD** | No artifact; respawning the same brief will produce the same stall. The task needs re-cutting, not re-running. |
| F | Grafana JSON referencing a non-existent field | **DISCARD** | Depended on a resource that was never built; replan turned the dependency into a dead edge. |

Three agents land after small fixes, two are discarded, one needs a new brief.

### 2.3 Collision map

The conflict is not "C and D edited the same file." That is the symptom. The actual collision is:

- **Shared mutable resource:** `services/common/logging_utils.py`.
- **Unenforced invariant:** the original plan assumed only agent A would write to that file. Agents C and D were permitted — not told to avoid — to extend it.
- **Boundary that wasn't a boundary:** `services/common/` is a shared library. Any migration task that touches it is implicitly writing to a shared resource, even if the task name says "migrate `services/orders/`."

Secondary collisions:

- **Dependency inversion:** agent F depended on a field emitted by code that no agent was tasked to write. The original plan had a missing node.
- **Context starvation:** agent E stalled on a task that was described at the directory level (`services/common/`) which is in fact an aggregate of several unrelated sub-packages. The brief gave the agent nowhere to start.

### 2.4 The new partition

The replan has two guiding rules:

1. **Nobody writes to `services/common/logging_utils.py` except the agent that owns it.** If a service migration needs a new feature from `logging_utils.py`, the brief must list it as a precondition and block until the utility owner ships it.
2. **Every brief lists its "read-only outside my scope" fence.** A migration brief for `services/orders/` declares that the agent may read `services/common/` but may not edit it.

Revised task graph:

```
A (done, landed)
   │
   ├──► B' (REVISE: fix import path; rebase on A's main)
   │
   ├──► C_svc (LAND C's service-only diff; drop the edit to logging_utils.py)
   │
   ├──► D_svc (LAND D's service-only diff; drop the edit to logging_utils.py)
   │
   ├──► A2 (NEW: extend logging_utils.py with extra_fields= + JSON formatter)
   │       │
   │       ├──► E1, E2, E3, E4 (NEW: re-cut E into 4 sub-package briefs)
   │       │
   │       └──► F' (REVISE: Grafana JSON once the new field actually emits)
```

Changes from the original plan:

- **Agent A gets a sequel task `A2`.** The shared-file changes that C and D had to make (`extra_fields=`, JSON formatter) become a single new task owned by the utility's owner. Both features live in one brief so a single reviewer evaluates the API surface of `logging_utils.py` as a whole.
- **C and D's partial diffs are split.** Each landing diff is the service-only part of what the agent produced; the shared-file edit is reverted from that diff.
- **E is re-cut from one brief into four.** `services/common/` turned out to be four sub-packages (`http/`, `db/`, `metrics/`, `queue/`) that have nothing to do with each other. The original brief gave the agent nothing to grip. Four narrow briefs each name the sub-package and its 1–3 files.
- **F is moved behind A2.** The Grafana change depends on the field being emitted; it was ordered correctly in intent but wrong in dependency. The replan makes the dependency explicit.
- **Nothing is re-fanned to a new agent without a new brief.** Respawning the same brief to a new agent against an unchanged plan is the mistake the replan explicitly refuses to make.

### 2.5 Convergence plan

The fan-out is not infinite. The plan serializes at two points:

- **Convergence 1 (before A2).** The utility owner reviews the two feature requests (`extra_fields=`, JSON formatter) *together* to produce a coherent API. One reviewer, one surface, no agent is permitted to touch this file in parallel.
- **Convergence 2 (before F').** The Grafana change is a production signal. The oncall owner reviews it in a single sitting after the new log field is emitting in staging.

Everything else runs in parallel. The convergence points are the only serial parts.

### 2.6 Budget decision

A disciplined replan also names the cost. Rough budget (tokens and wall-clock, order of magnitude):

| Phase | Spent so far | Marginal cost to continue | Marginal cost to restart |
|---|---|---|---|
| Original fan-out (A–F) | ~1× original estimate | n/a | n/a |
| Replan (this doc) | low | n/a | n/a |
| Revise B, land C_svc, D_svc | — | small (import fix + two reverts of shared-file edits) | would redo 55 files for no reason |
| Run A2 | — | medium (one shared-library brief with two features) | n/a |
| Run E1–E4 | — | moderate (four small briefs) | n/a |
| Rerun F' | — | small | small |

Decision: **continue, do not restart.** 55 files of correctly migrated code exist and are landable. Discarding them to re-run the original plan would spend another full fan-out budget to arrive at the same state minus the lessons learned.

The replan is tracked explicitly; if the second fan-out also collides, the correct response is to escalate from "replan" to "stop and pair with a human on the partition" — not to replan a third time. Infinite replan loops are their own anti-pattern.

### 2.7 Decision rationale

Why this shape:

- **Classify before you act.** Status table first: before writing a single new brief, the replan names what every existing agent produced and what it is worth. This prevents both sunk-cost merging (treating a broken diff as landable because it exists) and blanket rollback (treating the fleet's output as worthless because part of it is broken).
- **The collision is in the briefs, not the agents.** Agents C and D did what their briefs allowed. They did not "go rogue." The fix is to amend the briefs (fence the shared file), not to shame the agents.
- **Split partial diffs along their scope line.** The service-only portion of C's and D's work is on-scope and landable; the shared-file portion is off-scope and conflicts. Splitting is cheaper than discarding and more coherent than merging whole.
- **A stalled agent is a brief-design signal.** Agent E's silence is data: the brief was too coarse to grip. Respawning the same brief produces the same stall. Re-cut, then try again.
- **Dependencies get explicit nodes, not implicit ordering.** The original plan had F "after" the migration without naming what F needed. The replan has F behind A2 because that is literally where the field first exists.
- **Serial convergence points are features, not bugs.** Fanning out does not mean "no human ever reviews a diff." The shared-library and production-signal changes get single reviewers. Those are exactly the places where parallelism was causing the mess.

---

## 3. Validation steps

A reviewer evaluating a learner's replan should walk:

1. **Status table present?** Every agent's output classified as LAND / REVISE / DISCARD with a reason. If the learner's replan jumps straight to new briefs without this table, they are replanning blind.
2. **Collision map names the resource, not the symptom?** A learner who writes "C and D conflicted" has not thought it through. The right answer names `services/common/logging_utils.py` and the implicit shared-mutation permission that let the conflict happen.
3. **No naked re-fan-out?** For any task being re-attempted, the brief must have changed. Rerunning the same brief on a new agent is the mistake the lesson is built around.
4. **Discards are explicit?** The learner should name which outputs are being thrown away and why. "Discard" without a reason reads as blanket rollback; "discard because the brief was wrong and the artifact is unusable" is a decision.
5. **New partition fences shared resources?** Every revised brief should name what the agent is *not* allowed to touch. If no brief has an exclusion fence, the replan will produce the same collision.
6. **Convergence points identified?** The learner should name at least one place where the fan-out serializes to a single reviewer. If everything runs in parallel again, the shared-library collision is going to recur.
7. **Budget consideration present?** Even one or two sentences. If the learner's replan is silent on the cost of continuing vs. restarting, they haven't made a decision — they've made a reflex.
8. **A stop condition for this replan?** What signal would cause the learner to escalate to a human pair instead of running a third fan-out? Replan loops without exit are their own failure mode.

---

## 4. Rubric or review checklist

Score 0 / 1 / 2. 10/14 passes; no dimension below 1 and dimension 3 must be 2.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Agent-by-agent status table** | None. | Prose summary only. | Table with LAND / REVISE / DISCARD and a one-line reason per agent. |
| 2 | **Collision map identifies the resource** | Not named. | Names the files only. | Names the shared resource and the invariant that was unenforced. |
| 3 | **No naked re-fan-out of unchanged briefs** | Respawns same brief. | Changes brief but not meaningfully. | Any retried task has a materially changed brief with named new fence or precondition. |
| 4 | **Partial diffs split along scope** | Merged whole or discarded whole. | Split proposed but no clear criterion. | Split along the scope line declared in the original brief. |
| 5 | **Stalled agents trigger brief re-cut, not re-run** | Respawn. | Respawn with minor edits. | Original brief diagnosed as too coarse; re-cut into smaller sub-briefs. |
| 6 | **Convergence points named** | All-parallel again. | Named but no reviewer identified. | Named, with the reason (shared library, production signal) and the reviewer who owns the serial step. |
| 7 | **Budget / stop-condition statement** | Silent. | Mentions cost. | States continue-vs-restart decision + condition under which replan loop would exit to human pairing. |

Immediate fail conditions:

- Rerunning any discarded brief to a fresh agent without editing the brief.
- Merging C and D's conflicting edits to the shared file.
- Blanket rolling back all six agents to restart from the original plan.
- Shipping a replan with no fence on `services/common/logging_utils.py` after exactly that file produced the collision.

---

## 5. Common mistakes

- **Sunk-cost merging.** Learner treats "diff exists" as "diff is worth landing." The right question is "is this diff on-scope and green?" — not "was this expensive to produce?"
- **Blanket rollback.** Learner discards everything because part of it is broken. 55 correctly migrated files get re-done. The lesson of the replan is that fleets produce mixed output and the replan has to triage that mix.
- **Respawning unchanged briefs.** The same brief that produced a stall will produce a stall again. The same brief that produced a shared-file collision will produce a shared-file collision again. Every retried task gets a *changed* brief.
- **Blaming the agents.** C and D did what their briefs permitted. Framing the replan as "agents misbehaved" leads to a plan that policies individual agents rather than fixing the briefs. The brief is the contract; broken contracts produce broken diffs.
- **Not naming the collision resource.** "C and D conflicted" is the symptom. The mental model `services/common/logging_utils.py` is a shared-mutation resource is the lesson. A replan that doesn't name the resource won't prevent the next collision.
- **All-parallel replan.** The learner fans everything out again with no convergence points. The replan is nominally new but structurally identical to the plan that just broke.
- **Infinite replan loop.** The learner replans, fans out, hits new collisions, replans again, and loses days. A good replan names its own stop condition: "if this fan-out also collides, stop and pair with a human on the partition."
- **Silent discard of stalled agent's budget.** Agent E ate 40% of its context and produced nothing. A disciplined replan names that cost and explains why the next attempt won't reproduce it (re-cut into smaller briefs). Hand-waving over the stall means the next version of E will also stall.
- **Missing dependency becomes an afterthought.** Agent F was planned without a dependency on the emitter. The replan should elevate dependencies to explicit nodes, not rediscover them each cycle.
- **Treating convergence as a failure of fan-out.** Serial review of shared code is the point, not an embarrassment. "Fan-out" does not mean "no human reads this." It means "the many places that can be done in parallel are done in parallel; the few that can't, aren't."

---

## 6. References

- Exercise brief: `lessons/mod-005-decomposing-larger-work-for-agents/exercises/exercise-03-exercise-03-fan-out-replan.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-005-decomposing-larger-work-for-agents` in the learning repository — defines fan-out, replan, and the convergence vocabulary used here.
- Companion solutions in this module:
  - `../exercise-01-exercise-01-split-a-repo-wide-rename/SOLUTION.md` — the partition this exercise's replan corrects would have been produced by the method taught there.
  - `../exercise-02-exercise-02-stage-a-migration/SOLUTION.md` — convergence points and human gates appear in both; the replan here is what you do when the staging encounters an unexpected fleet state.
- Previous module reference: `mod-002-writing-briefs-and-spec-driven-delegation/exercise-01-exercise-01-brief-three-genres/SOLUTION.md` (this repo) — the brief template that every revised brief in the replan still follows.
- NIST AI Risk Management Framework (AI RMF 1.0), *Manage 2.4* (incident response and recovery) and *Govern 1.5* (lifecycle processes): https://www.nist.gov/itl/ai-risk-management-framework — governance framing for the classify-before-act, named-convergence, and stop-condition elements of the replan.
- MITRE ATLAS (Adversarial Threat Landscape for AI Systems) case-study framing for multi-agent production incidents: https://atlas.mitre.org/ — used here only as a reference for the general shape of multi-agent post-incident analysis; the scenario above is a workflow drill, not a security incident.

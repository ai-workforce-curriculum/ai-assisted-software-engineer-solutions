# Exercise 01 — Split a Repo-Wide Rename: Reference Solution

## 1. Solution overview

The exercise hands the learner a job that *sounds* atomic — "rename symbol `X` to `Y` across the repo" — and asks them to decompose it into agent-sized tasks. The temptation is to delegate the whole rename as a single brief ("rename `OldThing` to `NewThing` everywhere") and let the agent run. That brief will either succeed on a small codebase and hide the lesson, or thrash on a real one and burn tokens on a reversible-but-painful mess.

The lesson is that "rename" is three jobs: a mechanical textual change, a semantic reconciliation (what the new name *means* might differ in some callers), and a deployment ordering problem if the symbol crosses a process boundary (public API, serialized format, inter-service contract, DB column, config key). A good split names those three jobs and shapes each piece so a single agent can finish it, a single reviewer can land it, and the series can be rolled back at any point without stranding the codebase.

A strong answer for this exercise produces:

1. A numbered task list where each task is **independently valid** (the repo compiles and tests pass after each).
2. An explicit **dependency ordering** — not just "do these in order," but which tasks block which, so parallel agents know where they may step.
3. A per-task **brief** short enough that one agent can execute it without needing to see the other tasks' briefs.
4. A **stop condition** for the whole series and a **rollback story** for any single step.

---

## 2. Worked answer or implementation

### 2.1 The scenario (reference instance)

Rename the symbol `LegacyPaymentProcessor` to `PaymentGateway` across a monorepo containing:

- A Python service (`services/billing/`) that exports `LegacyPaymentProcessor` from `services/billing/processor.py`.
- Two Python services (`services/orders/`, `services/accounts/`) that import `LegacyPaymentProcessor` directly.
- A TypeScript frontend (`web/`) that references the class name in an event-tracking string (`"legacy_payment_processor.charged"`).
- A JSON schema (`contracts/payment.v1.json`) whose `$id` includes `legacy_payment_processor`.
- DB column `payments.legacy_payment_processor_ref` (foreign-key-ish text field, not referenced by FK constraint).
- Dashboards and alerts in `ops/grafana/*.json` that filter on the metric name `billing_legacy_payment_processor_latency_ms`.

The learner's job is to split this into agent-sized tasks.

### 2.2 The split

The task list below groups work by *blast radius*, from narrowest to widest. The guiding rule: a task may change only names that do not cross a boundary visible to other processes, or if it crosses one, it must preserve both names through the step.

| # | Task | Blast radius | Can parallelize with | Depends on |
|---|---|---|---|---|
| 1 | Rename the class *definition* in `services/billing/processor.py` and add a module-level alias `LegacyPaymentProcessor = PaymentGateway`. | 1 file | — | — |
| 2 | Update internal callers inside `services/billing/` to import `PaymentGateway`. | 1 service | 3, 4 | 1 |
| 3 | Update `services/orders/` imports from `LegacyPaymentProcessor` to `PaymentGateway`. | 1 service | 2, 4 | 1 |
| 4 | Update `services/accounts/` imports from `LegacyPaymentProcessor` to `PaymentGateway`. | 1 service | 2, 3 | 1 |
| 5 | Remove the `LegacyPaymentProcessor` alias from `services/billing/processor.py`. | 1 file | — | 2, 3, 4 |
| 6 | Add new event-tracking string `"payment_gateway.charged"` *alongside* the existing `"legacy_payment_processor.charged"` in `web/`; emit both for one release. | 1 package | 7 | — |
| 7 | Update frontend code that *reads* the event name (dashboards, test fixtures) to accept either; no production consumer yet forced to migrate. | ops + tests | 6 | — |
| 8 | (**STOP — human gate**) Wait one deploy cycle. Verify both events emitted. | — | — | 6, 7 |
| 9 | Remove the old `"legacy_payment_processor.charged"` emission. | 1 package | — | 8 |
| 10 | (**STOP — human gate**) Schema rename `contracts/payment.v1.json` `$id`: **do not do it**. File a separate design ticket. | — | — | — |
| 11 | DB column rename `payments.legacy_payment_processor_ref` → `payments.payment_gateway_ref`: **do not do it in this series**. File a separate migration ticket using the expand-contract pattern. | — | — | — |
| 12 | Dashboard/alert rename in `ops/grafana/*.json`: **do not do it in this series**. File an SRE ticket; the metric name is a production signal and the oncall rotation owns changes to it. | — | — | — |

### 2.3 Per-task briefs (reference, abbreviated)

Each brief uses the five-section template from `mod-002-writing-briefs-and-spec-driven-delegation`: task / behavior / constraints / acceptance / context. Shown in full for task 1, 5, and 9 (the three most instructive); abbreviated for the parallelizable middle.

#### Brief 1 — Rename the definition, keep an alias

> **Task.** In `services/billing/processor.py`, rename the exported class `LegacyPaymentProcessor` to `PaymentGateway`. Keep a module-level alias so existing importers still work.
>
> **Behavior.**
> - After this change, `from services.billing.processor import PaymentGateway` and `from services.billing.processor import LegacyPaymentProcessor` both succeed and refer to the same class object.
> - All existing tests in `services/billing/tests/` pass without modification.
>
> **Constraints.**
> - Change only `services/billing/processor.py` and no other file.
> - Do not reorder, inline, or modify any method on the class. This is a name change only.
> - The alias must be a plain module-level assignment (`LegacyPaymentProcessor = PaymentGateway`). Do not use `__getattr__`, do not use `warnings.warn`.
>
> **Acceptance.**
> 1. `python -c "from services.billing.processor import PaymentGateway, LegacyPaymentProcessor; assert PaymentGateway is LegacyPaymentProcessor"` exits 0.
> 2. `pytest services/billing/tests/` is green with no test file edits.
> 3. `git diff --stat` shows exactly one file changed: `services/billing/processor.py`.
>
> **Context.**
> - Definition currently at `services/billing/processor.py:34`.
> - No `__all__` is defined in this module; both names will be importable by default after the alias.

#### Briefs 2, 3, 4 — Update callers (fan out)

Three sibling briefs, one per consumer service. Each is:

> **Task.** In `services/<name>/`, replace all imports of `LegacyPaymentProcessor` with `PaymentGateway`.
>
> **Behavior.** The service continues to compile and test exactly as before; only the imported name changes.
>
> **Constraints.**
> - Change only files under `services/<name>/`.
> - Do not touch `services/billing/`; the alias is doing that work.
> - No cross-service import reorganization.
>
> **Acceptance.**
> 1. `grep -rn "LegacyPaymentProcessor" services/<name>/` returns zero lines.
> 2. `pytest services/<name>/tests/` green.
> 3. `git diff --stat` shows only files under `services/<name>/`.
>
> **Context.** List of files to update (from `grep -rln LegacyPaymentProcessor services/<name>/`).

Because each service's brief touches only its own directory, briefs 2, 3, and 4 can run on three agents in parallel. None of them blocks the others.

#### Brief 5 — Remove the alias

> **Task.** In `services/billing/processor.py`, delete the module-level alias `LegacyPaymentProcessor = PaymentGateway`.
>
> **Behavior.** After this change, `from services.billing.processor import LegacyPaymentProcessor` raises `ImportError`.
>
> **Constraints.**
> - Only runs *after* briefs 2, 3, and 4 are merged to `main` and CI is green across the monorepo.
> - Precondition check: `grep -rn "LegacyPaymentProcessor" services/ web/` must return zero lines before this task starts. If it does not, **stop and surface** the remaining references.
>
> **Acceptance.**
> 1. `grep -rn "LegacyPaymentProcessor" .` returns zero lines (excluding `.git/`).
> 2. Full monorepo test suite green.
> 3. `git diff --stat` shows one file changed.

#### Briefs 6, 7, 9 — Event name (expand → observe → contract)

The event string `"legacy_payment_processor.charged"` crosses a process boundary (frontend → analytics pipeline). We cannot flip it in one step without stranding in-flight consumers. Three phases:

- **6 — expand:** emit both old and new event names from the frontend.
- **7 — reader-side tolerance:** dashboards, test fixtures, and any analytics consumers accept either name.
- **8 — human gate:** wait a release cycle (or whatever your traffic shape requires) to confirm new events are flowing.
- **9 — contract:** stop emitting the old name.

Each phase is its own brief; each is deployable in isolation; a rollback of phase 9 is one commit; a rollback of phase 6 is one commit. No phase traps the system in an unreachable state.

### 2.4 What was *left out of the series* and why

Three pieces of the "rename" are **not** in the agent-sized task list:

- **JSON schema `$id` rename** (task 10). The `$id` is a public contract. Changing it is a versioning decision (new `v2.json`?), not a rename. Delegating it as a text swap would quietly break every consumer that pins the `$id`. This is pushed out as a human design decision.
- **DB column rename** (task 11). Renaming a column in a production table is a migration, and migrations have their own staging pattern (expand-contract: add new column, dual-write, backfill, cut reads over, drop old). That belongs in its own module-scale task graph, not inside a rename series.
- **Grafana dashboards + alerts** (task 12). The metric name `billing_legacy_payment_processor_latency_ms` is the signal that pages oncall. Changing it without ops involvement means the next incident's alert fires on a metric no one recognizes. SRE owns this change.

The split is not "everything that mentions the old name," it's "everything safe for a coding agent to change, under briefs a reviewer can land, in an order that leaves the repo green at every step." The rest is work, but it is *different* work.

### 2.5 Decision rationale

Why this shape:

- **Alias-first, remove-last.** Defining both names simultaneously means callers can migrate independently. This decouples tasks 2–4 from each other and from task 1's exact completion time; the alias is the "expand" half of expand-contract applied inside a single codebase.
- **One task = one directory of blast radius.** Every brief fences the agent to one directory tree. Reviewers can read the diff end-to-end in one sitting. Reverts are per-service.
- **Parallelism only where briefs are independent.** 2, 3, 4 touch disjoint trees and share no state, so three agents can run them concurrently. 6/7 and 9 cannot be parallelized because 9 reads the state of the world that 6 and 7 produced.
- **Named human gates.** Tasks 8 and the "do not do this" tasks (10–12) are not failures to decompose — they are the correct artifact of decomposition. A good split tells you not only what to delegate but also what to escalate.
- **Every step is independently reversible.** If brief 5 (remove the alias) lands and then a forgotten caller shows up, revert is one commit. If brief 9 lands and new frontend code emits only the new name, the old consumers still have the dashboards from brief 7.

---

## 3. Validation steps

A reviewer walking a learner's submission should check:

1. **Compile/test green after every task, not just after the series.** Walk the task list top to bottom and ask "if I stopped here, is `main` deployable?" If any row says "no, we'd have to also do the next one," the split is wrong.
2. **No single brief touches multiple services.** Fence by directory; a brief that touches two services means a single reviewer has to hold two mental models at once.
3. **Parallelizable tasks declared parallel.** If the submission has 2, 3, 4 as a strict chain, ask the learner what state task 2 writes that task 3 reads. If the answer is "none," they're serializing for no reason.
4. **Boundary-crossing names use expand-contract.** Event strings, API shapes, metric names, config keys, DB columns — any of these in the list must have an expand phase, an observation gate, and a contract phase. A one-step rename of a boundary name is an incident waiting.
5. **Rollback story per step.** Ask "what does revert look like for task N?" If the answer is "revert N and also N+1, N+2," then N and N+1 should have been one task or N+1 should have waited.
6. **Explicit non-delegations.** The submission should include at least one task that is *not* delegated to an agent, with a reason. Learners who cheerfully hand every piece of the rename to an agent have missed the lesson.

---

## 4. Rubric or review checklist

Score 0 / 1 / 2 per dimension. 10/14 passes; no single dimension may be 0 and still pass.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Tasks are agent-sized** | Any single brief spans 5+ files across 3+ directories. | Mostly small but one brief is a kitchen sink. | Each brief fits one agent's context and one reviewer's sitting. |
| 2 | **Dependency ordering is explicit** | Flat list only. | Order given but no "why" for each dependency edge. | Each dependency edge named with the state the predecessor produces. |
| 3 | **Parallelism called out** | All strictly serial. | Parallel tasks named but shared state not verified. | Parallel tasks named + reason they share no mutable state. |
| 4 | **Boundary-crossing names use expand-contract** | Flipped in one step. | Expand/contract present but no observation gate. | Expand, observation gate, contract, with named signal for the gate. |
| 5 | **Per-step reversibility** | Revert strategy unspecified. | "Revert the commit" without checking state assumptions. | For each task, what the world looks like after revert, and whether downstream tasks are affected. |
| 6 | **Non-delegations are explicit** | Everything handed to an agent. | Non-delegations named but no reason. | Named non-delegations with reasons: public contract, migration, owner elsewhere. |
| 7 | **Stop condition and human gates** | Series runs to completion with no pauses. | One pause named. | At least one observation gate between emit-new and remove-old, with the signal an oncall human would read. |

Immediate fail conditions:

- A single brief renames the DB column as a text substitution.
- The grafana rename is in the agent task list without ops signoff named as a precondition.
- Tasks 2–4 are serialized with no reason given.
- No alias / expand phase: the series goes "rename definition → rename all callers."

---

## 5. Common mistakes

- **One-shot rename.** Learner writes a single brief: "rename `LegacyPaymentProcessor` to `PaymentGateway` everywhere in the repo." This is the scenario the exercise exists to prevent. Correct the brief *before* discussing tools.
- **No alias / no expand step.** The learner correctly splits by file but forgets that during the window where some callers use the new name and some use the old, both must resolve. Without an alias, the repo is broken between task 2 and task 4.
- **Treating serialized `grep` output as a plan.** A list of files containing the old name is not a task list. Each file does not need its own brief; each *directory with an owner* does.
- **Flipping a boundary name in one step.** The exercise is specifically trying to catch the frontend event name, the metric name, the DB column, and the schema `$id`. A split that renames any of these in a single brief is wrong even if the brief is small.
- **Over-serialization.** Learners new to fan-out leave safe parallelism on the table because "it feels tidier." That costs wall-clock on a real rename.
- **No stop condition.** The series runs straight through to removal of the old name without any check that the new name actually works in production. Expand without observation is not expand-contract, it is just double emission followed by trust.
- **No named non-delegations.** The learner delegates the Grafana dashboard rename to an agent. The agent cheerfully edits the JSON; the next incident fires on a metric no dashboard renders. A rename series that includes operational signals is a series that creates an incident.
- **Writing every brief to show every detail.** Full briefs for tasks 2, 3, 4 that are near-copies of each other should be templated once and instanced three times, not written out longhand. Over-detail hides the structure.

---

## 6. References

- Exercise brief: `lessons/mod-005-decomposing-larger-work-for-agents/exercises/exercise-01-exercise-01-split-a-repo-wide-rename.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-005-decomposing-larger-work-for-agents` in the learning repository — introduces the vocabulary (blast radius, agent-sized, expand-contract) used in this solution.
- Previous solution: `mod-002-writing-briefs-and-spec-driven-delegation/exercise-01-exercise-01-brief-three-genres/SOLUTION.md` (this repo) — the per-task briefs here reuse the five-section template defined there.
- Companion solution in this module: `../exercise-02-exercise-02-stage-a-migration/SOLUTION.md` — applies the same expand-contract pattern at the scale of a cross-service migration rather than a single rename.
- NIST AI Risk Management Framework (AI RMF 1.0), *Govern 1.5* (lifecycle processes, including rollback) and *Manage 2.4* (response and recovery): https://www.nist.gov/itl/ai-risk-management-framework — the governance framing for named human gates and rollback-per-step above.

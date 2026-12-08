# Exercise 01 — Partition by Subsystem: Reference Solution

## 1. Solution overview

The exercise asks the learner to take a single incoming piece of work — too large to hand to one agent in one shot — and **partition it across multiple concurrent agents by subsystem boundary**, so that each agent operates on a disjoint slice of the codebase and the partial results can be merged without cross-stepping.

The important word in the exercise title is **partition**, not **split**. A partition has three properties that a casual split does not:

1. **Disjoint.** No two slices modify the same files, the same tables, or the same public interfaces. If two agents can both touch `src/auth/session.ts`, the partition is wrong.
2. **Complete.** The union of slices covers the whole job. If the merge step has to go back and finish "the rest," the partition is wrong.
3. **Independent enough to parallelize.** Any dependency across slices either (a) becomes an explicit synchronization point in the plan, or (b) is pushed into a seed step that runs first, alone, before fan-out.

A learner who partitions well treats it as a planning move, not an execution move. The plan is written once, up front. Only after the partition looks clean do agents get launched. Launching three agents against three overlapping slices and *hoping* the diffs merge is the failure mode this exercise exists to kill.

This solution walks a worked example — adding a new `role` concept to a small full-stack app that already has users and sessions — and shows the partition that lets three agents run in parallel without colliding. It then names the decision rules so the learner can apply them to a different job.

---

## 2. Worked answer or implementation

### 2.1 The incoming work (grounding)

> **Task.** Introduce a `role` concept to the app. Every user has exactly one role (`viewer`, `editor`, `admin`, default `viewer`). Admin-only API endpoints must reject non-admin tokens with 403. The admin UI gets a role dropdown next to each user, which persists edits via a new endpoint.
>
> **Repo shape (abbreviated).**
> - `src/db/`            — migrations + ORM models (Postgres).
> - `src/api/`           — Express handlers, one file per resource.
> - `src/web/`           — React admin UI (Vite + TS).
> - `tests/api/`, `tests/web/` — Jest + Playwright.
> - `scripts/`           — one-shot migration and seeding scripts.
>
> **Why this is too big for one agent in one shot.** Three subsystems move together (DB, API, Web). Each has its own test runner, its own conventions, and its own failure modes. A single agent asked to do all three in one session will either run out of context mid-work, lose the plot at a subsystem boundary, or produce a diff too large for a human reviewer to actually check.

### 2.2 The partition

Three slices, each owned by one agent. One prerequisite step runs first, alone, because every slice depends on it.

**Seed step — runs first, alone, not partitioned.**

- **Owner.** You (the human) or one agent dedicated to this step. The next three agents do not start until this merges.
- **Scope.** Define the `role` enum as a single shared artifact that the DB migration, the API types, and the Web types all reference. Concretely: add `src/shared/roles.ts` exporting `type Role = 'viewer' | 'editor' | 'admin'` and `const ROLES: readonly Role[]`. No other change in this step.
- **Why alone.** All three downstream slices need to agree on the enum spelling and ordering. If each agent re-invents its own enum, the merge will produce three sources of truth and a bug surface. One small seed step eliminates the coordination problem for the cost of a 20-line commit.

**Slice A — Database + migrations.**

- **Owner.** Agent A, working in a worktree checked out of the seed branch.
- **Scope.**
  - New migration: `migrations/0042_add_users_role.sql`. Adds `role` column with `NOT NULL DEFAULT 'viewer'`, backfills existing rows to `'viewer'`, and adds a check constraint matching the enum values.
  - Update ORM model `src/db/models/user.ts` to include `role: Role` (imported from `src/shared/roles.ts`).
  - Update seed script `scripts/seed-users.ts` so fixture users include a mix of roles.
  - Tests: `tests/db/users_role.test.ts` — assert default on insert, check constraint rejects invalid value, backfill worked.
- **Files it may touch.** `migrations/0042_*`, `src/db/**`, `scripts/seed-users.ts`, `tests/db/**`.
- **Files it may not touch.** Everything under `src/api/**` and `src/web/**`.

**Slice B — API + authorization.**

- **Owner.** Agent B, parallel to A, also branched off the seed.
- **Scope.**
  - New endpoint `PATCH /api/users/:id/role` — accepts `{ role: Role }`, requires admin caller, returns updated user.
  - New middleware `src/api/middleware/requireRole.ts` reading the role from the user record attached to the request.
  - Apply `requireRole('admin')` to the existing admin-only routes (`DELETE /api/users/:id`, `GET /api/admin/*`).
  - Tests: `tests/api/users_role.test.ts` — admin can edit, editor cannot, viewer cannot, invalid role returns 400.
- **Files it may touch.** `src/api/**`, `tests/api/**`.
- **Files it may not touch.** `src/db/**` (uses the ORM model Slice A updated, via import only), `src/web/**`.
- **Explicit dependency on Slice A.** Slice B's tests seed a user with a role via the test harness Slice A updates. The plan handles this by running Slice A's seed update *inside the seed step* (the model update can wait until A merges, but the fixture shape — "users may have a role" — is a shared contract declared in the seed step's `src/shared/roles.ts`).

**Slice C — Web admin UI.**

- **Owner.** Agent C, parallel to A and B.
- **Scope.**
  - Role dropdown column added to `src/web/pages/AdminUsers.tsx`. Dropdown options come from `ROLES` imported from `src/shared/roles.ts`.
  - Mutation hook `src/web/hooks/useUpdateUserRole.ts` calls `PATCH /api/users/:id/role`.
  - Empty-state and error-state handling (show "Unknown" if the user record is missing a role; show a toast on 403 or 400).
  - Tests: `tests/web/admin_users_role.spec.ts` (Playwright) — admin loads page, changes a user's role, sees the change persist.
- **Files it may touch.** `src/web/**`, `tests/web/**`.
- **Files it may not touch.** `src/db/**`, `src/api/**`. May *import* types from `src/shared/roles.ts`.
- **Explicit dependency on Slice B.** The Playwright test hits a real API. Options: (a) stub the API during the test, or (b) gate the Playwright suite on Slice B being merged. The plan picks (a) during parallel work — the Playwright test uses MSW stubs with the contract from Slice B's OpenAPI declaration — and runs the full e2e only after both B and C merge.

### 2.3 The merge order

Parallel work is cheap. The merge is where coordination costs show up, and this plan keeps the merge trivial:

1. **Seed** — lands first. Everything after branches from it.
2. **Slice A** — lands second. Does not depend on B or C. Migration applies to staging automatically on merge.
3. **Slice B** — lands third. Can land before C because the API is independently useful (admins can `curl` it) and because C stubbed the API in its own tests.
4. **Slice C** — lands fourth. On merge, a *fifth* short follow-up runs the un-stubbed end-to-end Playwright test against real staging; if it passes, the feature is done.

The reason A-then-B-then-C is not alphabetical coincidence: it is the dependency direction. Data model changes land first because they are hardest to undo. API changes land second because they expose the data model to the outside. UI lands last because it is the only layer that can tolerate a short "it exists in the API but nobody uses it yet" state.

### 2.4 Decision rationale — the rules behind this partition

Three rules do most of the work.

**Rule 1: Partition by directory, not by feature.**

Features tend to be cross-cutting. "Add role" touches DB, API, and UI. If you partition by feature, each slice is itself cross-cutting and agents trip over each other. If you partition by directory (subsystem), each slice sits inside one conventions-boundary (DB migrations, API handlers, React components), and agents can own their slice without peeking at the others.

**Rule 2: Declare the interface once, upstream of the fan-out.**

The seed step with `src/shared/roles.ts` is the single most important move in this exercise. It turns three agents who would otherwise need to agree with each other into three agents who all agree with one small file. This is the same reason API contracts exist between teams: cheaper to agree on a schema once than to reconcile divergent assumptions after the fact.

**Rule 3: Name the forbidden files, not just the allowed ones.**

Each slice's scope above says *"may not touch"* explicitly. Agents are optimistic; they will wander into adjacent files to "fix a small thing" unless told not to. The forbidden list is cheap insurance against merge conflicts, and it gives the reviewer a one-line check (`git diff --stat` should show no files outside the slice's directory).

### 2.5 What this exercise is deliberately *not* teaching

- **Not: "always use three agents."** The partition count is a function of the job, not a constant. Two slices is normal. Five is suspicious — if the job needs five parallel agents, it probably needs decomposition into smaller jobs first (see mod-005).
- **Not: "parallel is always faster."** Three parallel agents cost 3× the tokens and 1× the wall-clock on the happy path. On the unhappy path (one agent produces a broken slice), the merge gets more expensive than a sequential plan would have been. Parallelism is a speed tool, not a correctness tool.
- **Not: "agents can decide the partition."** The partition is a human planning artifact. Agents implement the slices after the human has drawn the lines. An agent asked to "figure out how to split this up" will usually invent a split that is cross-cutting (feature-shaped), which defeats the point.
- **Not: "worktrees are the only mechanism."** This solution assumes git worktrees because they give each agent an isolated working tree against the same repo. Separate branches in separate clones, or separate sandboxes, work equally well. The mechanism matters less than the file-ownership discipline.

---

## 3. Validation steps

A reviewer evaluating a learner's partition should walk these checks in order:

1. **Does the plan name a seed step?** If every slice depends on a shared artifact (type, schema, enum, config), the seed step must exist and run first, alone. If three slices all independently define the same enum, the partition will produce three conflicting versions and the exercise is failed before any agent starts.
2. **Is the slice-to-files mapping injective?** For every file path affected by the work, exactly one slice should own it. Overlap is a bug. The easiest check: ask the learner to list each slice's touched paths and look for duplicates.
3. **Does each slice have an explicit "may not touch" list?** Allow-only partitions are noticeably weaker than allow-plus-deny partitions. A reviewer should be able to run `git diff --name-only` on an agent's branch and verify in one glance that no forbidden paths show up.
4. **Is the dependency direction between slices explicit and acyclic?** B depends on A (import), C depends on B (API contract), nothing depends on C. If the dependency graph has a cycle, the partition does not actually parallelize — some slice is waiting on some other slice regardless of ordering.
5. **Is there a merge order written down?** A plan that leaves "merge whenever ready" implicit will produce the wrong merge order about one time in three. The merge order should fall out of the dependency direction, not out of whoever's agent finishes first.
6. **Does the plan say what to do if an agent produces a broken slice?** The answer must be "throw that slice away and re-run its agent against the same brief," not "merge it anyway and fix it in a follow-up." The latter is how parallel agent plans become sequential cleanup plans.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. Max 14. Passing: ≥ 11.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Partition by subsystem, not by feature** | Slices are cross-cutting. | One slice is single-subsystem; others are mixed. | Every slice lives inside one conventions-boundary (DB / API / Web). |
| 2 | **Disjoint file ownership** | Slices overlap. | Overlap only via a shared read. | No two slices modify the same file. |
| 3 | **Seed step for shared contracts** | Shared contracts are re-declared per slice. | Contract lives in one slice (not in a seed step). | Shared contract lives in a seed step that lands before fan-out. |
| 4 | **Explicit forbidden-files list per slice** | Not named. | "Mostly X" prose. | Hard allow + hard deny list, directory-scoped. |
| 5 | **Dependency direction stated and acyclic** | Unstated. | Stated but ambiguous. | Named, acyclic, drives merge order. |
| 6 | **Merge order written down** | Missing. | "Merge when ready." | Numbered, justified by dependency direction. |
| 7 | **Rollback / broken-slice plan** | Missing. | "Fix forward." | "Discard and re-run that slice." |

Immediate fail conditions:

- A partition where any two slices modify the same file.
- A partition that invents three separate copies of the same enum/type/constant.
- No seed step despite the slices sharing a contract.
- A merge order that lands UI before API before DB (dependency direction inverted).

---

## 5. Common mistakes

- **Feature-shaped slices.** "Agent A does role creation, Agent B does role editing, Agent C does role display." Every slice touches DB + API + Web, and every slice collides with every other. This is the default wrong answer and the single most common failure mode. The fix is to partition by *where the code lives*, not *what the user does*.
- **Three agents, one enum, three spellings.** Without a seed step, three agents will happily call the roles `viewer/editor/admin`, `read/write/root`, and `VIEWER/EDITOR/ADMIN`. The merge will "work" at the type level and silently fail at runtime. Always declare the shared contract once, in a seed that lands alone.
- **Forgetting the forbidden-files list.** Agents are helpful. If Slice B's agent notices a typo in a Web file while reading it for context, it will fix the typo, producing a diff outside its slice and a merge conflict with Slice C. The deny list is boring and non-negotiable.
- **Launching all agents from `main`.** If each agent branches from `main` independently, they race the seed step. One of them wins; the other two have to rebase. Launch from the seed branch, or wait for the seed to merge and then branch.
- **Merging slices in parallel.** The partition parallelizes *execution*, not *merge*. Merging two slices at once invalidates both of their CI results. Serialize merges; keep parallelism inside the work, not inside the integration step.
- **Choosing parallelism for correctness, not speed.** "I'll run three agents and pick the best one" is a *different* pattern (see exercise-02 of this module, "Two Approaches, One Decision"). Partitioning by subsystem is a throughput pattern; comparison-by-approach is a quality pattern. Do not mix them in one plan.
- **Assuming test suites are independent.** DB tests often reset shared state. If Slice A's test harness drops tables that Slice B's tests populated, the two agents cannot both run their tests against the same database at the same time. Either isolate (per-slice test database) or serialize the test run even if the code work was parallel.
- **No post-merge end-to-end check.** Each slice's tests pass in isolation; nothing proves the composition works until an e2e test runs against the merged tree. Plan for one small end-to-end verification *after* the last slice lands — the five-minute cost catches the class of bugs where every slice was individually correct but their composition wasn't.

---

## 6. References

- Exercise brief: `lessons/mod-006-running-multiple-agents/exercises/exercise-01-exercise-01-partition-by-subsystem.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-006-running-multiple-agents` in the learning repository — motivates concurrent-agent patterns, including partition-by-subsystem (this exercise), comparison-by-approach (exercise-02), and background triage (exercise-03).
- Previous module in the sequence: `mod-005-decomposing-larger-work-for-agents` (same solutions repo) — practices breaking a job into sized units; this exercise picks up where that one stops and decides which units can run concurrently.
- Companion exercise, same module: `exercise-02-exercise-02-two-approaches-one-decision` — parallel agents used for *quality* (compare two approaches), not *throughput* (parallelize independent work). Keeping the two patterns distinct is a module-level learning outcome.
- NIST AI Risk Management Framework (AI RMF 1.0), *Govern 4.1* (roles, responsibilities, lines of communication across the AI lifecycle) and *Manage 2.3* (plans, procedures, and controls for monitoring deployed AI systems), which frame the practice of writing down which AI actor owns which part of a task before letting it run: https://www.nist.gov/itl/ai-risk-management-framework

# Exercise 02 — Stage a Migration: Reference Solution

## 1. Solution overview

A migration is the archetype of work that does not fit in one agent brief. The destination state is conceptually simple ("users log in with the new auth library," "the `payments` table has a `currency` column," "the API returns v2"), but reaching it from running production requires a sequence of **individually deployable** steps where each step preserves what is already running. A learner who hands the whole migration to one agent gets a diff that would require the entire system to be stopped and relaunched to merge. A learner who hands individual steps to agents ships.

This exercise asks the learner to take a migration described at the "what" level and produce a **staged plan** at the "how" level: a dependency-ordered sequence of agent-sized tasks, each of which leaves the system in a valid running state and each of which could be reverted independently. The underlying pattern is **expand-contract** (also called "parallel change"): add the new shape, migrate traffic, remove the old shape. The craft is in *where* to cut the stages and *which* steps a coding agent can do unsupervised vs. which require a human gate.

A strong answer produces:

1. A staged plan with explicit phases (expand → migrate → contract), each phase broken into agent-sized tasks.
2. A **state table**: at the end of each stage, what the schema looks like, what the code paths look like, and what traffic is doing.
3. Per-task briefs tight enough to delegate.
4. An explicit **rollback point** for each stage ("if we pause here forever, does the system still work?").
5. A statement of the **observation signal** that gates one stage from the next: the dashboard, metric, or dual-write audit that tells you cutover is safe.

---

## 2. Worked answer or implementation

### 2.1 The scenario (reference instance)

A production service stores user amounts in a Postgres column `amount` (integer cents, USD only). The business wants to support multi-currency. The destination state:

- `payments.amount` → stored as integer in smallest currency unit, same column (no change to numeric representation).
- New column `payments.currency` → ISO-4217 three-letter code (`"USD"`, `"EUR"`, …). Not nullable.
- API returns `{ amount: 1299, currency: "USD" }` instead of `{ amount: 1299 }`.
- Historical rows get `currency = "USD"` (that is what they always were).

The service has:

- ~50M existing rows in `payments`.
- Two writers: the main API (`services/payments/`) and a nightly import job (`jobs/import/`).
- Four readers: the API itself, a reporting job, a mobile client (iOS and Android pinned to versions), and a BI pipeline consuming logical-replication output.
- A BI contract that says the `payments` table schema may change *additively* without notice but *destructively* only with 30 days' notice.

### 2.2 The staged plan

#### Phase 0 — Preconditions (human-gated, not delegated)

- **0.a** File the 30-day notice with BI stakeholders. Owner: human. Not a coding task.
- **0.b** Confirm all writers and readers are in the inventory above; any missing writer will skip the backfill. Owner: human. Document in the plan.

#### Phase 1 — Expand (schema and code accept the new shape)

- **1.1** (agent) Migration: add `payments.currency TEXT NULL` with no default. Zero-downtime: no rewrite, no lock escalation. Verified by `EXPLAIN` on a representative row count in a non-prod replica.
- **1.2** (agent) API code: write `currency` on new inserts; default to `"USD"` at the application layer. Reads continue to ignore the column for now (API response unchanged).
- **1.3** (agent) Import job: write `currency` on new inserts; default to `"USD"`.
- **1.4** (human gate) Deploy 1.1 → observe schema; deploy 1.2 and 1.3 → observe metric `payments_insert_with_currency_total` climbing to 100% of insert volume. Wait one deploy cycle.

**State after Phase 1:** schema has a new nullable column; new rows have `currency = "USD"`; old rows still have `NULL`; readers unchanged; API response unchanged.

**Rollback if we pause here:** `currency` is nullable and unread. Reverting 1.2 and 1.3 means new rows go back to writing only `amount`, matching old-row shape. Reverting 1.1 is also safe (drop a nullable unused column).

#### Phase 2 — Backfill (data migration)

- **2.1** (agent, chunked) Job script: backfill `currency = 'USD'` for all `payments` rows where `currency IS NULL`. Chunked at 10,000 rows, rate-limited to avoid replica lag spikes. Idempotent: re-runs do nothing.
- **2.2** (human gate) Monitor replica lag, lock waits, and `payments_backfilled_rows_total` metric. Wait until a steady-state query confirms `SELECT count(*) FROM payments WHERE currency IS NULL` returns 0.

**State after Phase 2:** schema unchanged from Phase 1; all rows have `currency = "USD"`; readers unchanged; API response unchanged.

**Rollback if we pause here:** no code change, just a data fill. No rollback action needed; `currency = "USD"` is correct.

#### Phase 3 — Enforce (NOT NULL constraint, dual read)

- **3.1** (agent) Migration: `ALTER TABLE payments ALTER COLUMN currency SET NOT NULL`. Precondition in the migration: assert zero `NULL`s before running; fail loudly if any remain. Must run as a non-blocking validate-then-set (Postgres: `SET NOT NULL` requires full scan; an alternative with less locking is `CHECK (currency IS NOT NULL) NOT VALID` followed by `VALIDATE CONSTRAINT`).
- **3.2** (agent) API code: start *reading* `currency` from the DB and including it in response payloads behind a server-side feature flag defaulted off.
- **3.3** (human gate) Deploy with the flag off, observe response size and schema compatibility in staging; flip the flag for 1% of production traffic; monitor API error rate and client error reports. Ramp 1% → 10% → 100%.

**State after Phase 3:** schema has `NOT NULL currency`; new rows always have `currency`; API responses now include `currency` field for all traffic when the flag is at 100%.

**Rollback if we pause here:** flip flag off → API response reverts. Column stays `NOT NULL` safely because writers in 1.2/1.3 still fill it.

#### Phase 4 — Open the API to non-USD values (business change)

- **4.1** (agent) API writers accept `currency` from the input payload; validate against an allowlist of ISO codes; if absent, still default to `"USD"`.
- **4.2** (agent) Import job: same.
- **4.3** (human gate) Product signoff: which currencies are launch currencies? Which are flagged to specific accounts? This is *not* a technical gate, and the answer may be "USD only, revisit next quarter." The staged plan survives that; the column still exists and is populated.

**State after Phase 4:** everything above, plus non-USD values possible on new inserts.

#### Phase 5 — Contract (remove dead code paths)

- **5.1** (agent) Delete the application-layer `"USD"` default from writers; `currency` is now required from the caller.
- **5.2** (agent) Delete any "assume USD if missing" code paths in readers, reports, and tests. Grep for the string `"USD"` and the comment `# assume USD` to find them.
- **5.3** (human gate) Last deploy; close the migration out.

**State after Phase 5:** destination state reached. No phase-1 compatibility code remaining.

### 2.3 Dependency graph (summary)

```
0.a, 0.b  ──►  1.1  ──►  1.2, 1.3  ──►  1.4 (gate)  ──►  2.1  ──►  2.2 (gate)  ──►
3.1  ──►  3.2  ──►  3.3 (gate)  ──►  4.1, 4.2  ──►  4.3 (gate)  ──►  5.1, 5.2  ──►  5.3 (gate)
```

Within each phase, the two code-update tasks (API writer + import job) can parallelize because they live in separate services and share no mutable state. Across phases, the gates are hard barriers: 1.4 must observe steady state before 2.1 begins, etc.

### 2.4 Per-task brief — representative example (task 1.1)

> **Task.** Add a new column `currency` (type `TEXT`, nullable, no default) to table `payments` via a new migration file.
>
> **Behavior.**
> - After this migration runs, `SELECT column_name, is_nullable, column_default FROM information_schema.columns WHERE table_name='payments' AND column_name='currency'` returns one row with `is_nullable=YES`, `column_default=NULL`.
> - No existing row is rewritten. No existing index is touched. No `ACCESS EXCLUSIVE` lock is held for more than the moment the column is attached.
> - No application code changes in this task.
>
> **Constraints.**
> - Use the project's existing migration runner (`alembic`, under `services/payments/migrations/`). Do not introduce a new migration tool.
> - The migration must be reversible: the `downgrade` function drops the column cleanly.
> - Do not set a `DEFAULT` value in the column definition (that would rewrite 50M rows under lock on older Postgres versions).
> - Do not create an index on the new column in this task.
>
> **Acceptance.**
> 1. Migration file exists under `services/payments/migrations/versions/` with a monotonic revision ID.
> 2. `alembic upgrade head` on a fresh DB creates the column; `alembic downgrade -1` removes it; `alembic upgrade head` again is idempotent.
> 3. Running `alembic upgrade head` against the staging replica of production completes in under 1 second. Timing recorded in the PR description.
> 4. `git diff --stat` shows one new file in `services/payments/migrations/versions/` and no changes to application code.
>
> **Context.**
> - Current schema is defined by prior migrations in the same directory.
> - Project convention: one migration per PR; migration file header includes a `# Revision: ...` line.

Briefs for 1.2, 1.3, 2.1, 3.1, 3.2, 4.1, 4.2, 5.1, 5.2 follow the same shape. Each brief fences its blast radius to one service, one migration file, or one job, and names the precondition that must hold before it starts.

### 2.5 The state table (end-of-phase snapshot)

| Phase | Schema | API writes | API reads | Response shape | Rollback plan |
|---|---|---|---|---|---|
| 0 | unchanged | USD only | ignore new col | `{ amount }` | n/a (no changes) |
| 1 | `currency TEXT NULL` | fills `"USD"` | ignore new col | `{ amount }` | revert writer code; column stays or drops cleanly |
| 2 | same + all rows filled | fills `"USD"` | ignore new col | `{ amount }` | no-op; data fill is safe |
| 3 | `currency TEXT NOT NULL` | fills `"USD"` | reads currency | `{ amount, currency }` | feature-flag off → response reverts |
| 4 | same | fills payload currency, defaults USD | reads currency | `{ amount, currency }` | revert writer code → back to Phase 3 behavior |
| 5 | same | requires currency from caller | reads currency | `{ amount, currency }` | revert → Phase 4 behavior |

At every row, the column labelled "response shape" is either unchanged from the previous row or a strict superset. There is no row at which a running client would see a response field vanish.

### 2.6 Decision rationale

Why this shape:

- **Expand then contract, never flip.** The destination state ("API returns `currency`") is reached by *adding* fields and code paths while leaving existing ones intact, only removing them after the new paths are observed working. A single-PR migration that replaces the old shape with the new shape requires a deploy-moment outage; expand-contract removes that constraint. This is the canonical pattern for zero-downtime database and API migrations; see *Patterns of Enterprise Application Architecture* and the parallel-change literature cited below.
- **Each phase deployable in isolation.** If product pauses the migration after phase 3 for a quarter, the system still works. This is the real test of the split: a plan that only works end-to-end is a plan that is secretly one giant step.
- **Human gates on observation, not on time.** The gates do not say "wait 24 hours"; they name the signal (metric at 100%, zero NULLs, error rate flat). Time-based gates are an anti-pattern — they feel like safety and provide none.
- **Agent-sized briefs within each phase.** Tasks 1.2 and 1.3 are near-identical shape for different services; they are instantiated from the same template per service and can run in parallel. Nothing in the plan hands an agent a brief spanning multiple services.
- **`NOT NULL` via `CHECK NOT VALID` + `VALIDATE`.** The naive `ALTER COLUMN ... SET NOT NULL` locks the table against writes for the duration of a full scan on large tables, which on 50M rows is user-visible. The two-step (`ADD CONSTRAINT ... CHECK (...) NOT VALID` then `VALIDATE CONSTRAINT`) takes a weaker lock for the validation. The migration brief for 3.1 should pick the lighter-lock version by default for any table over ~1M rows.
- **BI contract is honored structurally.** Phase 1 is additive (BI contract allows this without notice). Phase 5 removes application-level `"USD"` defaults, which is a code change, not a schema change, so the BI contract's "destructive schema change requires 30-day notice" is satisfied by phase 0.a and never violated by the plan.

---

## 3. Validation steps

A reviewer evaluating a staged migration plan should walk:

1. **Pause test.** For each phase boundary, ask: "if I stop here forever, does the system still work?" If the answer is "no, phase N+1 is required," the split is wrong — merge N and N+1 or re-cut the boundary.
2. **Response-shape test.** Walk down the state table column labelled "response shape." Is each row the same or a strict superset of the previous? If any field disappears mid-plan, there is an outage lurking.
3. **Gate signal test.** For each human gate, ask: "what metric or query are you reading?" If the answer is "wait a day," reject. If the answer is "the metric X reaches Y," accept.
4. **Rollback-per-phase test.** For each phase, ask: "what does revert look like?" If the answer requires reverting the previous phase too, those two phases should be one phase or the dependency should be reconsidered.
5. **Writer coverage test.** Count writers. Does phase 1 update *all* of them before any downstream phase expects the column filled? Missing a writer is the classic source of `NULL` rows that then poison the backfill or the `NOT NULL` constraint.
6. **Lock audit on the `NOT NULL` migration.** Specifically: does the plan hand the agent a brief that says "use `CHECK NOT VALID` then `VALIDATE`" or at least "don't block writes for the duration of a table scan"? If the brief is just "add `NOT NULL`," on a large table that brief ships an incident.
7. **Non-delegation audit.** Are any tasks marked human-gated that should not be? Are any marked agent that should be human? Business-rule decisions (which currencies to launch) belong on the human side; mechanical schema and code changes belong on the agent side.

---

## 4. Rubric or review checklist

Score 0 / 1 / 2. 12/16 passes; no dimension below 1.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Phased structure** | Single giant task. | Named phases but no gates between them. | Expand, backfill, enforce, contract phases with gates. |
| 2 | **Agent-sized briefs** | Any brief spans >1 service and >1 concern. | Mostly sized correctly, one outlier. | Every brief fits one service / one migration / one code path. |
| 3 | **Dependency ordering explicit** | No DAG. | Linear order. | DAG with parallelizable pairs identified. |
| 4 | **State table** | None. | Only final state named. | Per-phase snapshot of schema, writers, readers, response. |
| 5 | **Rollback per phase** | Not addressed. | Only "revert the PR" per phase. | Named rollback path per phase + confirmation it doesn't require touching the next. |
| 6 | **Observation gates on signal** | Time-based. | Metric named, threshold not. | Metric and threshold both named, dashboard/query location given. |
| 7 | **All writers updated before enforcement** | Missed one. | Updated but no explicit audit step. | Enumerated writers, and the plan updates them all before `NOT NULL`. |
| 8 | **`NOT NULL` locks addressed** | Plain `SET NOT NULL` on large table. | `SET NOT NULL` with no size caveat. | Chose the lower-lock pattern or justified why plain is safe at this table size. |

Immediate fail conditions:

- A single-PR migration that drops the old shape and adds the new shape in the same commit.
- `NOT NULL` added before all writers are filling the column.
- Backfill with no idempotency.
- A human gate expressed as "wait 24 hours" with no signal.
- `DEFAULT` on the `ADD COLUMN` statement for a 50M-row table (would rewrite the table under lock on older Postgres).

---

## 5. Common mistakes

- **Treating the migration as one big task.** The whole lesson: you cannot delegate "add multi-currency support" as one brief. The destination state is simple; the path is not.
- **Dropping the old shape before the new is observed.** The learner ships the API returning `{ amount, currency }` and simultaneously stops supporting `{ amount }` for downstream consumers. Mobile clients on pinned old versions break. The "contract" phase exists to be last.
- **Using a time gate instead of a signal gate.** "Wait 24 hours" is not an observation. The gate must read a metric. The metric must reflect the invariant you care about.
- **Backfill with no idempotency.** A backfill job that is "run once" is a backfill job that fails halfway through and leaves the operator with no way to resume safely. Every backfill brief should include idempotency as acceptance.
- **Forgetting a writer.** The import job gets forgotten; new rows written by the import job have `currency = NULL`; the `NOT NULL` migration fails or, worse, succeeds and then the next import job errors in production.
- **`ALTER TABLE ... SET NOT NULL` on a huge table.** On older Postgres, this acquires `ACCESS EXCLUSIVE` for the duration of a full table scan. For a 50M-row table that is a long outage. The `CHECK NOT VALID` + `VALIDATE CONSTRAINT` two-step pattern is the de facto fix.
- **Backfill in one transaction.** A single `UPDATE payments SET currency='USD' WHERE currency IS NULL` on 50M rows produces the worst possible outcome: a long lock, replica lag, and often an OOM on the writer. Chunk the backfill, rate-limit it, and commit per chunk.
- **Feature flag without a ramp.** The flag flipped from 0% to 100% instantly means the first bug touches all traffic. A ramp is part of the plan, not an afterthought.
- **No BI / downstream notice.** The learner plans the technical work beautifully but forgets that an external consumer has a 30-day notice clause. The plan ships on schedule and the BI pipeline silently breaks a quarter later.
- **Delegating product decisions to agents.** "Which currencies to support?" is not an agent task. Learners new to decomposition sometimes route this to a brief anyway.

---

## 6. References

- Exercise brief: `lessons/mod-005-decomposing-larger-work-for-agents/exercises/exercise-02-exercise-02-stage-a-migration.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-005-decomposing-larger-work-for-agents` in the learning repository — defines expand-contract and the staging vocabulary used here.
- Companion solution in this module: `../exercise-01-exercise-01-split-a-repo-wide-rename/SOLUTION.md` — the same pattern at the scale of a rename rather than a migration.
- Postgres docs on `ALTER TABLE ... SET NOT NULL` and `ADD CONSTRAINT ... CHECK ... NOT VALID` / `VALIDATE CONSTRAINT`: https://www.postgresql.org/docs/current/sql-altertable.html — authoritative reference for the lock trade-off cited in Phase 3.
- Fowler, *Parallel Change* (also known as expand-contract): https://martinfowler.com/bliki/ParallelChange.html — canonical statement of the pattern applied phase-by-phase above.
- NIST AI Risk Management Framework (AI RMF 1.0), *Govern 1.5* (lifecycle management, including rollback and staged deployment): https://www.nist.gov/itl/ai-risk-management-framework — governance framing for the human gates and the "deployable at every phase" invariant.

# Exercise 02 — Encode a Repeated Correction as a Skill: Reference Solution

## 1. Solution overview

The exercise asks the learner to take a correction they have given Claude Code more than once — a workflow, a convention, a "we don't do it that way here" — and encode it as a **skill**: a reusable, auto-loaded or on-demand instruction packet that lives in `.claude/skills/<name>/SKILL.md` (project scope) or `~/.claude/skills/<name>/SKILL.md` (user scope). Once encoded, the correction stops being a correction. It becomes behavior.

The learning trap is that most first attempts turn a single correction into a sprawling "how we do everything in this repo" doc. That is not a skill; that is a second `CLAUDE.md`. A skill should be **narrow, triggerable, and self-contained** — a model that reads the description decides *"this is relevant to the task in front of me"* and loads the body. If the skill's description could match any task, it will match no task well.

A strong answer does three things:

1. Names a specific, repeated correction from the learner's own history (or a realistic stand-in).
2. Produces a working `SKILL.md` (frontmatter + body) that is tight enough that an agent can execute from it without extra coaching.
3. Shows the reasoning behind the skill's **trigger description** — the single hardest part of authoring a skill.

---

## 2. Worked answer or implementation

### 2.1 The correction being encoded

> **Correction given repeatedly in the learner's project:** "When you add a new Alembic migration, you also need to update `docs/db/schema-overview.md` and add a backfill plan if the migration is non-null on an existing column. You forgot both again."

This is a classic skill candidate: three or four steps, triggered by a specific condition (adding a migration), hard to encode in a lint rule (the docs file is prose, and the backfill-plan rule has judgment in it), and *forgettable* — exactly the kind of context an agent will drop under task pressure if it is not written down.

### 2.2 The `SKILL.md` file

Location: `.claude/skills/add-alembic-migration/SKILL.md` at the repo root. Project-scoped so the whole team benefits.

```markdown
---
name: add-alembic-migration
description: Use when the user asks to add, create, generate, or modify an Alembic database migration, or when the task implies a schema change (adding a column, table, index, or constraint) in this repo's SQLAlchemy models. Walks the author through the three-step checklist the team requires for every migration PR.
---

# Add an Alembic Migration — Team Checklist

This project does not accept a migration PR that is only the migration file.
A migration lands as a three-part change. Follow the steps in order.

## Step 1 — Generate the migration

- Use `make migrate-new name="<short_snake_case_summary>"`. This wraps
  `alembic revision --autogenerate` with the right env.
- Review the generated file in `backend/alembic/versions/`. Autogenerate is
  **not authoritative** — in this repo it has historically missed:
  - `CHECK` constraints,
  - partial indexes (`WHERE ...`),
  - `ON DELETE` behavior for foreign keys.
  Scan the model diff and add anything autogenerate skipped by hand.

## Step 2 — Update `docs/db/schema-overview.md`

- Find the section for the table you touched.
- Update the column list / constraints inline.
- If you added a table, add a new section in the correct alphabetical slot.
- Do not delete historical notes about dropped columns; strike them through
  with `~~like this~~` and leave a short why-dropped note.

## Step 3 — If the migration adds a NOT NULL column or a new constraint to an existing table, write a backfill plan

Append a block to the migration file as a docstring under the `revision = "..."`
line. The block has four fields:

- `pre_deploy`: SQL or ops to run before the deploy that enables the new
  constraint. Usually a backfill `UPDATE` run in batches.
- `rollout`: what order the deploy sequence takes (code first, then migration;
  or migration first, then code).
- `rollback`: what the rollback step is if the deploy fails after the migration.
- `verification`: the query that proves the backfill is complete and the
  constraint is holding.

Example skeleton:

```python
"""add_not_null_phone_to_users

Revision ID: 0123abc
Backfill plan:
    pre_deploy: UPDATE users SET phone = '' WHERE phone IS NULL; (batched 10k)
    rollout:    migration first (nullable), code deploy, then this revision
    rollback:   ALTER TABLE users ALTER COLUMN phone DROP NOT NULL;
    verification: SELECT count(*) FROM users WHERE phone IS NULL; -- must be 0
"""
```

## Verification before you report "done"

- `make migrate-up && make migrate-down && make migrate-up` succeeds on a
  clean local DB.
- `docs/db/schema-overview.md` shows up in `git status`.
- If the migration is non-null-on-existing, the backfill-plan block is
  present in the migration file.

## Do not

- Do not edit a previously merged migration file. Add a new one that fixes
  or supersedes it.
- Do not combine an unrelated schema change with the primary one in the
  same migration — one logical change per revision.
- Do not report the task complete until the three artifacts above are all
  staged.
```

### 2.3 Decision rationale — why each part of the skill is shaped this way

**The frontmatter is the whole skill's ad budget.** A Claude Code session that enters the repo sees the list of available skills by their `description` fields. The body is only loaded if the description matches. A description that says *"helps with migrations"* will be eclipsed by any other skill that is more specific. The description in this solution does three things:

1. **Enumerates concrete trigger verbs.** "add, create, generate, or modify" — the author of the next task will use one of these words; the model matches on it.
2. **Lists the inferred triggers too.** "or when the task implies a schema change (adding a column, table, index, or constraint)" — so the skill fires even when the user says "add a `phone` column to users" without using the word "migration."
3. **States the deliverable.** "the three-step checklist the team requires" — tells the model what loading the skill will buy it.

The body is three numbered steps, in the order a correct submission would execute them. Steps are not aspirational; each one names concrete files, commands, and the project-specific pitfalls (autogenerate gaps, strike-through convention, backfill-plan fields).

The **Verification** section is small but load-bearing. It is the agent's own acceptance check — a skill whose finish line is unstated turns into "I did step 1 and forgot step 2," which is the original bug the skill is trying to fix. The "Do not" section fences off the three mistakes this correction has caused in the past.

### 2.4 Why this is a skill and not something else

| Candidate home for the rule | Why it does not fit |
|---|---|
| `CLAUDE.md` | Would be loaded on every turn even for frontend-only tasks. The rule is only relevant when a migration is in play; a skill is loaded only when relevant. |
| A lint rule | The schema-overview step is a prose file update; linters cannot judge it. The backfill plan has judgment in it (batch size, rollout order). |
| A code comment in the Alembic env | Readable only by someone already reading the env file — the agent writing the model change may never open it. |
| A PR template checklist | Catches the mistake at review time, not at authoring time. A skill moves the rule upstream to the author. |
| A stop hook | Would block completion, but can only check *mechanical* signals ("is `docs/db/schema-overview.md` in the diff?"). A hook plus the skill is best; the skill guides, the hook verifies. |

A skill is the right tool specifically because the correction is **triggerable, multi-step, and partly judgmental**. Any one of those features alone might point at a different home; all three together point at a skill.

### 2.5 The discipline of narrowness

A tempting second draft of this skill would broaden it to "Database Work" and include seed data, performance tuning, and the read-replica rules. That version would be more generally useful in theory and less useful in practice: the description would match too much, the body would be too long, and the agent would wade through four unrelated sections to find the one it needs.

The rule of thumb: if the skill's description could plausibly match two unrelated tasks, split it into two skills.

Possible siblings (not written here, but named in the folder so the pattern is visible):

- `.claude/skills/add-seed-data/SKILL.md`
- `.claude/skills/write-ops-runbook/SKILL.md`

Each would have its own tight description and its own body.

---

## 3. Validation steps

A reviewer should walk these in order:

1. **Does the description name a specific trigger?** Read only the frontmatter. If you cannot tell when this skill should fire, the description is too vague. Rewrite until a one-line reader can see the trigger.
2. **Does the description include both explicit and implicit triggers?** Users may say "add a migration" or "add a `created_at` column to users." Both should match. If the skill only matches the literal word "migration," it will miss half its real-world calls.
3. **Is the body executable without external coaching?** Pretend you are the agent. Load the body, and execute. Any step that requires asking a question has a hole in it.
4. **Does the body cite concrete repo paths, filenames, and commands?** A skill of generic prose ("update the schema docs") is a wish. A skill with `docs/db/schema-overview.md` and `make migrate-new` is a tool.
5. **Does the body end with a verification block?** Without a self-check, the skill produces the same half-done output the correction was trying to prevent.
6. **Does the file live at the right scope?** Project-wide conventions go in `.claude/skills/` at the repo root. Personal conventions go in `~/.claude/skills/`. A personal convention in a project skill will pollute the team; a team convention in a personal skill will not be shared.
7. **Spot-check by actually invoking it.** Open a session in a scratch branch, ask Claude to add a trivial column migration, and confirm that: (a) the skill fires, (b) all three artifacts land, and (c) the agent does not re-ask for the information already in the skill.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. 10/14 passes; no single dimension may score 0.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Correction is specific and repeated** | A generic preference. | A one-off correction from this week. | A correction given multiple times, across sessions, across tasks. |
| 2 | **Skill scope is right** | A sprawling "how we work" doc. | Covers one topic with some drift. | Narrow enough that the description matches one and only one class of task. |
| 3 | **Frontmatter `name` and `description`** | Missing or malformed. | Present but vague. | Enumerates explicit verbs, implicit triggers, and the deliverable. |
| 4 | **Body is executable** | Prose only. | Prose + some commands. | Commands, file paths, and project-specific pitfalls. |
| 5 | **Verification / acceptance block** | Absent. | Vague ("make sure it works"). | Concrete checks the agent can run on itself before reporting done. |
| 6 | **Explicit "do not" fences** | Absent. | A soft "prefer not." | Hard-line prohibitions tied to past failures. |
| 7 | **Correct scope placement** | Uncertain or wrong scope. | At the right scope but in an odd place. | Clearly project-scoped or user-scoped with a one-line reason. |

Immediate fail conditions:

- Skill description could apply to any migration/testing/refactor task equally — too broad.
- The body duplicates content already in `CLAUDE.md` or the README.
- Skill body has no concrete file paths, no commands, or no verification.
- Skill was written for a correction the learner has never actually given — speculative skills bloat the skills list without catching real mistakes.

---

## 5. Common mistakes

- **One skill per convention bucket, not per correction.** Learners write `skills/testing/SKILL.md` as a dump of every testing rule. The model has to read all of it to find the one rule that applies, which defeats the on-demand loading. Prefer small skills with sharp descriptions.
- **Descriptions that describe the content, not the trigger.** "This skill explains our migration process" is backwards. The description's job is to help the model decide *when* to load the skill, not what the skill says. "Use when the user asks to add or modify an Alembic migration" is the right shape.
- **Treating skills as a search engine.** Skills do not appear by searching; they appear by matching the current task description. A skill that fires reliably starts with the trigger in the description.
- **Forgetting the verification step.** A skill without "how to tell you're done" produces the exact bug the correction was fighting. The verification block is cheap and prevents the regression.
- **Writing skills for things that only happened once.** The cost of a skill is a line in the global skill list and some context budget every session. One-off corrections should stay as corrections. Only encode what has been repeated.
- **Skill location mismatch.** A team convention put in `~/.claude/skills/` only helps the author; a personal shortcut put in `.claude/skills/` pollutes the team's context. Pick deliberately.
- **Hidden judgment in the "do" steps.** "Add a backfill plan when appropriate" is not a step. "Add a backfill plan when the migration adds a NOT NULL column or a new constraint to an existing table" is. Move the judgment into the trigger.
- **Skills that conflict with `CLAUDE.md`.** When a skill and `CLAUDE.md` disagree, the agent will pick one and look wrong under the other. Audit for overlap; the skill should be *more specific*, not *in tension*.
- **No "do not" section.** Positive guidance only tells the agent what to do; it does not fence off the adjacent bad behaviors. The three-line "Do not" block is some of the highest-value content in a skill.
- **Letting the skill grow forever.** Every new wrinkle tempts an append. Audit skills quarterly — if a section has not fired in six months, delete it.

---

## 6. References

- Exercise brief: `lessons/mod-004-repository-level-context/exercises/exercise-02-exercise-02-encode-a-repeated-correction-as-a-skill.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-004-repository-level-context` in the learning repository — introduces skills as one of the four layers of repository-level context (alongside `CLAUDE.md`, hooks, and slash commands).
- Official Claude Code documentation: *Skills* (https://docs.claude.com/en/docs/claude-code/skills) — defines the `.claude/skills/<name>/SKILL.md` layout, the required frontmatter (`name`, `description`), and the on-demand loading model this solution assumes. <!-- needs-research: confirm exact URL slug if docs reorganize. -->
- Related official documentation: *Manage Claude's memory* / `CLAUDE.md` (https://docs.claude.com/en/docs/claude-code/memory) — the always-loaded counterpart; the "why this is a skill, not `CLAUDE.md`" rationale leans on the difference. <!-- needs-research: confirm exact URL slug if docs reorganize. -->
- Previous solution in the sequence: `mod-004-repository-level-context/exercise-01-exercise-01-write-a-claudemd` (same repo) — writing `CLAUDE.md`; this exercise is the next lever when a rule is too narrow to belong there.
- NIST AI Risk Management Framework (AI RMF 1.0), *Manage 1.3* — reusable mitigations for known failure modes of an AI system; a skill is a concrete per-repository instance of that practice: https://www.nist.gov/itl/ai-risk-management-framework

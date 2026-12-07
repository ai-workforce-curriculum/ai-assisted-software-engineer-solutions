# Exercise 01 — Write a CLAUDE.md: Reference Solution

## 1. Solution overview

The exercise asks the learner to write a `CLAUDE.md` for a real (or realistically-scoped) repository. `CLAUDE.md` is Claude Code's auto-loaded project memory: when Claude Code starts in a working directory, it reads `CLAUDE.md` files (project, user, and parent-directory scopes) and keeps that content in context for the whole session. That makes it the highest-leverage file in the whole repository-context toolkit — one well-written `CLAUDE.md` eliminates dozens of small corrections per week.

The learning trap this exercise is designed to catch is that **most first-attempt `CLAUDE.md` files are either a glossary or a tutorial**. Neither is useful. A glossary ("this project uses React, TypeScript, Postgres") repeats what the agent can read from `package.json`. A tutorial ("to run the tests, do X; to deploy, do Y") duplicates the README. A good `CLAUDE.md` contains the information the agent **cannot derive from the code or the README** — conventions, non-obvious invariants, "we got burned by this" rules, and pointers to where the real context lives.

A strong answer does three things:

1. Produces a concrete `CLAUDE.md` of about 40–150 lines for a worked example repo.
2. Names, per section, **why** the content is in `CLAUDE.md` and not in a README, a linter, or a code comment.
3. Demonstrates the discipline of **leaving things out** — the agent can read `package.json`, so you don't tell it the tech stack; the linter will catch tab-vs-space, so you don't write that down either.

---

## 2. Worked answer or implementation

### 2.1 The target repository (grounding for the file)

Assume a mid-sized Python + TypeScript monorepo: a FastAPI backend (`backend/`), a React frontend (`frontend/`), shared TypeScript types (`packages/shared/`), infra as Terraform (`infra/`), and a thin CLI (`cli/`). Postgres + Redis are the stateful dependencies. The team is ~8 engineers; they use GitHub, pytest, Playwright, and a feature-flag service. A payment integration exists in `backend/payments/`.

The worked `CLAUDE.md` below targets this repo.

### 2.2 The `CLAUDE.md` file

```markdown
# Project Context for Claude Code

This file is auto-loaded into Claude Code sessions in this repo. It captures the
conventions and invariants an agent would not discover by reading code, because
they live in incidents, retros, and team conversations.

## What this repo is
- A multi-tenant SaaS billing dashboard. Revenue flows through `backend/payments/`;
  changes here require a payments reviewer (see CODEOWNERS).
- Four surfaces: `backend/` (FastAPI), `frontend/` (React), `cli/` (ops tool),
  `infra/` (Terraform). Shared types in `packages/shared/`.

## How we work
- Branch from `main`. Small PRs (<400 lines of diff) merge same-day; larger PRs
  stall and should be split. If a change crosses `backend/` + `frontend/`, open
  two PRs where the backend lands first and is backwards-compatible with the old
  frontend for at least one deploy.
- Every PR needs a failing test (bug fix) or a new test (feature). No test, no
  merge, no exceptions. This rule exists because we shipped three silent
  regressions in Q2 2026 with "no test needed" PRs; the rule was adopted in the
  Q3 retro.
- CI runs on every push. If `pytest` or `playwright` is red, do not propose
  "just rerun CI" — investigate the root cause.

## Non-obvious invariants (please read)
- `backend/payments/` never writes to the DB without first taking an advisory
  lock keyed on `(tenant_id, idempotency_key)`. Any new write path here must
  acquire the lock or it will create double-charges under retries. See
  `backend/payments/locks.py` for the helper.
- The `users.email` column is case-insensitive at the unique-index level but
  case-preserving in storage. Compare with `lower(email)`; display as-stored.
- `frontend/` depends on `packages/shared/` by workspace link, not by publish.
  If you change a type in `packages/shared/`, both `backend/` codegen and
  `frontend/` typecheck must pass in the same PR. Do not bump a shared-types
  version "to unblock" — fix the call sites.
- The `cli/` is run by on-call during incidents. It must not require network
  access to start up (no boot-time config fetches). Flags default to safe no-ops.

## Dependencies and tooling
- Package manager: `uv` for Python, `pnpm` for Node. Do not introduce `pip` or
  `npm` lockfiles.
- Database migrations: `alembic` only, via `make migrate`. Do not edit prior
  migration files; add a new one.
- Feature flags: use the `flags.is_on("flag_name", tenant_id)` helper from
  `backend/flags/`. Do not read env vars directly for behavior switches.

## Conventions that linters do not catch
- Error messages shown to end users live in `frontend/src/copy/errors.ts` or
  `backend/errors/catalog.py`, never inline. This is for translation.
- Logs that mention a tenant must include `tenant_id` as a structured field,
  not inline in the message string. The log parser in Datadog depends on this.
- Public API routes return envelope `{ data, meta, errors }`. Internal routes
  (`/internal/*`) return bare payloads. Do not mix the two shapes.

## What is intentionally out of scope for this file
- Tech stack listing — see `pyproject.toml`, `package.json`.
- How to run the app locally — see `README.md`.
- Code style — enforced by `ruff`, `eslint`, `prettier`. If you want to know
  the rule, look at the config; do not infer it.

## When in doubt
- Ask before writing a new top-level directory.
- Ask before adding a dependency to `backend/` or `frontend/` root
  `pyproject.toml` / `package.json`.
- Ask before touching `backend/payments/` or `infra/prod/`.
- Prefer small, reversible edits over large speculative refactors.
```

That's ~85 lines. It is deliberately boring, deliberately specific, and deliberately short.

### 2.3 Decision rationale — why each section earns its spot

Reading `CLAUDE.md` is a cost paid on every turn, every session, by every agent in the repo. Content that does not change behavior should be removed. Walking the file top-to-bottom:

| Section | Why it is in `CLAUDE.md` and not elsewhere |
|---|---|
| **What this repo is** | The directory names tell you the shape; they do not tell you which surface carries revenue. "Revenue flows through `backend/payments/`" tells the agent to be cautious there in a way a `ls` cannot. |
| **How we work** | PR size, test-with-every-PR, backwards-compat rule — these are team norms. The repo enforces none of them in code, so if `CLAUDE.md` does not mention them, the agent will produce PRs the humans will bounce. Each rule is given a *reason*, because the agent should be able to generalize to edge cases. |
| **Non-obvious invariants** | The highest-value section. These are the facts that, if the agent does not know, it will silently violate — the kind of thing that passes tests and reviews and causes an incident at 2 a.m. Each one was earned in blood. |
| **Dependencies and tooling** | The repo contains `uv.lock` and `pnpm-lock.yaml`, but a confused agent will reach for `pip install` out of habit. One line prevents a week of lockfile churn. |
| **Conventions that linters do not catch** | The most useful filter: if the linter catches it, do not write it here. If a human has caught it in review more than twice, it probably belongs here. |
| **Out of scope** | Prevents the file from growing. Every time someone wants to add "this project uses Postgres," this section pushes back. |
| **When in doubt** | The agent's default should be to ask about load-bearing decisions. Four concrete triggers are better than a vague "please be careful." |

### 2.4 What this `CLAUDE.md` is deliberately *not* doing

- **Not teaching the stack.** The agent can read `package.json`. Telling it "we use React" is a waste of 50 tokens on every turn.
- **Not reproducing the README.** The README is for humans running this locally for the first time. `CLAUDE.md` is for an agent that already has the code checked out. Different audience, different content.
- **Not a style guide.** `ruff`, `eslint`, `prettier` do that. The only style rules in `CLAUDE.md` are the ones the linter *cannot* check (error catalogs, log field discipline, envelope shapes).
- **Not a tutorial.** No step-by-step instructions. Agents do not learn by walkthrough; they learn by constraint.
- **Not a decision log.** When a rule is in `CLAUDE.md`, the *reason* is one line so the agent can generalize. The full ADR, if any, lives in `docs/adr/`.
- **Not every rule the team has.** Rules that have never been violated by an agent do not need to be in this file. Keep it earned-by-incidents.

### 2.5 How to update the file over time

Treat `CLAUDE.md` as a living artifact. Three triggers for an update:

1. **An agent made the same mistake twice.** Add an invariant. This is the dominant update path.
2. **A team norm changed.** E.g. you now enforce a one-reviewer-per-payments-PR rule. Update "How we work."
3. **Something in `CLAUDE.md` turned out to be wrong, stale, or no longer earned.** Delete it. A `CLAUDE.md` that lies is worse than one that is silent.

Avoid the "we should add this just in case" update — that is the glossary trap starting over.

---

## 3. Validation steps

A reviewer evaluating a learner's `CLAUDE.md` should run these checks:

1. **Length check.** If the file is over ~200 lines, it is almost certainly duplicating the README or a design doc. If it is under ~30 lines for a nontrivial repo, it is probably missing the invariants section.
2. **The "could I derive this from the code?" test.** Pick three statements at random. If an agent with repo access could derive each from `package.json`, `README.md`, or the linter config, those lines are waste.
3. **The "would a new engineer have asked this in week one?" test.** Pick three other statements. If a new human engineer would have had to ask about each, the line is pulling its weight.
4. **Invariants have reasons.** Every non-obvious invariant should carry a one-line *why*. Without the why, the agent cannot generalize to adjacent cases.
5. **Nothing that belongs in a linter is in `CLAUDE.md`.** Tabs vs. spaces, line length, import order — if the project has `eslint` or `ruff`, those lines should not be here.
6. **"Out of scope" section exists.** The most reliable sign a learner understands the file's role is that they have written down what the file is *not* for.
7. **"When in doubt" has concrete triggers.** Vague "please be careful" is a pass-fail signal of a weak file. Concrete "ask before touching X" is a pass signal.
8. **Spot-check by loading it.** Start a Claude Code session in the repo, give it a small task adjacent to one of the invariants, and verify the invariant is actually respected. If Claude violates it, the file is either not being loaded or the rule is phrased too weakly.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. 10/14 passes; no single dimension may score 0.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **File is loaded and lands under 200 lines** | Not present, or >400 lines. | Present but long or in the wrong scope. | Project-level `CLAUDE.md`, ~40–150 lines. |
| 2 | **Non-obvious invariants section** | Absent. | A few rules with no reasons. | At least three invariants, each with a *why* line. |
| 3 | **Team-norm section (PR size, test expectations, review rules)** | Absent. | Mentioned but unactionable. | Rules an agent can apply without a reviewer intervening. |
| 4 | **Dependencies and tooling pins** | Absent. | Lists stack. | Names the one or two tools whose defaults are *different* from the agent's defaults (package manager, migration tool, flag helper). |
| 5 | **Conventions linters do not catch** | Absent. | Lists style rules the linter already catches. | Lists only rules that linters cannot or do not enforce. |
| 6 | **Out-of-scope section** | Absent. | Vague. | Enumerates what the file is *not* for (stack, local-run, style). |
| 7 | **When-in-doubt triggers** | Absent or vague. | "Be careful." | At least three concrete ask-first triggers. |

Immediate fail conditions:

- The file is a tech-stack listing and nothing else.
- The file reproduces README content verbatim.
- Invariants are stated without any reason, so the agent cannot generalize.
- The file contradicts itself or current code (e.g. "we use `pip`" when `uv.lock` is in the repo).

---

## 5. Common mistakes

- **Glossary mode.** "This project uses TypeScript, React, Postgres, Redis…" The agent can read the lockfiles. Tokens spent telling it the stack are tokens not spent constraining its behavior.
- **README duplication.** If your `CLAUDE.md` tells the agent how to run `pnpm install` and `pytest`, you have written a second README. The agent is not setting the repo up from scratch each session.
- **Rules without reasons.** "Always use `uv`." Fine, but *why*? If the agent cannot generalize to "also use `uv` for scripts," the rule fails in new contexts. One-line reasons are cheap and raise the ceiling of what the rule covers.
- **Over-long files.** Past ~200 lines the file starts to crowd out the task context. Trim ruthlessly; a 1000-line `CLAUDE.md` loses the invariants in the noise.
- **Style rules duplicated from linter configs.** If the repo has `ruff`, do not write "no unused imports" in `CLAUDE.md`. Delete it. Trust the linter; use the file for things the linter cannot see.
- **"Soft" rules.** "Prefer not to add dependencies" reads as optional. "Do not add a dependency without asking" reads as a hard line. The agent treats the file as a contract — write hard lines where you mean hard lines.
- **Rules nobody actually follows.** If the team routinely violates the rule in `CLAUDE.md`, the agent will too (by example in the git history) and the file loses credibility. Either enforce the rule or remove it.
- **No update cadence.** `CLAUDE.md` written once and never revisited rots fast. Add a "we update this when" line to your own process. The exercise solution shows three triggers.
- **Project-level file placed at the wrong scope.** A `~/.claude/CLAUDE.md` (user-level) applied to a project problem will leak personal preferences into team context; a project-level file in a subdirectory may miss sibling projects. Place `CLAUDE.md` at the repo root for repo-level scope.
- **Invariants that duplicate code comments.** If the rule is already enforced by a check in the code, the check is the source of truth — just name the file. "See `backend/payments/locks.py`" is more durable than re-explaining the lock logic.

---

## 6. References

- Exercise brief: `lessons/mod-004-repository-level-context/exercises/exercise-01-exercise-01-write-a-claudemd.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-004-repository-level-context` in the learning repository — introduces repository-level context (`CLAUDE.md`, skills, hooks, slash commands) as the four layers that let a team's conventions survive contact with an agent.
- Official Claude Code documentation: *Manage Claude's memory* / *CLAUDE.md* (https://docs.claude.com/en/docs/claude-code/memory) — defines the project-, user-, and parent-scope `CLAUDE.md` loading rules that this solution assumes. <!-- needs-research: confirm exact URL slug if docs reorganize. -->
- NIST AI Risk Management Framework (AI RMF 1.0), *Govern 1.2* and *Map 3.1* — documenting the operational context in which an AI system is deployed is a named control; `CLAUDE.md` is a concrete instance of that control at the repository scope: https://www.nist.gov/itl/ai-risk-management-framework
- Previous solution in the sequence: `mod-002-writing-briefs-and-spec-driven-delegation/exercise-03-exercise-03-build-a-context-package` (same repo) — context packaging at the task level; `CLAUDE.md` is the always-on counterpart that persists across tasks.

# Exercise 04 — Design a Slash Command: Reference Solution

## 1. Solution overview

The exercise asks the learner to design and author a **custom slash command**: a reusable, named workflow that lives in `.claude/commands/<name>.md` (project scope) or `~/.claude/commands/<name>.md` (user scope). Slash commands are the place for **explicit, user-triggered workflows** the team wants done the same way every time — "review this PR the way we review PRs," "cut a release," "prepare a migration," "answer this support ticket." They sit alongside `CLAUDE.md` (always loaded), skills (on-demand loaded), and hooks (mechanical gates) as the fourth layer of repository-level context.

The learning trap this exercise catches is that most first attempts end up looking like either:

1. **A skill with a slash.** A workflow that would fire implicitly anyway gets wrapped in a slash command and now has to be remembered. If the user forgets to type `/thing`, nothing happens. Prefer a skill when the trigger is implicit; prefer a slash command when the trigger is explicit.
2. **A shortcut for a one-liner.** `/fmt` that runs `prettier --write .` is a terminal alias, not a slash command. Slash commands pay their weight when they orchestrate judgment and context, not when they shave three keystrokes.

A strong answer does three things:

1. Picks a workflow the team runs the same way every time, where the user is the natural trigger.
2. Produces a working `<name>.md` file with the right frontmatter and a body tight enough to be executable.
3. Names the delta from a skill — *why this is a slash command and not a skill*.

---

## 2. Worked answer or implementation

### 2.1 The workflow being encoded

> **`/triage-issue`** — Given a GitHub issue URL or number, walk a consistent triage: read the issue, cross-reference existing related issues and PRs, propose a severity, propose an owning team, suggest a repro if none is present, and write a one-paragraph summary comment back on the issue.

Triage is a good slash command candidate because:

- The user is the natural trigger — triage happens on demand, not every session.
- The steps are fixed; the judgment lives inside the steps (severity, team), not around them.
- The deliverable is specific: a single comment on an issue, with a defined shape.
- The team has drifted into inconsistent triage comments before — a slash command locks the shape.

### 2.2 The `/triage-issue` command file

Location: `.claude/commands/triage-issue.md` at the repo root. Project-scoped so the whole team shares the triage shape.

```markdown
---
description: Triage a GitHub issue end-to-end — read it, cross-reference, propose severity and owner, suggest a repro if missing, post a one-paragraph triage comment on the issue.
argument-hint: <issue url or number>
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash(gh issue view:*)
  - Bash(gh issue list:*)
  - Bash(gh issue comment:*)
  - Bash(gh pr list:*)
---

# /triage-issue

You have been asked to triage the GitHub issue referenced by the user's
argument: $ARGUMENTS.

Follow the steps below in order. Do not skip steps and do not post the
triage comment until the final step.

## Step 1 — Read the issue

Run `gh issue view $ARGUMENTS --json number,title,body,author,createdAt,
labels,assignees,comments`. Summarize the reported problem in two or three
sentences. If the issue is ambiguous or trivially a duplicate on its face,
say so and stop before step 2 — do not invent a repro for a vague report.

## Step 2 — Cross-reference

Search for likely duplicates and related items:

- `gh issue list --search "<key noun from title>" --state all --limit 10`
- `gh pr list --search "<key noun from title>" --state all --limit 10`
- Grep this repo for the function names / error strings mentioned in the issue
  body so you can point at the code the issue is about.

List up to three related issues or PRs with one-line context each. If the
issue is a likely duplicate of an existing open one, call that out
explicitly — triage stops there and the comment proposes closure.

## Step 3 — Propose a severity

Use this repo's severity ladder (from `docs/triage/severity.md`):

- `sev-1` — user data loss or outage.
- `sev-2` — a core flow fails for a majority of users or a minority of paid
  users.
- `sev-3` — a non-core flow is broken; a workaround exists.
- `sev-4` — cosmetic / edge case / request for enhancement.

Pick one. Give a one-sentence justification tied to the issue content. If
you cannot tell, propose `sev-3` and name the question whose answer would
move it up or down.

## Step 4 — Propose an owning team

Use `.github/CODEOWNERS` as the authoritative mapping. Look at the files or
areas the issue implicates (from Step 2) and read off the owners. Name the
primary team and, if applicable, a secondary. If the issue crosses multiple
teams, name the one that owns the user-visible surface and flag the others.

## Step 5 — Suggest a repro if one is missing

If the issue has no reproduction steps, propose a minimal one based on the
reported symptoms and the code you found in Step 2. Keep it under five
steps. Do not run the repro; do not file secondary issues.

## Step 6 — Post the triage comment

Compose the comment in this exact shape, then post it with
`gh issue comment $ARGUMENTS --body "<comment>"`:

```
Triage:
- Summary: <two or three sentences from Step 1>
- Related: <bulleted list of up to three related issues/PRs from Step 2, or "none found">
- Severity proposal: <sev-N> — <one-sentence why, from Step 3>
- Owning team: <team> (secondary: <team-or-"none">)
- Repro proposal (if the issue lacked one): <five numbered steps or "n/a">

(Triage generated with the /triage-issue command; please confirm or adjust.)
```

## Do not

- Do not label or assign the issue. Labeling and assignment are the owning
  team's call, informed by this triage comment.
- Do not close the issue. Even obvious duplicates get closed by a human
  with a "closed as duplicate of #N" rationale.
- Do not post more than one triage comment per invocation. If the triage
  comment already exists (grep the comments from Step 1), stop after Step 5
  and summarize for the user instead.
- Do not continue past Step 1 if the issue report is too vague to be
  actionable. Report that back to the user and let them get more info from
  the reporter.
```

### 2.3 Decision rationale — why each part of the command is shaped this way

**Frontmatter does three jobs:**

- `description` tells the slash-command picker (and the agent, if a skill-like heuristic picks it up) what this command does. It leads with the action verbs so the shape is obvious.
- `argument-hint` tells the user what to pass. Slash commands with no argument hint collect wrong input.
- `allowed-tools` fences the command to only the tools it needs. `gh` is permitted but scoped to the subcommands this workflow uses — Claude Code's permission syntax accepts either `Bash(gh issue view:*)` or the equivalent `Bash(gh issue view *)` for a trailing wildcard (see [Configure permissions → wildcard patterns](https://code.claude.com/docs/en/permissions)). A broad `Bash(*)` permission would be a security and footgun regression over just typing the commands by hand.

**The body is ordered steps, each one single-purpose and each one producing a single artifact that feeds the next.** This ordering matters: without it, Claude will interleave steps (post the comment before finishing cross-reference) and the triage shape drifts. The "Do not" fences are present for the two most common past drifts — labeling without human sign-off, and posting duplicate triage comments on an already-triaged issue.

**`$ARGUMENTS` is referenced inline.** Claude Code substitutes all arguments passed on invocation for `$ARGUMENTS` when the command runs (see [Slash commands docs](https://code.claude.com/docs/en/slash-commands)), which is how the issue URL or number flows through to the `gh` calls. The command is written so the substitution happens at predictable places, not inside a sentence where a punctuation glitch could break things.

### 2.4 Why this is a slash command and not something else

| Candidate home for the workflow | Why it does not fit |
|---|---|
| `CLAUDE.md` | Would mean this guidance is loaded on every session, even when nobody is triaging. Waste of the always-on context budget. |
| A skill | A skill fires when the current task *looks like* triage. But triage is a batch activity — we open the dashboard, pick an issue, and triage it. That's an explicit user action, not an implicit task pattern. A slash command fits the trigger shape. |
| A hook | Hooks fire on tool events; triage is an initiated workflow, not a reaction to a tool event. |
| An ops runbook in `docs/` | Documentation is for humans. The agent can read it, but then the user has to remember to invoke it; the slash command is the invocation. |
| A GitHub Action | An Action could post a stock triage comment, but it has no agent — no severity judgment, no cross-reference, no "this looks like a duplicate of #N." The whole point of this command is the agent's reading. |

The rule of thumb: a workflow where the **user decides it is time to run it** and wants **the same shape every time** is a slash command.

### 2.5 The discipline of one command, one shape

A tempting second draft would roll triage, label-application, and assignment into one command. That version would be more "powerful" and worse. Each extra step adds a decision the user did not opt into when they typed `/triage-issue`. If the user wanted to label, they would have typed `/label` or done it in the UI. Slash commands that overreach train the team to not trust the command, which defeats the point.

The sibling commands that could exist in `.claude/commands/` without stepping on this one's toes:

- `/review-pr` — the team's PR review pattern.
- `/cut-release` — bump version, write changelog, open the release PR.
- `/draft-rfc` — scaffold an RFC in `docs/rfcs/` from a topic.

Each one is a distinct explicit workflow. Each one has its own tight scope. None overlap with this command's steps.

### 2.6 Scope and lifecycle

- **Project-scoped** at `.claude/commands/triage-issue.md`. Committed to the repo. Any teammate (or the agent running in CI) invokes it the same way.
- **Reviewed in PRs.** Changes to the triage shape are changes to team process; they belong in a PR with reviewers who care about the shape.
- **Audit cadence.** Review quarterly. If the severity ladder in `docs/triage/severity.md` changes, this command should change with it in the same PR. If a step is routinely being hand-overridden by the user, that is a signal the step needs to be fixed in the command, not that the command is unused.

### 2.7 How this composes with the rest of the context layers

- `CLAUDE.md` tells the agent how this repo works in general — it may name `CODEOWNERS` as authoritative for team mapping.
- A skill like `cross-reference-github` could handle the "search for likely duplicates" step if it grew complex; the slash command would invoke that skill.
- A Stop hook does not help triage — nothing mechanical to gate.
- The slash command is the entry point; the other three layers are what it leans on.

---

## 3. Validation steps

A reviewer should walk these in order:

1. **The command runs end-to-end on a real issue.** Pick a benign existing issue in a scratch repo, run `/triage-issue <url>`, and confirm that the agent completes all six steps and posts a comment in the specified shape.
2. **The command is explicitly triggered, not implicitly fired.** Open a fresh session and describe a task that could be mistaken for triage ("look at issue 42"). The command should not auto-run; the user is the trigger.
3. **The command stays in its lane.** The agent should not label, assign, or close the issue — the "Do not" fences are not advisory.
4. **Frontmatter is present and correct.** `description`, `argument-hint`, and `allowed-tools` all exist, and `allowed-tools` is scoped (no `Bash(*)` blank check).
5. **`$ARGUMENTS` is referenced at least once and substitutes cleanly.** Run the command with a URL and with a bare number; both should work.
6. **The command stops when it should.** Run it twice on the same issue. The second run should see the existing triage comment and stop after Step 5, as the body instructs.
7. **The command can be re-authored by a teammate.** Hand the file to another engineer, ask them to add `sev-5` to the ladder. If they have to hunt around for what the command assumes, the file is under-documented.
8. **Scope sanity check.** If the file is at `~/.claude/commands/` instead of the repo, the whole team cannot see the command — flag it.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. 10/14 passes; no single dimension may score 0.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Workflow is explicit-trigger-shaped** | A workflow that should be a skill (implicit trigger). | Explicit but could overlap with an existing skill. | Clearly "the user types this and wants it the same way every time." |
| 2 | **Frontmatter: `description`, `argument-hint`, `allowed-tools`** | Missing or malformed. | Partial. | All three present, `allowed-tools` scoped. |
| 3 | **Body is ordered, single-artifact steps** | Prose only. | Steps but under-specified. | Each step has an action, an output, and a reference to the next step. |
| 4 | **`$ARGUMENTS` substitution works in practice** | Not used. | Used but fragile. | Referenced cleanly, works on URL and bare number. |
| 5 | **Fences and "Do not" clauses** | Absent. | Soft preferences. | Hard lines tied to past drift. |
| 6 | **Scope is correct** | Wrong scope. | Project-scoped but committed oddly. | `.claude/commands/<name>.md` at the repo root, reviewable like any other code. |
| 7 | **Delta-vs-skill is articulated** | Not stated. | Mentioned in prose. | The rationale names *why this is a slash command and not a skill or a hook*. |

Immediate fail conditions:

- Command runs steps out of order or skips the "stop if already triaged" fence.
- Command performs the fenced-off actions (label, assign, close).
- `allowed-tools` is `Bash(*)` or equivalent blank check.
- Command tries to replicate `CLAUDE.md` content inline instead of referencing it.

---

## 5. Common mistakes

- **Writing a skill and calling it a command.** If the workflow would fire implicitly when the user describes a task, it is a skill. A command earns its keep when the user wants an *explicit* trigger they can run deliberately.
- **The vanity command.** `/greet`, `/help-me-think`, `/explain-this` — these do not pay their weight. Commands should orchestrate judgment and context, not provide shortcuts for thinking out loud.
- **Terminal-alias commands.** `/fmt`, `/tests`, `/lint` are usually better as Makefile targets or shell aliases. A slash command is overkill for a one-liner the shell already runs.
- **Frontmatter without `allowed-tools`.** The absence of a scope default means the command runs with session-level tool permissions, which may be broader than needed. Fence the tool surface deliberately.
- **Broad `Bash(*)` permission.** Convenient, dangerous, and defeats the point of command-level fencing. List the subcommands the workflow needs.
- **Steps without outputs.** "Think about severity" is not a step; "propose a severity and give a one-sentence why" is. Every step should emit something the next step can read.
- **No fences.** The most common drift is a command that quietly expands scope (labels an issue, closes a duplicate). "Do not" clauses are the fence.
- **Overlapping commands.** `/triage-issue` and `/triage` cause confusion within a week. Pick one shape per workflow and point the other name at it (symlink or a stub that invokes the canonical one).
- **Forgetting to re-audit with repo changes.** The severity ladder is a dependency of this command. When the ladder changes, the command must change in the same PR, or the triage output will drift from the team's shared taxonomy.
- **Letting the command edit itself.** Sounds fun, is a nightmare. Commands are code; they change in PRs with review.
- **Storing credentials or secrets in the command body.** The body is committed. Reference env vars; never inline a token.

---

## 6. References

- Exercise brief: `lessons/mod-004-repository-level-context/exercises/exercise-04-exercise-04-design-a-slash-command.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-004-repository-level-context` in the learning repository — slash commands are introduced as the explicit-trigger layer alongside `CLAUDE.md`, skills, and hooks.
- Official Claude Code documentation: *Slash Commands* (https://code.claude.com/docs/en/slash-commands) — defines the `.claude/commands/<name>.md` layout, frontmatter fields (`description`, `argument-hint`, `allowed-tools`), and `$ARGUMENTS` substitution this solution assumes. For the `allowed-tools` subcommand matcher syntax (e.g. `Bash(gh issue view:*)` or the equivalent `Bash(gh issue view *)`), see [Configure permissions → wildcard patterns](https://code.claude.com/docs/en/permissions).
- Official Claude Code documentation: *Settings files and precedence* (https://code.claude.com/docs/en/settings) — explains project vs user scope, which this solution places deliberately at `.claude/commands/`.
- Related solution: `mod-004-repository-level-context/exercise-02-exercise-02-encode-a-repeated-correction-as-a-skill` (same repo) — the "skill vs slash command" decision frame appears there too; this exercise is the explicit-trigger counterpart.
- Related solution: `mod-004-repository-level-context/exercise-03-exercise-03-wire-a-stop-hook` (same repo) — hooks are the mechanical-gate layer; slash commands are the explicit-workflow layer. The four repository-context levers compose rather than replace each other.
- NIST AI Risk Management Framework (AI RMF 1.0), *Govern 2.1* and *Manage 1.4* — documented, repeatable AI workflows with named owners and fences; a slash command is a concrete per-repository instance of that practice: https://www.nist.gov/itl/ai-risk-management-framework

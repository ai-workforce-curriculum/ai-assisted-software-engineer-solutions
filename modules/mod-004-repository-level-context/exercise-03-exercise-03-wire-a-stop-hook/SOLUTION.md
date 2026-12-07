# Exercise 03 — Wire a Stop Hook: Reference Solution

## 1. Solution overview

The exercise asks the learner to wire a **Stop hook** — a shell command Claude Code runs when the assistant finishes a response and would otherwise return control to the user. Stop hooks are configured in `settings.json` (project or user scope) under `hooks.Stop`. They are the last defense before "I think I'm done" becomes "the user is reading my output," which makes them the right place to run **mechanical, repeatable checks you do not want to rely on the agent to remember**: typecheck, lint, formatter, "did I leave a `console.log` in," "did I leave a `TODO: finish this` in," "is the diff empty."

The learning trap is that first attempts usually do one of two things wrong:

1. **The hook does too much.** It runs the full test suite, takes 3 minutes, and the learner starts skipping or disabling it. A good Stop hook finishes in a second or two.
2. **The hook is advisory, not blocking.** It prints a warning and exits 0. Claude Code sees exit 0, declares success, and the warning scrolls past. A good Stop hook *blocks* — it exits non-zero and feeds the message back into the session so the agent fixes the problem before stopping.

A strong answer does three things:

1. Produces a working `settings.json` fragment that wires a Stop hook at the right scope with the right exit-code behavior.
2. Produces the hook script itself, small and fast, with clear success and failure paths.
3. Names what the hook must *not* do — the fence against hook creep.

---

## 2. Worked answer or implementation

### 2.1 What this hook enforces

The worked example enforces three mechanical checks at Stop time, all tied to the kinds of "I forgot" regressions the team has caught repeatedly in review:

1. **No `console.log` / `print(` / `debugger;` left in the diff.** (Debug statements accidentally committed.)
2. **No `TODO: finish this` / `FIXME: stop-token` left in the diff.** (A stop-marker convention the team uses when an agent should come back to a block — the hook guarantees it is never left behind.)
3. **Formatter is a no-op on the diff.** (`prettier --check` / `ruff format --check` returns clean.)

These are deliberately mechanical. Anything that requires judgment should not be in a Stop hook — it should be in review, or in a skill, or in a slash command the user explicitly runs.

### 2.2 The `settings.json` entry

Location: `.claude/settings.json` at the repo root. Project-scoped so every teammate gets the same gate.

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/stop-gate.sh",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

The `matcher` is empty — this hook should fire on every Stop event. The command path is relative to the repo root (the agent's working directory). The 30-second timeout is generous; the real target is "finishes in under 2s on an average diff."

### 2.3 The `stop-gate.sh` script

Location: `.claude/hooks/stop-gate.sh`. Mark executable: `chmod +x .claude/hooks/stop-gate.sh`.

```bash
#!/usr/bin/env bash
# Stop-gate: runs on every Stop event. Keep it fast and mechanical.
# Exit 0 = let Claude finish. Exit 2 = feed the stderr back into the
# session so the agent can fix the problem before stopping.

set -u
set -o pipefail

# Only look at files Claude actually changed this session. We use git
# against the pre-session HEAD captured by our SessionStart hook in
# .claude/session.sha. If that file is missing, fall back to the diff
# against HEAD (unstaged + staged).
if [[ -f .claude/session.sha ]]; then
  BASE="$(cat .claude/session.sha)"
  CHANGED=$(git diff --name-only --diff-filter=ACMR "$BASE" -- \
    ':(exclude).claude/**' ':(exclude)**/*.md' 2>/dev/null)
else
  CHANGED=$(git diff --name-only --diff-filter=ACMR -- \
    ':(exclude).claude/**' ':(exclude)**/*.md' 2>/dev/null)
fi

# No changes = nothing to gate.
if [[ -z "$CHANGED" ]]; then
  exit 0
fi

fail() {
  # Print to stderr; exit 2 tells Claude Code to feed stderr back into
  # the session so the agent sees the message and addresses it.
  echo "stop-gate: $*" >&2
  exit 2
}

# 1) Debug statements.
if echo "$CHANGED" | xargs -r grep -nE \
     'console\.log\(|^\s*print\(|debugger;' 2>/dev/null; then
  fail "Debug statement detected in diff. Remove console.log / print( / debugger; before stopping."
fi

# 2) Stop-token leftovers.
if echo "$CHANGED" | xargs -r grep -nE \
     'TODO: finish this|FIXME: stop-token' 2>/dev/null; then
  fail "Stop-token detected in diff. Finish the block or convert it to a real TODO with an issue link before stopping."
fi

# 3) Formatter is a no-op on the changed files.
JS_TS=$(echo "$CHANGED" | grep -E '\.(js|jsx|ts|tsx)$' || true)
PY=$(echo    "$CHANGED" | grep -E '\.py$' || true)

if [[ -n "$JS_TS" ]]; then
  if ! echo "$JS_TS" | xargs -r pnpm exec prettier --check >/dev/null 2>&1; then
    fail "prettier --check failed on the changed JS/TS files. Run \`pnpm exec prettier --write <files>\` and re-verify."
  fi
fi

if [[ -n "$PY" ]]; then
  if ! echo "$PY" | xargs -r uv run ruff format --check >/dev/null 2>&1; then
    fail "ruff format --check failed on the changed Python files. Run \`uv run ruff format <files>\` and re-verify."
  fi
fi

exit 0
```

Two shape choices in this script matter and are worth naming:

- **`exit 2`, not `exit 1`.** In the Claude Code hook protocol, a non-zero Stop-hook exit with code 2 feeds the hook's stderr back into the session so the agent can read and respond to the failure message. Other non-zero codes surface as an error but may not be fed back usefully. Use 2 when you want the agent to see the message. <!-- needs-research: confirm exit-code semantics against current docs. -->
- **Scope the check to the session's own diff.** A Stop hook that runs `prettier --check` on the whole repo will fail on every unrelated existing violation and train the agent to treat the hook as noise. The fence of "only the files this session changed" keeps the signal tight.

### 2.4 Decision rationale — what this hook does, and does not, enforce

Walking the checks top-to-bottom:

| Check | Why it is in a Stop hook and not somewhere else |
|---|---|
| Debug statements | Cheap to scan, zero judgment, a recurrent lived mistake. The agent tends to leave these in when debugging; a hook catches them deterministically. |
| Stop-token leftovers | Encodes the team's convention that `TODO: finish this` is a never-leave-in marker. A lint rule could catch it too, but Stop time is a better moment — the agent can act immediately in-session. |
| Formatter-is-a-no-op | The most asymmetric win: zero-judgment, under a second on a small diff, and a real source of review churn when skipped. |

And, equally important, what this hook deliberately does **not** do:

- **Does not run the test suite.** Tests belong on a PR check or on the agent's own pre-report step, not on every Stop. If the agent stops ten times in a session, the test suite does not run ten times.
- **Does not run the typechecker.** Tempting but slow. If typecheck matters here, make it a slash command (`/typecheck`) the user or agent can call deliberately, or scope it to only changed files with a fast watchmode.
- **Does not do "quality" or "readability" checks.** Judgment-heavy checks produce false positives; the agent re-does work; the hook erodes trust. Keep judgment out of hooks.
- **Does not block on warnings.** A hook that fires often but is "mostly fine" gets disabled. If it fires, it should mean "you cannot stop yet."

### 2.5 Scope and lifecycle

- **Project-scoped `.claude/settings.json`** — committed to the repo, applies to the whole team, reviewed in PRs.
- **Script path committed too** (`.claude/hooks/stop-gate.sh`). The hook and the settings travel together; either both land or neither.
- **Audit cadence.** Review hook content quarterly. The signs it needs a trim: the team starts disabling it, the agent hits it on 90%+ of stops (the gate has drifted into noise), or a check is also now caught by a linter in CI (the hook has become redundant).

### 2.6 How the hook composes with other context

A Stop hook is one of the four repository-level context levers (CLAUDE.md, skills, hooks, slash commands). The right mental model for choosing between them:

- `CLAUDE.md`: context the agent reads *before* taking any action.
- Skill: context the agent loads *while* executing a specific class of task.
- Slash command: an *authored* workflow the user or agent runs explicitly.
- Hook: a *mechanical* gate the harness enforces around tool events.

The migration-checklist skill from Exercise 02 and the stop-gate hook here are complementary: the skill guides the author; the hook verifies a narrow mechanical slice of the result. Neither replaces the other.

---

## 3. Validation steps

A reviewer should walk these in order:

1. **File exists and is wired.** `.claude/settings.json` exists, has `hooks.Stop` populated, and the command path points to an executable file.
2. **Script is executable.** `test -x .claude/hooks/stop-gate.sh`. A common error is forgetting `chmod +x` — the hook will appear to silently pass.
3. **Script is fast.** Time it on a 20-file diff. If it takes more than ~3 seconds, trim.
4. **Script is blocking, not advisory.** Inject a deliberate failure (add a `console.log` to a file in the diff, trigger a Stop). The session should surface the failure message and the agent should correct it before stopping. If the stop just succeeds anyway, the hook is not wired right — check exit codes.
5. **Script is scoped.** Make an unrelated formatting violation outside the session's diff — the hook should not care.
6. **Script does not run tests, typechecker, or heavy tooling.** If it does, it will be disabled within a week.
7. **Composability sanity check.** Run a full session that touches a skill (e.g. the migration skill). Verify the Stop hook still runs after, that it does not conflict, and that its failure messages are distinguishable from the skill's.
8. **Dry-run in a scratch worktree.** Before committing, run the hook in a disposable worktree so you do not block your own stops while iterating.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. 10/14 passes; no single dimension may score 0.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Hook is wired in `settings.json`** | Not configured. | Wired but at the wrong scope (user vs project). | Project-scoped `.claude/settings.json`, `Stop` entry present, command path valid. |
| 2 | **Script is executable and committed** | Missing or not executable. | One of the two. | Committed, executable, in-tree alongside settings. |
| 3 | **Blocks, not advises** | Exits 0 on failure. | Non-zero but not fed back. | Exit 2 with a readable stderr message so the agent can act on it. |
| 4 | **Scoped to this session's diff** | Runs against the whole repo. | Runs against staged changes only. | Runs against the files changed since session start, excluding generated/doc paths. |
| 5 | **Fast (< ~2–3 s on average diff)** | > 10 s. | 3–10 s. | < 2 s. |
| 6 | **Checks are mechanical, not judgmental** | Includes "quality" checks. | One borderline check. | All checks are zero-judgment, binary pass/fail. |
| 7 | **Explicit "does not" scope** | Not stated. | Mentioned in prose but not enforced. | Rationale enumerates what the hook is *not* for (tests, typecheck, style judgment). |

Immediate fail conditions:

- Hook exits 0 on a real failure (advisory mode).
- Hook runs the full test suite or typechecker.
- Hook is committed but its command path points to a file that does not exist.
- Hook includes any rule that requires human judgment to verify.

---

## 5. Common mistakes

- **Advisory mode by accident.** `echo "warning"` with a default exit 0 looks like it works but does nothing. If the hook does not block, the agent will not fix the problem.
- **Overscoped checks.** "Run the whole test suite on every Stop" sounds thorough; in practice it fires on Stops where no tests could have changed, burns a minute each time, and gets disabled. Scope the check to what could actually be broken by this session.
- **Overbroad globs.** `grep -nE 'print('` over the entire repo flags every legitimate `print_summary(` ever written. Scope to the changed files, and anchor patterns tightly.
- **Running against the whole working tree.** A diff-aware hook catches real regressions; a tree-wide hook catches pre-existing noise and loses trust.
- **Not using exit code 2.** Other non-zero codes may surface as errors but will not feed the message back into the session, so the agent keeps the broken behavior silently. Use exit 2 for Stop-hook blocks you want the agent to react to. <!-- needs-research: confirm exit-code semantics against current docs. -->
- **Hook that depends on environment the session may not have.** If the hook assumes `pnpm` is on `PATH` but a container-based agent has only `npm`, the hook will fail-closed on legitimate stops. Prefer tools already required by the project; name the fallback.
- **Hook that calls `claude` or spawns another agent.** This is a recipe for recursion and runaway cost. Hooks should be local shell commands only.
- **Hook that writes to the repo without logging it.** If the hook formats files or edits code on the side, the agent's next turn sees unexplained changes. Prefer "block and ask the agent to fix" over "silently fix."
- **Hooks not reviewed in PRs.** `.claude/settings.json` and hook scripts are code; they deserve the same review as any other code. Teams that merge hook changes with no review end up with hooks nobody understands and nobody can safely remove.
- **Never auditing hooks.** Hooks rot. Add a quarterly review: for each check, is it still catching real regressions? If not, trim it.
- **Mixing stop gates with completion signaling.** A Stop hook is not the place to decide whether the task is "really" done — that is the agent's and the reviewer's job. The hook is just a fence against a narrow class of mechanical regressions.

---

## 6. References

- Exercise brief: `lessons/mod-004-repository-level-context/exercises/exercise-03-exercise-03-wire-a-stop-hook.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Module overview: `mod-004-repository-level-context` in the learning repository — hooks are introduced as the mechanical gate layer alongside `CLAUDE.md`, skills, and slash commands.
- Official Claude Code documentation: *Hooks* (https://docs.claude.com/en/docs/claude-code/hooks) — defines the `settings.json` schema, hook events (including `Stop`), the `matcher`/`command`/`timeout` fields, and the exit-code semantics this solution assumes. <!-- needs-research: confirm exact URL slug if docs reorganize. -->
- Official Claude Code documentation: *Settings* (https://docs.claude.com/en/docs/claude-code/settings) — explains project vs user `settings.json` scope and merging. <!-- needs-research: confirm exact URL slug if docs reorganize. -->
- Previous solution in the sequence: `mod-004-repository-level-context/exercise-02-exercise-02-encode-a-repeated-correction-as-a-skill` (same repo) — a skill guides authoring; this hook verifies a narrow mechanical slice of the result. The pair is the intended composition.
- NIST AI Risk Management Framework (AI RMF 1.0), *Manage 2.2* and *Measure 2.7* — mechanical pre-release checks on AI system outputs; a Stop hook is a concrete per-session instance: https://www.nist.gov/itl/ai-risk-management-framework

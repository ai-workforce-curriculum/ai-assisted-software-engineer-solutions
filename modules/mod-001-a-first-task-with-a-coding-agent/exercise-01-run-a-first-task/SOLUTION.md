# Exercise 01 — Run a First Task: Reference Solution

## 1. Solution overview

The exercise asks the learner to pick a small, low-risk change, write it up as a brief for a coding agent, run the agent, and review what came back. The goal is not clever automation; it is to build the muscle of **framing work for an agent, observing what it does, and judging the output** before anything lands in the main branch.

A good first-task answer therefore produces four artifacts:

1. A short brief the learner handed to the agent.
2. A transcript (or summary) of the agent run — prompt, tool calls or key actions, and the final change.
3. A review of the output: diff read in full, tests executed, behavior checked.
4. A short retrospective: what the agent got right, what it got wrong, what to change in the next brief.

This solution models all four for a representative first task: **add a `--version` flag to a small Python CLI and print the package version.** It is deliberately boring. First tasks should be.

---

## 2. Worked answer or implementation

### 2.1 Pick the task

Criteria used to choose:

- Single file or close to it.
- A reversible, local change — no deploys, no shared infra, no migrations.
- A real but trivial gap in an existing project (here: a CLI that has no `--version` flag).
- Behavior you can confirm in one command.

Picked task: *"Add a `--version` flag to the `mypkg` CLI that prints the installed package version and exits zero."*

### 2.2 Write the brief (what the learner hands the agent)

> **Task.** Add a `--version` flag to the `mypkg` CLI defined in `src/mypkg/cli.py`.
>
> **Behavior.** `mypkg --version` prints a single line of the form `mypkg <version>` to stdout and exits with code 0. No other output. The version string must come from `importlib.metadata.version("mypkg")`, not a hardcoded constant.
>
> **Constraints.**
> - Use `argparse`, which the CLI already uses. Do not pull in Click, Typer, or any new dependency.
> - Do not reorder existing subcommands.
> - Do not change behavior when `--version` is not passed.
>
> **Tests.** Add a test in `tests/test_cli.py` that invokes the CLI with `--version` via `subprocess.run` and asserts the stdout matches `mypkg <version>\n` and the exit code is 0.
>
> **Acceptance.** `pytest -q` is green. `mypkg --version` from a fresh editable install prints the expected line. `git diff --stat` shows changes only to `src/mypkg/cli.py` and `tests/test_cli.py`.

This brief follows the pattern the module teaches: a single sentence of **task**, explicit **behavior** including inputs and outputs, enumerated **constraints**, and **acceptance checks the human can run**. It is intentionally narrow — the next module covers how to extend briefs with context packages.

### 2.3 Run the agent

The learner runs their coding agent of choice. The exact tool is not important for this exercise; a reasonable transcript looks like:

```
> You: <paste brief>
> Agent: Reads src/mypkg/cli.py, tests/test_cli.py, pyproject.toml.
> Agent: Edits cli.py to add parser.add_argument("--version", action="version", version=f"mypkg {importlib.metadata.version('mypkg')}").
> Agent: Adds test_cli_version in tests/test_cli.py using subprocess.run.
> Agent: Runs `pytest -q`. Reports: 14 passed in 0.42s.
> Agent: Reports completion with a summary of the diff.
```

### 2.4 Review the output (the part most learners skip)

Before accepting the change, the learner performs each of these steps and records the result:

| Check | Command | Expected | Actual |
|---|---|---|---|
| Read the full diff. | `git diff` | Changes only in `cli.py` + `test_cli.py`. | Matches. |
| Fresh install. | `pip install -e .` | Succeeds. | Succeeds. |
| Smoke the feature. | `mypkg --version` | `mypkg <semver>\n`, exit 0. | Matches. |
| Smoke the negative. | `mypkg <existing subcommand>` | Prior behavior unchanged. | Matches. |
| Run tests. | `pytest -q` | All green. | 14 passed. |
| Check the "no new deps" constraint. | `git diff pyproject.toml poetry.lock requirements*.txt` | Empty. | Empty. |

Only if every row matches does the learner merge.

### 2.5 Retrospective (one paragraph)

> The agent picked the right argparse idiom (`action="version"`) and sourced the string from `importlib.metadata`, which means the flag will not drift if the package version bumps. It did miss one thing: it did not update the module docstring at the top of `cli.py` that lists supported flags. That is a documentation gap, not a correctness bug. **Lesson for the next brief:** add an explicit line like *"update any inline docs that enumerate flags"* when touching CLI surface, since the agent will not infer that from a behavior-only spec.

---

## 3. Validation steps

A reviewer grading a submission should be able to confirm all of the following in under five minutes:

1. **Scope.** The learner picked a task that is (a) small, (b) reversible, and (c) runnable locally. Reject anything involving production deploys, credentials, destructive data operations, or cross-team changes.
2. **Brief quality.** The brief names an input, an output, at least one constraint, and at least one acceptance check the reviewer could run themselves without reading the agent's reply.
3. **Transcript or summary.** Some evidence the agent actually ran — prompt, key actions, final diff. A pasted final file alone is not enough; the exercise is about observing the loop, not just the artifact.
4. **Review evidence.** The learner ran the acceptance checks and reports concrete results (commands + outputs, or a table like §2.4). "Looks good to me" is not evidence.
5. **Retrospective.** At least one specific thing the agent did well and one specific thing it missed or did poorly, stated in a way that could change the next brief.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. A passing submission scores ≥ 8/10 with no zeros.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Task selection** | Too big, not reversible, or ambiguous. | Small but vaguely scoped. | Small, reversible, has a clear "done" state. |
| 2 | **Brief shape** | Prose only, no explicit acceptance. | Mentions behavior but misses constraints or acceptance. | Task + behavior + constraints + acceptance checks. |
| 3 | **Agent run evidence** | Only a final diff. | Partial transcript or summary. | Prompt, key actions, and final change all visible. |
| 4 | **Independent review** | No review performed; trusted the agent. | Ran tests only. | Read the diff, ran the feature, ran tests, checked constraints. |
| 5 | **Retrospective** | None. | Generic ("went well"). | Specific gap or win, usable as feedback for the next brief. |

Immediate fail conditions:
- Merged without reading the diff.
- Accepted a change that violated a stated constraint (e.g., added a new dependency when the brief forbade it).
- Brief has no acceptance checks at all.

---

## 5. Common mistakes

- **Choosing a task that is too large.** A first task is not the place to "refactor the auth module." If the change touches three files or needs context the agent must hunt for, pick something smaller.
- **Treating the brief as a wish.** "Add a version flag" with no shape — no constraints, no acceptance — produces plausible-looking code that may add a dependency, hardcode a value, or reorganize the file. The brief is the contract.
- **Reading the agent's summary instead of the diff.** The summary is what the agent *thinks* it did. The diff is what it actually did. Always read the diff.
- **Skipping the negative check.** The learner runs the new feature and sees it works, but never confirms that unrelated behavior is untouched. This is where silent regressions enter.
- **No retrospective.** Without an explicit "what to change in the next brief," the learner repeats the same gaps on every future task. The point of a first task is to start a feedback loop, not to ship a flag.
- **Over-trusting a green test suite.** Passing tests mean the tests passed, not that the change is correct. The learner must still run the feature by hand and read the diff.

---

## 6. References

- Exercise brief: `lessons/mod-001-a-first-task-with-a-coding-agent/exercises/exercise-01-run-a-first-task.md` in the paired learning repository.
- Module overview: `mod-001-a-first-task-with-a-coding-agent` in the learning repository — defines "brief / run / review" as the core loop this exercise practices.
- NIST AI Risk Management Framework (AI RMF 1.0), *Govern* and *Measure* functions, which frame the practice of documenting and reviewing AI-produced work before acceptance: https://www.nist.gov/itl/ai-risk-management-framework

<!-- needs-research: confirm whether the learning file specifies a particular example task (e.g. "add a CLI flag") versus leaving task choice open to the learner; the solution above assumes task choice is open. -->

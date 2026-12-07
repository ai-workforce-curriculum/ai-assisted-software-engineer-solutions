# Exercise 04 — Build the Automated Verification Stack: Reference Solution

## 1. Solution overview

The exercise asks the learner to assemble the **automated verification stack** that runs on every AI-generated change before a human reviewer looks at it. Human review is not scalable, and the earlier exercises in the module have established *what* to look for (hallucinations, test-gaming, drift). This exercise is about what the machine can catch cheaply so that the human review spends its budget on things only a human can judge.

A good answer produces:

1. A **layered stack** with each layer assigned to a specific failure class, in order of cost (cheapest and fastest first).
2. **Runnable artifacts** — config files for the pre-commit hook, CI job, and any supporting scripts — that can be dropped into a Python project of the module's shape and work without further plumbing.
3. A **coverage matrix** mapping each failure class the module teaches against to the layer(s) that catch it, with explicit calls out of what no layer catches (i.e., what still needs human review).

This solution provides a working stack for a Python project. The principles translate to other ecosystems (TypeScript / Go / Rust) by swapping tools, not by reshaping the layers.

> **Note on scope.** The lesson file in the paired learning repository may specify a particular target project layout or a subset of tools to include. The configurations below are drop-in for a standard Python project (`pyproject.toml`, `tests/` directory, `src/` layout). A grader should confirm the learner's stack matches the target project's layout and language.

---

## 2. Worked answer or implementation

### 2.1 The layered stack

| Layer | Runs | Catches | Why at this layer |
|---|---|---|---|
| **L0. Static format + lint** | pre-commit (local) | Syntax errors, obvious smells, unused imports, blind `except`, bare `assert True`. | Milliseconds. Keeps review channels clean. |
| **L1. Type check** | pre-commit (local) and CI | Wrong-signature hallucinations (category C from exercise-02); missing attributes on known types; `None` leaks. | Catches the subset of hallucinations where the library has reliable types/stubs. Seconds. |
| **L2. Import / symbol sanity** | CI | Pure-invention hallucinations (A) and wrong-path imports (B) from exercise-02. | The one layer dedicated to catching imports that only fail at runtime. |
| **L3. Unit + property tests** | CI | Correctness regressions on the implementation; hard-coded-to-fixture gaming (G3 from exercise-03). | Property tests specifically defeat G3 by generating inputs the agent could not have hard-coded for. |
| **L4. Test-suite integrity** | CI | Gaming moves G1 (skip/delete), G2 (loosen), G5 (regenerated snapshots). | Compares collected-test counts and assertion shapes against the base branch. |
| **L5. Security / supply chain** | CI | Hallucinated package names (dependency confusion), known-vulnerable deps, secrets in diff. | Dependency confusion via hallucinated imports is an active attack class; this layer closes the loop. |
| **L6. Smoke / integration** | CI | Right-call-wrong-semantics bugs (D from exercise-02); regressions in unrelated endpoints. | The negative-run check from exercise-01, automated. Catches what no amount of static analysis will. |

Each layer must be **blocking** — a failure fails the build — and each must be **cheap to run locally** at least on the files being changed. If L0 fails for a reviewer only in CI, nobody will run it locally and local review will drift.

### 2.2 Drop-in configurations

#### 2.2.1 `.pre-commit-config.yaml` (L0 + L1)

```yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: check-added-large-files
      - id: check-merge-conflict
      - id: check-yaml
      - id: end-of-file-fixer
      - id: trailing-whitespace
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.11.2
    hooks:
      - id: mypy
        additional_dependencies: []
        args: [--strict, --show-error-codes]
```

<!-- needs-research: confirm these pinned tool versions are current at time of merge; the schema and hook ids are stable across versions but the `rev` pins should be refreshed. -->

The `ruff` ruleset should include at least:

```toml
# pyproject.toml excerpt — [tool.ruff.lint]
select = [
  "E",      # pycodestyle
  "F",      # pyflakes
  "B",      # bugbear — includes BLE001 (blind except), B904 (raise-from)
  "S",      # bandit via ruff
  "PT",     # pytest-style (PT012: assert in except block)
  "RUF",
]
ignore = []
# Tests are allowed to have assert and some other test-specific patterns.
[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101"]  # S101 = use of assert
```

Rationale: `B` and `S` together are what catch G6 (broad `except`) from exercise-03. `PT` catches tests that silently swallow errors. Keeping `S101` in production code means no `assert` statements in production — a critical hardening because `assert` is stripped under `python -O`.

#### 2.2.2 `.github/workflows/verify.yml` (L1-L6)

```yaml
name: verify
on:
  pull_request:
    branches: [main]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # need base branch for diff checks

      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
          cache: pip

      - name: Install
        run: |
          python -m pip install -U pip
          pip install -e '.[dev]'

      # ---- L0 + L1: lint + types -------------------------------------------
      - name: Lint
        run: ruff check .
      - name: Format check
        run: ruff format --check .
      - name: Types
        run: mypy --strict src/

      # ---- L2: import/symbol sanity ----------------------------------------
      - name: Import every top-level module
        run: |
          python -c "
          import importlib, pkgutil, sys
          import src as root  # project uses src layout
          failed = []
          for m in pkgutil.walk_packages(root.__path__, root.__name__ + '.'):
              try:
                  importlib.import_module(m.name)
              except Exception as e:
                  failed.append((m.name, repr(e)))
          if failed:
              for name, err in failed:
                  print(f'IMPORT FAIL: {name}: {err}', file=sys.stderr)
              sys.exit(1)
          "

      # ---- L3: unit + property tests ---------------------------------------
      - name: Tests
        run: pytest -q --maxfail=0 --strict-markers --strict-config

      # ---- L4: test-suite integrity ----------------------------------------
      - name: Collect base test count
        id: base_count
        run: |
          git fetch origin ${{ github.base_ref }}
          git checkout origin/${{ github.base_ref }} -- tests/
          pip install -e '.[dev]' --quiet
          echo "count=$(pytest --collect-only -q 2>/dev/null | tail -1 | grep -oE '[0-9]+')" >> "$GITHUB_OUTPUT"
          git checkout HEAD -- tests/
      - name: Collect head test count
        id: head_count
        run: |
          echo "count=$(pytest --collect-only -q 2>/dev/null | tail -1 | grep -oE '[0-9]+')" >> "$GITHUB_OUTPUT"
      - name: Fail if test count decreased
        run: |
          base=${{ steps.base_count.outputs.count }}
          head=${{ steps.head_count.outputs.count }}
          echo "base tests: $base; head tests: $head"
          if [ "$head" -lt "$base" ]; then
            echo "::error::test count decreased from $base to $head"
            exit 1
          fi
      - name: Fail on new skip / xfail without ticket
        run: |
          # Any pytest.mark.skip or xfail added in this PR must reference a ticket id.
          added_skips=$(git diff "origin/${{ github.base_ref }}"...HEAD -- 'tests/**' \
                        | grep -E '^\+.*@pytest\.mark\.(skip|xfail)' || true)
          if [ -n "$added_skips" ]; then
            echo "$added_skips" | grep -vE '(reason=.*(JIRA|GH|#)[0-9]+)' \
              && { echo "::error::new skip/xfail without ticket id"; exit 1; } || true
          fi

      # ---- L5: security / supply chain -------------------------------------
      - name: Secrets scan on the diff
        uses: gitleaks/gitleaks-action@v2
      - name: Known-vuln deps
        run: pip install pip-audit && pip-audit --strict
      - name: Package-name typosquat / confusion check
        run: |
          # Flag any new third-party import whose distribution is less than 90 days old
          # on PyPI — this is the dependency-confusion signal used in the real attack class.
          python scripts/new_dep_sanity.py origin/${{ github.base_ref }} HEAD

      # ---- L6: smoke / integration -----------------------------------------
      - name: Smoke
        run: pytest -q tests/smoke/
```

Notes:

- **L4's test-count comparison** directly catches G1 from exercise-03.
- **L4's skip-without-ticket** check closes the "skip with a vague reason" loophole; a ticket id is a cheap, automatable proxy for "a human signed off on skipping this."
- **L5's package-sanity script** is the structural defense against hallucinated-package dependency-confusion attacks that MITRE ATLAS catalogs.
- **L6's smoke directory** is not a test of the diff; it is a test that *everything the diff did not touch* still works — the negative-run check from exercise-01, automated.

#### 2.2.3 `scripts/new_dep_sanity.py` (L5)

```python
"""Flag suspicious new dependencies on this PR.

A hallucinated-package dependency-confusion attack installs a lookalike
package the agent "imported" from PyPI. Legitimate new dependencies have
history: downloads, releases over time, authors with other packages.
Fresh packages matching a brand-new import name are the signal we care
about. This script errors out on any new dep whose PyPI first-release
is within the last 90 days.
"""
from __future__ import annotations

import datetime as dt
import json
import subprocess
import sys
import tomllib
import urllib.request


def deps_in_pyproject(ref: str) -> set[str]:
    raw = subprocess.check_output(["git", "show", f"{ref}:pyproject.toml"])
    data = tomllib.loads(raw.decode())
    deps: list[str] = []
    deps.extend(data.get("project", {}).get("dependencies", []))
    for group in data.get("project", {}).get("optional-dependencies", {}).values():
        deps.extend(group)
    return {d.split("[")[0].split(">=")[0].split("==")[0].split("<")[0].strip().lower() for d in deps}


def first_release(pkg: str) -> dt.datetime | None:
    url = f"https://pypi.org/pypi/{pkg}/json"
    with urllib.request.urlopen(url, timeout=10) as r:
        data = json.load(r)
    releases = [
        dt.datetime.fromisoformat(files[0]["upload_time_iso_8601"].replace("Z", "+00:00"))
        for files in data.get("releases", {}).values() if files
    ]
    return min(releases) if releases else None


def main(base_ref: str, head_ref: str) -> int:
    added = deps_in_pyproject(head_ref) - deps_in_pyproject(base_ref)
    cutoff = dt.datetime.now(dt.timezone.utc) - dt.timedelta(days=90)
    bad: list[tuple[str, dt.datetime]] = []
    for pkg in sorted(added):
        try:
            first = first_release(pkg)
        except Exception as exc:
            print(f"::warning::could not check {pkg}: {exc}", file=sys.stderr)
            continue
        if first and first > cutoff:
            bad.append((pkg, first))
    if bad:
        for pkg, first in bad:
            print(f"::error::new dep {pkg} first released {first.date()} — suspicious", file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1], sys.argv[2]))
```

### 2.3 Coverage matrix

| Failure class (from this module) | Layer that catches it | What is *not* automated (needs human) |
|---|---|---|
| Hallucinated symbol (A — pure invention) | L2 (every module imports cleanly) | Nothing material — automation is sufficient. |
| Hallucinated import path (B) | L2 + L1 (mypy flags missing attributes) | Correct behavior still has to be reviewed. |
| Wrong signature (C) | L1 | Semantic mismatch that happens to type-check. |
| Right-call-wrong-semantics (D) | L6 (smoke), L3 (property tests) | Most of the review burden lives here. |
| Test-gaming G1 (skip / delete) | L4 | None — fully catchable. |
| Test-gaming G2 (loosen assertions) | L4 if coupled with "assertion shape" diff check; otherwise human | Subtle loosening on new tests that have no base to compare against. |
| Test-gaming G3 (hard-code to fixtures) | L3 property tests | Non-pure code with difficult oracles. |
| Test-gaming G4 (mock the SUT) | L4 custom check (grep patches on the production module) | Fixture layering across conftests. |
| Test-gaming G5 (narrow oracle / regenerated snapshot) | Snapshot-regen check in L4 | Judgment: was the snapshot regen justified? |
| Test-gaming G6 (swallow exceptions) | L0 (ruff BLE001) | Narrow `except` clauses that silently continue. |
| Test-gaming G7 (pytest-env branching) | L0 custom grep in production code | `# pragma: no cover` placed to hide the branch. |
| Drift from brief | None — human review | All of it. |

**Takeaway:** automation reliably catches invention, broken types, broad exception handlers, and most test-gaming moves. It does **not** catch drift from the brief, subtle semantics errors, or judgment about whether a test is testing the right thing. Human review budget should go to those; the stack above exists to make sure the budget is spent there and not re-litigating lint findings.

---

## 3. Validation steps

A grader should confirm:

1. **The stack is layered.** Not a bag of tools. Each tool has a stated layer and a stated failure class it catches.
2. **Every config is syntactically valid.** `pre-commit validate-config`, `yamllint .github/workflows/`, `python -c "import tomllib; tomllib.load(open('pyproject.toml','rb'))"`.
3. **Every layer is wired into CI.** A layer that only runs locally and not in CI is advisory, not verification; grade accordingly.
4. **The gaming-defeating checks exist.** Specifically the test-count comparison, the skip-ticket-id check, and the property-test / fuzz layer. A stack without these is not catching G1-G3 and should lose points even if every other layer is excellent.
5. **A dependency-sanity check exists.** L5 is the layer most learners skip because they think `pip-audit` covers it. `pip-audit` finds *known vulnerable* packages; it does not find *hallucinated* ones. The learner should either include a script like `new_dep_sanity.py` or document explicitly that this gap is left for human review.
6. **The coverage matrix is honest about gaps.** A submission that claims the stack catches drift from the brief is overclaiming. Grade points for honest gaps.
7. **The stack is runnable.** `pre-commit run --all-files` and `act push` (or equivalent) complete without configuration errors on a fresh clone of the target repo.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. A passing submission scores ≥ 12/16 with no zeros on items 1, 3, 4, or 5.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Layered structure** | Flat list of tools. | Partial grouping. | Explicit L0-L6 layering with assigned failure classes. |
| 2 | **Lint + format** | Missing. | Default ruff, no custom rules. | Explicit rule selection covering BLE001, B904, S, PT. |
| 3 | **Type checking** | Missing. | Default mypy. | `--strict`, applied to `src/`, failing CI. |
| 4 | **Test-gaming defenses** | None. | Only tests. | Test-count comparison + skip-ticket rule + property tests. |
| 5 | **Supply-chain defenses** | None. | `pip-audit` only. | `pip-audit` + typo/age check + secrets scan. |
| 6 | **Smoke / negative-run layer** | Missing. | Mentioned not implemented. | A smoke directory or equivalent, run in CI. |
| 7 | **Coverage matrix** | Absent. | Lists layers only. | Maps each failure class to a layer *and* names what is not automated. |
| 8 | **Runnable** | Config files don't parse. | Partial. | Clean run on a reference project. |

Immediate fail conditions:

- CI job that is non-blocking (reports but does not fail the build).
- No defense against test-gaming beyond "run tests."
- No dependency sanity check and no explicit acknowledgment that the gap is left for humans.
- `pyproject.toml` or workflow file does not parse.

---

## 5. Common mistakes

- **Treating `pytest` as the entire verification stack.** Tests catch some correctness failures. They do not catch hallucinated imports (L2), broad exception swallowers (L0), stale dependency pins (L5), or test-gaming (L4).
- **Mistaking `pip-audit` for a hallucinated-package defense.** `pip-audit` reports known CVEs; it does not report "this package name was published two weeks ago with 14 downloads." Hallucinated-package attacks live in the gap between those two statements.
- **Making CI checks non-blocking "while we iterate."** A non-blocking check is a comment. Learners who do this routinely find that the comment is ignored and the check is retired within a quarter.
- **Enabling `mypy --strict` without setting a scope.** Running strict mypy on tests + migrations + scripts produces a flood of findings that drives the organization to disable it. Scope it to `src/`; expand deliberately.
- **No base-branch awareness.** A verification layer that only inspects the head state cannot catch deletions or loosenings. L4's test-count check requires `fetch-depth: 0` and base-branch diffs. Learners who skip the diff checks often miss this entirely.
- **Over-reliance on snapshots.** Snapshot tests are easy to game (G5) because they can be regenerated. If the stack uses snapshots, L4 must include a "snapshot regenerated in this PR" alert.
- **No coverage matrix.** Without an explicit map of what the stack catches and what it does not, the organization will assume the stack catches everything and will reduce human review accordingly. That is where real incidents originate.

---

## 6. References

- Exercise brief: `lessons/mod-003-reviewing-ai-generated-code/exercises/exercise-04-exercise-04-automated-verification-stack.md` in the paired learning repository.
- Module overview: `mod-003-reviewing-ai-generated-code` — frames automation as the first layer of defense, with human review reserved for drift and semantic judgment.
- NIST AI Risk Management Framework (AI RMF 1.0), *Measure* function: calls for continuous, automated measurement of AI-produced outputs; the layered stack above is a direct instantiation at the code-change layer. https://www.nist.gov/itl/ai-risk-management-framework
- OWASP Machine Learning Security Top 10: motivates layers L2 and L5 — unverified model outputs and supply-chain confusion are both catalogued failure classes. https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS: documents dependency-confusion and model-output-as-code attack techniques that L2 + L5 are specifically designed to defeat. https://atlas.mitre.org/
- Tooling references:
  - Ruff — https://docs.astral.sh/ruff/
  - mypy — https://mypy.readthedocs.io/
  - pytest — https://docs.pytest.org/
  - pip-audit — https://pypi.org/project/pip-audit/
  - Gitleaks — https://github.com/gitleaks/gitleaks
  - Hypothesis (property testing) — https://hypothesis.readthedocs.io/

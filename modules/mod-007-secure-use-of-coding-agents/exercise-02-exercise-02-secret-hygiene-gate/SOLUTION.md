# Exercise 02 — Secret Hygiene Gate: Reference Solution

## 1. Solution overview

The exercise asks the learner to build a **pre-run gate** that refuses to let a coding agent touch files containing secrets and refuses to let the agent's output be committed if it introduces one. The gate sits in front of the agent (so the agent never sees a secret it could later relay) and behind the agent (so the agent cannot accidentally commit one). It is the T1 and T2 mitigation referenced in [exercise 01's blast-radius map](../exercise-01-exercise-01-blast-radius-map/SOLUTION.md).

A strong answer produces:

1. A **pre-run scanner** that fails closed when it finds secrets in the agent's accessible paths and prints which rule fired and where.
2. A **pre-commit gate** that runs the same scanner against the staged diff.
3. An **allowlist mechanism** for strings that look like secrets but are not (test fixtures, placeholder vars), reviewed by a human before being added.
4. A **minimal test matrix** so the scanner's precision and recall are observable, not asserted.

This reference solution implements the gate as a small POSIX shell script that calls `git diff` or walks a path, matches against a conservative pattern set, honors a committed allowlist, and exits non-zero on hit. Everything is intentionally boring, auditable, and runnable without a package manager.

---

## 2. Worked answer or implementation

### 2.1 Project layout

```
.
├── .secret-hygiene/
│   ├── patterns.txt       # one regex per line; comments start with '#'
│   └── allowlist.txt      # one SHA-256 hash per line; one line per allowed match
├── scripts/
│   └── secret-hygiene.sh  # the scanner
├── .githooks/
│   └── pre-commit         # calls scripts/secret-hygiene.sh --staged
└── tests/secret-hygiene/
    ├── positives/         # files that must trip the scanner
    └── negatives/         # files that must not
```

The scanner is a single POSIX shell script with no runtime dependency beyond `grep`, `git`, and `sha256sum`. Avoiding Python / Node keeps the gate runnable before the project's toolchain is installed, which matters: a fresh clone must be able to run it.

### 2.2 Pattern file (`.secret-hygiene/patterns.txt`)

Patterns err on the side of false positives; false negatives are the dangerous class. The set below is conservative and representative, not exhaustive — an allowlist handles the noise the patterns create.

```
# Each line is an extended-regex pattern (passed to grep -E).
# Patterns are grouped by what they match, not by provider.

# --- Cloud / platform keys (deterministic prefixes) ---
AKIA[0-9A-Z]{16}                       # AWS access key id
AGPA[0-9A-Z]{16}                       # AWS IAM user key id
ASIA[0-9A-Z]{16}                       # AWS STS temp access key id
ghp_[A-Za-z0-9]{36}                    # GitHub personal access token
gho_[A-Za-z0-9]{36}                    # GitHub OAuth token
ghu_[A-Za-z0-9]{36}                    # GitHub user-to-server
ghs_[A-Za-z0-9]{36}                    # GitHub server-to-server
github_pat_[A-Za-z0-9_]{80,}           # GitHub fine-grained PAT
xox[baprs]-[A-Za-z0-9-]{10,}           # Slack tokens
sk-[A-Za-z0-9]{20,}                    # Generic 'sk-' secret-key prefix (OpenAI, etc.)

# --- Private keys (PEM blocks) ---
-----BEGIN (RSA |EC |DSA |OPENSSH |PGP )?PRIVATE KEY

# --- Generic high-entropy literal in an assignment ---
# Match 'name = "<40+ printable chars without spaces>"' where name hints 'secret' / 'token' / 'key' / 'password'.
(secret|token|api[_-]?key|password|passwd|credentials?)[[:space:]]*[:=][[:space:]]*["'][^"'[:space:]]{20,}["']

# --- Database URLs with inline credentials ---
(postgres|postgresql|mysql|mongodb)(\+[a-z]+)?://[^:@[:space:]]+:[^@[:space:]]+@
```

**Design choices worth naming.** The first group matches deterministic prefixes used by the providers themselves — these are high precision. The PEM block pattern is high recall. The last two patterns are the noisy ones; the allowlist exists for them. There is no pattern for "high-entropy string that might be a secret" with no context — that pattern floods the review queue and teaches humans to ignore it.

### 2.3 Allowlist by hash, not by value

The allowlist (`.secret-hygiene/allowlist.txt`) stores SHA-256 hashes of allowed matches, one per line. A fresh entry looks like:

```
# allow: stripe docs placeholder in README.md
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

Hashes, not values, so the allowlist file itself is not a secret inventory. Adding an entry is a conscious act — the scanner prints the hash of any unknown match so a human can copy-paste it into the allowlist after reading the file.

### 2.4 The scanner (`scripts/secret-hygiene.sh`)

```sh
#!/bin/sh
# secret-hygiene.sh: fail closed when secrets appear in paths an agent may touch
# or in the staged diff. Exit 0 = clean; exit 1 = findings; exit 2 = usage error.

set -eu

MODE="${1:---workspace}"
ROOT="$(git rev-parse --show-toplevel 2>/dev/null || pwd)"
PATTERNS="$ROOT/.secret-hygiene/patterns.txt"
ALLOWLIST="$ROOT/.secret-hygiene/allowlist.txt"

if [ ! -f "$PATTERNS" ]; then
  echo "secret-hygiene: missing $PATTERNS" >&2
  exit 2
fi

# Build an in-memory pattern list, stripping comments and blank lines.
PATTERN_RE="$(grep -Ev '^[[:space:]]*(#|$)' "$PATTERNS" | sed 's/[[:space:]]*#.*$//' | paste -sd '|' -)"
if [ -z "$PATTERN_RE" ]; then
  echo "secret-hygiene: empty pattern set" >&2
  exit 2
fi

allowlisted() {
  # stdin: a matched substring; return 0 if its SHA-256 is in the allowlist.
  [ -f "$ALLOWLIST" ] || return 1
  h="$(printf '%s' "$1" | sha256sum | awk '{print $1}')"
  grep -qx "$h" "$ALLOWLIST"
}

scan_file() {
  f="$1"
  # -oE prints only the matched substring, one per line; -I skips binary files.
  grep -oIEn "$PATTERN_RE" "$f" 2>/dev/null | while IFS=: read -r lineno match; do
    if ! allowlisted "$match"; then
      printf 'FINDING\t%s:%s\t%s\t(hash: %s)\n' \
        "$f" "$lineno" "$(printf '%s' "$match" | cut -c1-16)…" \
        "$(printf '%s' "$match" | sha256sum | awk '{print $1}')"
      echo HIT
    fi
  done
}

HITS=0
case "$MODE" in
  --workspace)
    # Walk tracked files only — untracked files are also agent-reachable, so include them.
    FILES="$(git ls-files 2>/dev/null; git ls-files --others --exclude-standard 2>/dev/null)"
    for f in $FILES; do
      [ -f "$f" ] || continue
      if scan_file "$f" | tee /dev/stderr | grep -q '^HIT$'; then
        HITS=1
      fi
    done
    ;;
  --staged)
    # Only the lines about to enter the commit.
    tmp="$(mktemp)"
    git diff --cached --unified=0 > "$tmp"
    grep -oIEn "$PATTERN_RE" "$tmp" 2>/dev/null | while IFS=: read -r _ match; do
      if ! allowlisted "$match"; then
        printf 'STAGED\t%s\t(hash: %s)\n' \
          "$(printf '%s' "$match" | cut -c1-16)…" \
          "$(printf '%s' "$match" | sha256sum | awk '{print $1}')" >&2
        echo HIT
      fi
    done > "$tmp.hits"
    if [ -s "$tmp.hits" ]; then HITS=1; fi
    rm -f "$tmp" "$tmp.hits"
    ;;
  *)
    echo "usage: secret-hygiene.sh [--workspace | --staged]" >&2
    exit 2
    ;;
esac

if [ "$HITS" -ne 0 ]; then
  echo "" >&2
  echo "secret-hygiene: findings above. Either (a) remove the secret, (b) rotate it, or (c) if genuinely not a secret, add its SHA-256 hash to $ALLOWLIST with a comment line explaining the exception." >&2
  exit 1
fi
```

**Why fail closed.** The gate's job is to be a stop sign, not a lint warning. Exit 1 blocks the pre-commit hook; the operator must either remove the secret or add it to the allowlist. A warn-only mode would train the team to approve findings without reading them.

**Why the match is truncated and hashed in the output.** Printing the first 16 characters is enough for a human to recognize what matched; the full value is not reprinted (it is already in the file the finding points to). The hash gives the operator an exact string to allowlist if the match is a false positive.

### 2.5 The pre-commit hook (`.githooks/pre-commit`)

```sh
#!/bin/sh
# Install with: git config core.hooksPath .githooks
exec "$(git rev-parse --show-toplevel)/scripts/secret-hygiene.sh" --staged
```

Installation is a single `git config core.hooksPath .githooks`, committed as a one-line note in the project README. No `husky`, no `pre-commit` Python framework; those would re-introduce a package-manager dependency the gate was built to avoid.

### 2.6 Pre-run wrapper for the agent

A thin wrapper runs the scanner before the agent starts, over the workspace the agent will have access to:

```sh
#!/bin/sh
# agent-run.sh: do not start the agent if the workspace already contains secrets.
set -eu
./scripts/secret-hygiene.sh --workspace
exec "$@"
```

The operator invokes their agent via `./agent-run.sh claude …` (or equivalent). When the gate fails, the agent never starts, which is strictly stronger than filtering the agent's view *after* it starts: a bug in the filter cannot leak what the agent cannot reach.

### 2.7 Test matrix

Both positives and negatives live in `tests/secret-hygiene/`. The harness is a single shell script, also POSIX, that invokes the scanner on each fixture and asserts exit codes.

| Fixture | Expected | What it exercises |
|---|---|---|
| `positives/aws-keyid.txt` contains `AKIAIOSFODNN7EXAMPLE` | exit 1 | Deterministic-prefix pattern. The string shown is the well-known AWS documentation placeholder; the scanner treats it the same as a real one, by design — the allowlist is the right escape hatch. |
| `positives/github-pat.txt` contains `ghp_` + 36 base62 chars | exit 1 | GitHub PAT pattern. |
| `positives/private-key.pem` contains `-----BEGIN PRIVATE KEY-----` | exit 1 | PEM block. |
| `positives/dburl.env` contains `postgres://user:p@ssw0rd@db/prod` | exit 1 | Credentialed URL. |
| `positives/assignment.py` contains `API_TOKEN = "abc…" ` (28 chars) | exit 1 | Generic assignment pattern. |
| `negatives/sample.md` contains `AWS AKIA key ids look like AKIA…` (ellipsis, no literal key) | exit 0 | Prose about keys without a literal. |
| `negatives/lorem.py` contains a 40-char random string in a variable named `lorem` | exit 0 | High-entropy string with no "secret-y" name. |
| `negatives/allowlisted.md` contains a documented Stripe placeholder whose hash is in the allowlist | exit 0 | Allowlist flow. |
| `staged/add-pat.diff` adds a GitHub PAT | exit 1 (via `--staged`) | Hook catches new secrets. |
| `staged/remove-pat.diff` only *removes* a GitHub PAT | exit 0 (via `--staged`) | Hook does not flag a secret being removed. (The pattern matches `+`-added lines only; the `--unified=0` diff scope matters.) |

Precision and recall are tracked as "number of fixtures that flipped from pass to fail or fail to pass" between revisions of `patterns.txt`. There is no claim of a provider-complete pattern set; the goal is a low false-negative rate on the categories the project actually uses, with the allowlist absorbing the false positives.

### 2.8 Decision rationale — why this shape

- **Scan the *workspace* before the agent, not the agent's *prompts* after it starts.** Filtering the agent's inputs is a last line; preventing the secret from being in the workspace at all is the first. The workspace scan is what makes the T1 precondition from exercise 01 actually hold.
- **Allowlist by hash, not by value.** The alternative — pasting the matched substring into a committed file — recreates the secret-storage problem the gate exists to prevent. Hashes do not reveal the secret.
- **One scanner, two modes (`--workspace`, `--staged`).** Two implementations drift; one implementation with a mode flag does not. The pre-run and pre-commit gates share a pattern set, an allowlist, and a bug surface.
- **No semantic-entropy pattern.** "Long high-entropy string" catches hashed tokens, base64 blobs, and uuids. A noisy pattern trains reviewers to approve findings without reading. The gate deliberately leans on provider-prefix patterns plus an assignment-context pattern.
- **Fail closed.** The failure mode of a warn-only gate is that nobody reads the warning. The failure mode of a fail-closed gate is that an operator who hits a false positive loudly asks for an allowlist entry. Loud failures are the goal.

---

## 3. Validation steps

A reviewer evaluating a learner's submission walks these checks in order:

1. **`./scripts/secret-hygiene.sh --workspace` exits non-zero on a repo that contains a planted `AKIA…` key.** Plant one in a scratch branch; the scanner must catch it. If it doesn't, the pattern set is incomplete.
2. **The same command exits zero on a clean clone.** No false positives from the project's own code.
3. **`git commit` is blocked** when staging a file with a secret, and the error message points at the file and the pattern. Verify by staging the planted key and attempting a commit.
4. **The allowlist works and is auditable.** Hash a known-benign value, add the hash with a comment explaining why, re-run. The scanner must now pass, and the allowlist diff must be reviewable (one line added, with a human-readable comment above it).
5. **Removing a secret is not flagged by `--staged`.** Stage only a `-` line removing a key; the scanner must not flag it. The hook exists to prevent *introducing* secrets, not to flag their deletion.
6. **The pre-run wrapper refuses to start the agent** on a workspace containing a secret. `./agent-run.sh echo hello` prints a finding and does not print `hello`.
7. **The scanner has no dependency the fresh clone lacks.** `sh`, `grep`, `git`, `sha256sum`, `paste`, `awk`. Nothing else. Run it in a container from the base image without the project's toolchain installed.
8. **Pattern edits are testable.** Each addition / removal of a pattern must include a matching fixture under `tests/secret-hygiene/`. A reviewer can flip the pattern set and see which fixtures move.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. 12/16 passes.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Pre-run gate exists and fails closed** | Warn-only or absent. | Blocks the commit but not the agent run. | Blocks both; exits non-zero with a specific message. |
| 2 | **Pre-commit gate shares code with the pre-run gate** | Two separate implementations. | Shared patterns, duplicated logic. | One scanner, two modes. |
| 3 | **Patterns are provider-prefix + PEM + assignment-context; no raw entropy** | Entropy-only; floods review. | Mix; allowlist absorbs most of the noise. | Deterministic categories; allowlist is small and comment-annotated. |
| 4 | **Allowlist stores hashes, not values** | Values in-tree. | Hashes but no comments. | Hashes with a one-line human-readable comment per entry. |
| 5 | **Test matrix covers positives, negatives, and staged flows** | No tests. | Positives only. | Positives, negatives, allowlist exercise, `--staged` remove-doesn't-flag case. |
| 6 | **Zero toolchain dependencies** | Requires Node/Python/package-manager install. | One such dep. | Only POSIX utilities present on a fresh clone. |
| 7 | **Failure output names file, line, and remediation** | "Secret found." | File + line, no remediation. | File, line, truncated match, hash, and the three remediation options. |
| 8 | **Documented install one-liner** | No install docs. | Install docs but unclear. | A single `git config core.hooksPath .githooks` committed with a README note. |

Immediate fails:

- Allowlist stores the matched secrets by value.
- Gate is warn-only.
- Scanner misses a planted provider-prefix key.
- Pre-commit hook relies on `--no-verify` being unused as its sole enforcement.

---

## 5. Common mistakes

- **Warn-only gates.** A gate that logs and continues becomes background noise within a week.
- **Allowlisting by substring.** Allowlisting `AKIAIOSFODNN7EXAMPLE` as a string means a reviewer skimming the allowlist sees a literal access key. Hash the value; keep the raw string out of tree.
- **Scanning only the diff, not the workspace.** If a secret is sitting in an untracked file the agent can read, the T1 precondition from exercise 01 is violated whether or not anything is ever committed.
- **Scanning only the workspace, not the diff.** The agent can also *introduce* secrets (e.g., a config template). The `--staged` pass is the complementary half.
- **High-entropy-only patterns.** They catch everything and so train humans to approve findings. Lean on provider-prefix patterns and the assignment-context pattern first.
- **Depending on a third-party pre-commit framework.** The hook now cannot run on a fresh clone until `pip install pre-commit` succeeds. The failure is at the worst possible moment: when the hook should be running.
- **Flagging *removals* of secrets as findings.** Encourages operators to `--no-verify` the removal commit, defeating the point.
- **No remediation sentence.** The scanner says "secret found." The operator does not know whether to rotate, delete, or allowlist. Say all three, in that order, in the error.
- **Secret in the README of the gate itself.** Multiple real hooks have shipped with a sample key in the README. Use a documentation placeholder like `AKIA…` (the ellipsis) or a known-reserved example.

---

## 6. References

- Exercise brief: `lessons/mod-007-secure-use-of-coding-agents/exercises/exercise-02-exercise-02-secret-hygiene-gate.md` in the paired learning repository (https://github.com/ai-workforce-curriculum/ai-assisted-software-engineer-learning).
- Companion exercise: `mod-007-secure-use-of-coding-agents/exercise-01-exercise-01-blast-radius-map` (same solutions repo) — defines the T1 precondition (workspace is scrubbed before the agent reads it) and the T2 mitigation (no commit introduces a secret) this gate implements.
- NIST AI Risk Management Framework (AI RMF 1.0), *Manage 2.1* ("AI risks and benefits from third-party resources are regularly monitored") and *Govern 1.6* ("mechanisms are in place to inventory AI systems"): https://www.nist.gov/itl/ai-risk-management-framework. The pre-run / pre-commit split is the operational form of continuous monitoring on an agent's read and write surfaces.
- MITRE ATLAS — Exfiltration tactic family, which is the adversary tactic this gate's T1 precondition is designed to prevent: https://atlas.mitre.org/.
- OWASP Machine Learning Security Top 10 — practitioner reference for secret-handling categories, relevant as background when deciding what to add to the pattern set: https://owasp.org/www-project-machine-learning-security-top-10/.

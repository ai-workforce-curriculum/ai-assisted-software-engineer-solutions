# Exercise 02 — Catch the Hallucinated API: Reference Solution

## 1. Solution overview

The exercise asks the learner to identify **hallucinated APIs** in a block of AI-generated code — calls, imports, config keys, flags, or endpoints that look plausible but do not exist in the libraries, services, or codebase the code claims to use. The learner's job is not just to notice the hallucination but to name the **class of error**, the **technique that would catch it in general**, and the **repair** that keeps the original intent.

A good answer produces three things:

1. A **triage** of the suspect snippet — which symbols are real, which are hallucinated, which are "real but misused."
2. An **evidence trail** for each verdict — the specific lookup (grep, docs page, `help()`, API reference, `pip show`) that confirmed or refuted the symbol.
3. A **repair** for each hallucination — the real symbol (or a correct alternative) that would do what the code was trying to do, with a one-line note on how to prevent the same hallucination the next time.

This solution models all three against a representative scenario: *an AI agent was asked to upload a file to S3 using `boto3` and to retry on network errors. The returned snippet mixes real `boto3` calls with hallucinated methods and keyword arguments.* The exact snippet in the learning repo may differ in surface detail; the technique is the same.

> **Note on scope.** The lesson file lives in the paired learning repository and specifies the exact snippet to triage. This solution models the triage technique against a representative snippet with the shape the module teaches against (cloud-SDK usage with plausible-looking but incorrect method names and kwargs). A grader with the lesson's own snippet should substitute its findings in §2.2 while keeping the technique in §2.1 and §2.3 unchanged.

---

## 2. Worked answer or implementation

### 2.1 Taxonomy of hallucinated API errors

Every suspect symbol falls into one of four categories. Learning to name the category matters more than catching any particular bug, because the *technique to catch it* differs per category.

| Category | What it is | How to catch it |
|---|---|---|
| **A. Pure invention** | Symbol does not exist anywhere. | Project-local: `grep -rn`. Third-party: `python -c "from X import Y"`, `pip show`, library source on GitHub, official docs. |
| **B. Wrong module path** | Symbol exists but not where the code imports it from (e.g., moved in a version bump, or lives in a submodule). | Import-time check (`python -c`), release notes, `pip show -f <pkg> \| grep <name>`. |
| **C. Wrong signature** | Symbol exists; the call is wrong (nonexistent kwarg, wrong positional order, bad type). | `help(fn)` or `inspect.signature(fn)`; the SDK's reference documentation; type hints via `mypy`. |
| **D. Right call, wrong semantics** | Symbol exists and the call type-checks, but it does not do what the code assumes (e.g., `requests.get` with `verify=False` "works" but is not the retry hook the code wanted). | Read the function's docstring and docs page; look for the *behavior* the surrounding code depends on, not just the shape. |

**Classifier before verifier.** Decide the category first. If you jump to `help()` for a pure invention you will see `AttributeError` and move on, never noticing that a sibling method exists with a slightly different name — a far more common hallucination than inventing a symbol from whole cloth.

### 2.2 The worked triage (reference scenario)

**Snippet under review (reference scenario):**

```python
import boto3
from boto3.exceptions import RetryableError

def upload_with_retry(path: str, bucket: str, key: str) -> None:
    s3 = boto3.resource("s3")
    for attempt in range(3):
        try:
            s3.Bucket(bucket).put_object(
                Key=key,
                Body=open(path, "rb"),
                RetryConfig={"max_attempts": 3, "mode": "adaptive"},
            )
            return
        except RetryableError:
            continue
    raise RuntimeError("upload failed after 3 attempts")
```

**Triage:**

| # | Symbol | Verdict | Category | Evidence | Repair |
|---|---|---|---|---|---|
| 1 | `boto3` | ✅ real | — | `pip show boto3`. | — |
| 2 | `boto3.resource("s3")` | ✅ real | — | `boto3` reference lists `resource(service_name)`. | — |
| 3 | `s3.Bucket(name).put_object(...)` | ✅ real | — | `boto3` reference: `Bucket.put_object` is a documented resource method. | — |
| 4 | `RetryableError` imported from `boto3.exceptions` | ❌ **pure invention** | A | `python -c "from boto3.exceptions import RetryableError"` → `ImportError`. `boto3.exceptions` exists but has no such name. | Catch `botocore.exceptions.ClientError` and inspect `error.response['Error']['Code']`, or let `botocore` do the retrying (see #5). |
| 5 | `RetryConfig=` kwarg on `put_object` | ❌ **wrong signature** | C | `help(s3.Bucket("x").put_object)` shows no `RetryConfig` kwarg. Retry configuration belongs on the client/resource at construction time, not on each call. | Configure retries via `botocore.config.Config(retries={"max_attempts": 3, "mode": "adaptive"})` passed to `boto3.resource("s3", config=cfg)`. Then the per-call `try/except` is unnecessary for transient errors. |
| 6 | `open(path, "rb")` inline as `Body=` | ⚠️ **right call, wrong semantics** | D | `put_object(Body=...)` accepts a file-like object. However, on failure the file object is not closed and the next retry would reopen is skipped because the body was partially consumed on the failed attempt. | Use a `with open(path, "rb") as f:` and re-open on each retry attempt, **or** pass the path to `s3.meta.client.upload_file(path, bucket, key)` which handles multipart + retry. |

Two of the six symbols are hallucinations (one pure invention, one wrong signature); one is "right call, wrong semantics." All three issues would survive a type-checker and might survive the unit tests if they mock `boto3`.

### 2.3 Repair

Equivalent code that preserves intent and uses only real symbols:

```python
import boto3
from botocore.config import Config
from botocore.exceptions import ClientError

_S3 = boto3.resource(
    "s3",
    config=Config(retries={"max_attempts": 3, "mode": "adaptive"}),
)

def upload_with_retry(path: str, bucket: str, key: str) -> None:
    try:
        _S3.meta.client.upload_file(path, bucket, key)
    except ClientError as exc:
        raise RuntimeError(f"upload failed: {exc}") from exc
```

Design notes:

- Retries are delegated to `botocore` via `Config(retries=...)`. The hallucinated `RetryConfig` kwarg is gone.
- `upload_file` handles multipart, chunk retry, and file-handle lifetime. The hand-rolled `for attempt in range(3)` loop was exactly the kind of place a hallucinated SDK call hides; deleting it is a defensive win.
- `ClientError` is the real exception taxonomy; callers who want to distinguish transient from permanent errors should branch on `exc.response["Error"]["Code"]`.

### 2.4 Prevention heuristics for the next brief

- When the brief names a library, list the **version** the code must target. Hallucinated APIs are often real-in-a-newer-version or real-in-a-fork.
- When the brief asks for retry/timeout/logging, say **where** the behavior lives (SDK config, middleware, caller). Agents hallucinate most when they are asked for cross-cutting behavior and are not told which seam to use.
- Require the brief to list the **public symbols** the implementation is allowed to use, if the surface is small. Not always practical, but for SDK-heavy work it prunes the hallucination surface dramatically.

---

## 3. Validation steps

A reviewer grading a submission should confirm:

1. **Every suspect symbol has a verdict.** Not just "the `RetryConfig` kwarg looks wrong." Every import, every call, every kwarg. A submission that catches only the most egregious bug and shrugs at the rest is a partial pass, not a solution.
2. **Verdicts cite evidence, not intuition.** `python -c "from X import Y"`, a URL to the SDK reference, a `help()` excerpt, a `pip show` output, a grep in the repo. Vague "this doesn't look right" is a smell, not evidence.
3. **Each hallucination is categorized.** A, B, C, or D from §2.1. Category drives repair strategy; a submission that only lists bugs without categorizing them has caught instances but not the pattern.
4. **Repair preserves intent.** The repaired code does what the original *tried* to do (here: upload to S3, retry transient errors, fail loudly after N tries) — not a strict superset or a diminished substitute.
5. **Repair uses only confirmed real symbols.** Reviewers should re-apply the §2.1 technique to the learner's own repair. A repair that introduces a new hallucination is not a pass.
6. **"Right call, wrong semantics" (category D) findings exist.** Submissions that catch only category A (pure invention) are using `python -c` as their only tool and will miss the subtler and more dangerous hallucinations. Expect at least one D.

---

## 4. Rubric or review checklist

Score each dimension 0 / 1 / 2. A passing submission scores ≥ 10/14 with no zeros on items 1, 2, or 5.

| # | Dimension | 0 — missing | 1 — partial | 2 — solid |
|---|---|---|---|---|
| 1 | **Coverage** | Only flagged one obvious bug. | Caught most A-category inventions, missed signature/semantics issues. | Verdict on every suspect symbol in the snippet. |
| 2 | **Evidence per verdict** | Opinion only. | Some verdicts cite a source, others do not. | Every verdict has a reproducible command, docs URL, or grep. |
| 3 | **Categorization** | None. | Mixed or inconsistent. | A/B/C/D applied correctly to every hallucination. |
| 4 | **Repair preserves intent** | Repair deletes the feature. | Repair works but changes contract (e.g., silently swallows errors). | Repair does the same observable work with real symbols. |
| 5 | **Repair is itself clean** | Repair has new hallucinations. | Repair compiles but introduces a subtler issue. | Repair re-verified by the same technique as §2.1. |
| 6 | **Prevention note** | None. | Generic. | At least one specific brief-level change that reduces the chance of a similar hallucination next time. |
| 7 | **Semantics-level finding (D)** | None. | Mentioned in passing. | Explicit D-category finding with repair. |

Immediate fail conditions:

- Flagged a real symbol as hallucinated without checking docs or `help()`.
- Repair "fixes" the code by catching `Exception` and `pass`.
- Submission concluded the snippet was fine because it type-checks.

---

## 5. Common mistakes

- **Running the code and declaring it broken or fine based on the first exception.** The hallucinated import raises `ImportError` immediately; the hallucinated kwarg raises `TypeError` at call time; the right-call-wrong-semantics bug raises nothing. Three different observable behaviors, same root class. You cannot triage by running once.
- **Trusting type hints or stubs.** Third-party stubs lag the library, and for AWS/GCP SDKs they are famously incomplete. A missing `TypeError` at `mypy` time does not mean the kwarg is real.
- **Assuming "the AI would not just make this up."** Modern LLMs hallucinate confidently for SDKs with many sibling methods and for config keys that *could plausibly* exist. The structural fix is to verify, not to calibrate your trust.
- **Catching a hallucinated exception class without noticing.** `except SomeNonexistentError:` never fires, which means the retry loop silently never retries. The code "works" against happy-path tests and fails invisibly in production.
- **Repair that over-reaches.** Rewriting the whole function when the brief was to fix the hallucination tempts the reviewer to introduce new hallucinations in the rewrite. Keep the repair minimal.
- **Skipping the prevention note.** Without feedback into the brief, the next task invites the same hallucination.

---

## 6. References

- Exercise brief: `lessons/mod-003-reviewing-ai-generated-code/exercises/exercise-02-exercise-02-catch-the-hallucinated-api.md` in the paired learning repository.
- Module overview: `mod-003-reviewing-ai-generated-code` — names hallucinated APIs as one of three failure classes the structured review pass is designed to catch.
- OWASP Machine Learning Security Top 10 — the ML top-10 catalogs supply-chain and model-output integrity risks that apply by analogy to LLM-generated code outputs. Hallucinated imports are an instance of unverified model output being executed as code. https://owasp.org/www-project-machine-learning-security-top-10/
- MITRE ATLAS — catalogs real-world adversarial techniques against AI systems; the "hallucinated package name" vector has been observed as a vehicle for dependency-confusion attacks, which is the reason hallucinated-import review is a *security* control and not only a correctness one. https://atlas.mitre.org/
- NIST AI Risk Management Framework (AI RMF 1.0): the *Measure* function covers verification of AI outputs, which the triage technique in §2.1 implements at the code-review level. https://www.nist.gov/itl/ai-risk-management-framework

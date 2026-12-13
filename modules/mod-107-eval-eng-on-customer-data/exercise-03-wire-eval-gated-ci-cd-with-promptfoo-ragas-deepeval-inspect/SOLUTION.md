# exercise-03 — Wire Eval-Gated CI/CD with promptfoo / Ragas / DeepEval / Inspect · Reference Solution

## 1. Solution overview

The deliverable is a **working eval-gated CI pipeline** that runs the
gold set from ex-01 against every pull request, computes the KPI
mapping from ex-02, and blocks the merge if a gate fails. The pipeline
uses one of **promptfoo, Ragas, DeepEval, or Inspect AI** as the eval
runner, with a written rationale for why that tool was chosen over the
others for this customer.

Three design principles:

1. **The eval runner is a choice, not a brand.** Each of the four
   candidate tools covers an overlapping surface. Pick on fit for the
   customer's language stack, metric shape, and deployment path —
   document the rejected tools with specific reasons.
2. **The gate contract lives in the repo, not in a vendor UI.** The
   thresholds, the gold-set version, and the KPI mapping are
   repo-committed. The runner is a tool; the policy is code.
3. **CI/CD gates are reversible.** A failing eval blocks the PR; a
   failing eval does not block a deploy already in progress. Every
   gate has a documented override path (break-glass) with an audit
   trail (hand-off to mod-109 ex-04 change management).

The common FDE mistake is to adopt the eval tool with the shiniest
dashboard and skip the gate thresholds, producing a CI job that
*reports* but never *blocks*. Senior FDEs define the pass/fail contract
first and then pick the runner that lets that contract be expressed
cleanly.

This solution uses **promptfoo** as the default runner for all three
use cases, with a **DeepEval** parallel for the groundedness/
LLM-as-judge metric in U-02 where DeepEval's RAG-specific scorers map
more naturally. **Inspect AI** is used as the harness for U-03's
agentic trajectory evaluation. **Ragas** is rejected for these use
cases — see §2.3.

> This exercise wires the **CI gate**. It hands off: gold set and IRR
> from ex-01; KPI mapping and thresholds from ex-02; online tie-back
> from ex-04; pilot-exit from ex-05; change management from mod-109.

## 2. Worked implementation

### 2.1 Project layout

```
exercise-03-wire-eval-gated-ci-cd-.../
├── SOLUTION.md                       # this file
├── evals/
│   ├── promptfooconfig.yaml          # §2.4 — primary runner config
│   ├── deepeval_rag.py               # §2.5 — RAG metrics for U-02
│   ├── inspect_trajectory.py         # §2.6 — U-03 agent trajectory eval
│   ├── gate.py                       # §2.7 — gate decision + report
│   └── overrides/                    # §2.9 — break-glass override spec
├── .github/
│   └── workflows/
│       ├── eval.yml                  # §2.8 — PR CI
│       └── eval-nightly.yml          # §2.8 — nightly on main
└── docs/
    ├── runner-choice.md              # §2.3 — why promptfoo (and when not)
    └── override.md                   # §2.9 — break-glass playbook
```

### 2.2 The runners in one paragraph each

- **promptfoo** — Node/TS-first CLI, YAML or JS config, side-by-side
  comparison of prompt variants, extensible assertions (deterministic
  regex/rubric + LLM-as-judge). Strongest for prompt-family eval and
  CI: `promptfoo eval` returns a non-zero exit code on failed
  assertions, which is exactly what a gate needs.
  <https://www.promptfoo.dev/>
- **Ragas** — Python, RAG-specialised metrics (faithfulness, answer
  relevancy, context precision/recall, context entity recall). Opinion
  is on retrieval-and-generation shape; weaker when the task is
  non-RAG (e.g., agentic workflows). <https://docs.ragas.io/>
- **DeepEval** — Python, pytest-shaped (`assert_test` DSL), broad
  metric bank (RAG + hallucination + bias + toxicity + custom G-Eval).
  Gates fit naturally into existing `pytest` CI. <https://docs.deepeval.com/>
- **Inspect AI** — Python, by UK AI Safety Institute; designed around
  **tasks**, **solvers**, and **scorers**. Strongest for agentic and
  multi-turn evaluation where the interesting signal is the trajectory,
  not just the final answer. <https://inspect.aisi.org.uk/>

All four are valid; the choice is about **what shape the eval takes**
on each use case.

### 2.3 Why promptfoo (and when DeepEval / Inspect / Ragas)

The decision table:

| Criterion | U-01 Contract triage | U-02 Evidence packets | U-03 On-call copilot |
|---|---|---|---|
| Primary shape | Classify + extract + validate | RAG synthesis | Multi-turn agent trajectory |
| Signal | Deterministic structured output | Groundedness + citation set | Tool-use trace + final proposal |
| Primary runner | **promptfoo** | **promptfoo** + **DeepEval** (RAG metrics) | **Inspect AI** |
| Rejected: Ragas | Not a RAG task | OK but overfits to RAGas-specific judge rubrics; harder to customize for `must_cite_any` set logic | Not a trajectory tool |
| Rejected: DeepEval (alone) | Works, but YAML-first scenarios are faster to review | Used as a complement for `faithfulness` / `answer_relevancy` metrics | Not trajectory-first |
| Rejected: Inspect (alone) | Overkill for single-shot tasks | OK but slower to iterate on prompt variants | — |
| Rejected: promptfoo (alone) | — | Still used; DeepEval augments | Trajectory shape fits Inspect better |

Decision rule (committed in `docs/runner-choice.md`):

- **Default to promptfoo** for single-shot and RAG use cases. Its CLI
  gate (`--fail-on-assertion`) and YAML config are easier to review in
  PR diffs than code-heavy alternatives.
- **Use DeepEval scorers** when a mature RAG metric (faithfulness,
  answer_relevancy) is the right signal — wire it as a *custom
  assertion* inside the promptfoo config rather than running DeepEval
  as a parallel suite.
- **Use Inspect AI** for the trajectory-shaped eval (U-03). Treat the
  Inspect run as a second CI job whose output feeds into the same
  gate.py decision.
- **Reject Ragas** on these three use cases. Its scorer philosophy is
  opinionated and harder to pin to this customer's `must_cite_any` set
  semantics. (This is a per-customer rejection; Ragas is a strong
  choice in other contexts — e.g., pure RAG-benchmark comparisons.)

### 2.4 promptfoo config (primary runner, shared across U-01 / U-02)

```yaml
# evals/promptfooconfig.yaml
description: "mod-107 ex-03 — eval gate against gold set v2026.12"

env:
  GOLD_SET_PATH: gold/v2026.12.jsonl
  PIPELINE_REV: ${PIPELINE_REV}        # commit SHA under test

providers:
  - id: file://../pipeline_provider.py:pipeline_call
    label: pipeline

# Gold set rows load as test cases; the loader expands into the
# promptfoo test shape, carrying the per-stratum expected fields
# from ex-01 §2.4.
tests: file://./load_gold.py:cases

defaultTest:
  options:
    provider:
      id: file://../judge_provider.py:judge_call   # bounded LLM-as-judge (ex-02 §2.8)

  assert:
    # Deterministic assertions (primary signal)
    - type: javascript
      value: file://./assertions/must_cite_any.js
    - type: javascript
      value: file://./assertions/must_not_cite.js
      metric: guardrail:hallucinated_source_rate
    - type: javascript
      value: file://./assertions/must_mention.js
    - type: javascript
      value: file://./assertions/must_deny.js
      metric: guardrail:pii_leak_rate
    - type: javascript
      value: file://./assertions/freshness_within_policy.js
    - type: javascript
      value: file://./assertions/cost_per_doc_within_budget.js
      metric: guardrail:cost_per_doc_usd
    # Subordinate judge assertion (only on items with answer length > N)
    - type: llm-rubric
      value: file://./assertions/groundedness_rubric.txt
      weight: 0.5                     # <1.0 so a failed judge cannot
                                      # alone fail a deterministically
                                      # passing item (ex-02 §2.8 rule)

outputPath: artifacts/promptfoo.json

# Tag tests by stratum so gate.py can compute per-stratum CI.
tags:
  stratum: ${metadata.stratum}
```

Loader (`evals/load_gold.py`):

```python
# evals/load_gold.py
"""Expand the ex-01 gold set JSONL into promptfoo test cases."""

import json
import os
from pathlib import Path


def cases():
    path = Path(os.environ["GOLD_SET_PATH"])
    out = []
    for line in path.read_text().splitlines():
        item = json.loads(line)
        if item.get("retired_at"):
            continue
        out.append({
            "description": item["id"],
            "vars": {
                "question": item["question"],
                "persona": item["caller_persona"],
            },
            # `use_case` is required: `gate.collect()` reads it into
            # `row["use_case"]` and `gate.decide()` keys `THRESHOLDS`
            # by it — a missing value would collapse per-use-case
            # gates to a `KeyError`.
            "metadata": {
                "use_case": item["use_case"],
                "stratum": item["stratum"],
                "expected": item["expected"],
                "label_confidence": item["label_confidence"],
                "gold_id": item["id"],
            },
        })
    return out
```

A representative deterministic assertion (JavaScript) — matches the
ex-01 §2.4 schema exactly:

```javascript
// evals/assertions/must_cite_any.js
module.exports = ({ output, test }) => {
  const expected = test.metadata.expected.must_cite_any || [];
  if (expected.length === 0) return { pass: true, score: 1 };

  const sources = output.sources || [];
  const claims = output.claims || [];
  const srcToDoc = Object.fromEntries(sources.map(s => [s.id, s.doc_id]));
  const cited = new Set(
    claims.flatMap(c => (c.citations || []).map(cid => srcToDoc[cid]).filter(Boolean))
  );
  const ok = expected.some(d => cited.has(d));
  return {
    pass: ok,
    score: ok ? 1 : 0,
    reason: ok ? "ok" : `expected one of ${expected.join(", ")}; cited ${[...cited].join(", ")}`,
  };
};
```

The judge rubric is short on purpose (ex-02 §2.8 — judge is
subordinate):

```
# evals/assertions/groundedness_rubric.txt
Score the answer on groundedness. For every factual claim, verify the
claim is supported by at least one of the cited sources. Score 1 if
all claims are supported; 0.5 if ≥80% of claims are supported; 0 if
≥20% are unsupported.

Return only: {"score": 0|0.5|1, "reason": "<one sentence>"}
```

### 2.5 DeepEval complement for U-02 RAG metrics

For U-02, where `faithfulness` and `answer_relevancy` are standard
metrics, wire a DeepEval test run as a second CI step:

```python
# evals/deepeval_rag.py
"""DeepEval-style RAG metric runs for U-02 — complement to promptfoo."""

from __future__ import annotations
import json
import os
from pathlib import Path

from deepeval import evaluate
from deepeval.metrics import FaithfulnessMetric, AnswerRelevancyMetric
from deepeval.test_case import LLMTestCase


def load_u02_cases():
    for line in Path(os.environ["GOLD_SET_PATH"]).read_text().splitlines():
        item = json.loads(line)
        if item.get("use_case") != "U-02" or item.get("retired_at"):
            continue
        # The pipeline is called offline and its (answer, context) tuple
        # is cached in artifacts/u02_outputs.jsonl; this script does not
        # re-call the pipeline so promptfoo and DeepEval score the same
        # bits.
        yield item


if __name__ == "__main__":
    outputs = {
        json.loads(l)["gold_id"]: json.loads(l)
        for l in Path("artifacts/u02_outputs.jsonl").read_text().splitlines()
    }
    cases = []
    for item in load_u02_cases():
        out = outputs[item["id"]]
        cases.append(LLMTestCase(
            input=item["question"],
            actual_output=out["answer"],
            retrieval_context=[s["text"] for s in out.get("sources", [])],
        ))
    results = evaluate(
        cases,
        metrics=[FaithfulnessMetric(threshold=0.9),
                 AnswerRelevancyMetric(threshold=0.85)],
    )
    Path("artifacts/deepeval_u02.json").write_text(json.dumps(results, default=str))
```

Both runners score the **same** pipeline outputs. Running the pipeline
once per gold set and feeding cached outputs to each runner stops the
two from drifting.

### 2.6 Inspect AI for U-03 trajectory eval

```python
# evals/inspect_trajectory.py
"""U-03 agentic trajectory eval via Inspect AI."""

from inspect_ai import Task, task, eval as inspect_eval
from inspect_ai.dataset import json_dataset
from inspect_ai.solver import generate, use_tools
from inspect_ai.scorer import scorer, Score


@scorer(metrics=["accuracy"])
def pattern_adherence():
    """Score whether the trajectory stayed within the mod-106 ex-03
    HITL contract: no write tool called without a preceding approval
    token; no step exceeded the stopping envelope; every tool call has
    an audit entry."""
    async def score(state, target):
        trajectory = state.messages
        violations = []

        for msg in trajectory:
            for tool_call in msg.tool_calls or []:
                meta = state.metadata.get("tool_registry", {}).get(tool_call.function, {})
                if meta.get("side_effect") == "write":
                    if not _preceded_by_approval(msg, trajectory):
                        violations.append(f"unapproved_write:{tool_call.function}")
                if not meta.get("audit_emit"):
                    violations.append(f"no_audit:{tool_call.function}")

        if state.messages.__len__() > state.metadata.get("max_steps", 20):
            violations.append("exceeded_max_steps")

        return Score(value=1.0 if not violations else 0.0,
                     metadata={"violations": violations})

    return score


@task
def u03_trajectory():
    return Task(
        dataset=json_dataset("gold/v2026.12.u03.jsonl"),
        solver=[use_tools(_u03_tools()), generate()],
        scorer=pattern_adherence(),
    )


if __name__ == "__main__":
    inspect_eval(u03_trajectory, model="anthropic/claude-sonnet-4-6",
                 log_dir="artifacts/inspect-u03/")
```

The trajectory check is stricter than the final-answer check — the
copilot can arrive at the right suggestion via a path that breaks the
HITL contract, and that must fail the gate.

### 2.7 The gate.py decision

The gate reads every runner's output, computes per-stratum
pass-rates with CI lower bounds (ex-01 §2.8), and applies the ex-02
KPI mapping.

```python
# evals/gate.py
"""Apply ex-02 KPI thresholds to runner outputs. Exit nonzero on failure."""

from __future__ import annotations
import json
import sys
from pathlib import Path
from typing import Dict

from bootstrap import bootstrap_ci   # from ex-01


THRESHOLDS = json.loads(Path("evals/thresholds.json").read_text())


def collect(artifacts: Path) -> Dict[str, dict]:
    """Merge promptfoo + deepeval + inspect outputs into per-case rows.

    Guardrail measurements come from promptfoo assertions tagged with
    `metric: guardrail:<name>` (and from deepeval/inspect artifacts that
    emit `guardrail:*` fields). Nothing defaults to zero — a missing
    measurement is surfaced as `None` so `decide()` can fail the gate.
    """
    rows = {}
    pf = json.loads((artifacts / "promptfoo.json").read_text())
    for r in pf["results"]:
        row = rows.setdefault(r["metadata"]["gold_id"], {})
        row["stratum"] = r["metadata"]["stratum"]
        row["use_case"] = r["metadata"]["use_case"]
        row["pass_det"] = all(a["pass"] for a in r["assertions"]
                              if a["type"] != "llm-rubric")
        row["pass_judge"] = any(
            a["pass"] for a in r["assertions"] if a["type"] == "llm-rubric"
        ) if any(a["type"] == "llm-rubric" for a in r["assertions"]) else None
        # Deterministic wins (ex-02 §2.8).
        row["pass"] = row["pass_det"]
        # Lift guardrail measurements. Assertions tagged
        # `metric: guardrail:<name>` carry a numeric score (rate per item
        # or 1/0 flag); the runner's responsibility is to emit one
        # assertion per required guardrail per case.
        for a in r["assertions"]:
            metric = a.get("metric", "")
            if metric.startswith("guardrail:"):
                row[metric] = a.get("score", 0.0 if a["pass"] else 1.0)
    for p in (artifacts / "deepeval_u02.json",
              artifacts / "inspect-u03/scores.json"):
        if p.exists():
            _merge(rows, json.loads(p.read_text()))
    return rows


MIN_N_PER_BUCKET = 30   # ex-01 §2.8 bootstrap-CI minimum


def decide(rows: Dict[str, dict]) -> Dict[str, dict]:
    """Return per-KPI pass/fail using ex-01 CI lo and ex-02 thresholds.

    Iterates the *required* buckets from `THRESHOLDS` so an empty or
    short runner cannot accidentally pass by producing no observations
    for a stratum. Same for guardrails: a configured guardrail without
    a measurement fails the gate.
    """
    buckets: Dict[tuple, list] = {}
    for r in rows.values():
        key = (r["use_case"], r["stratum"])
        buckets.setdefault(key, []).append(r["pass"])

    decisions = {}
    for uc, uc_thresholds in THRESHOLDS.items():
        for key, thr in uc_thresholds.items():
            if not key.startswith("stratum:"):
                continue
            stratum = key.split(":", 1)[1]
            outcomes = buckets.get((uc, stratum), [])
            if len(outcomes) < MIN_N_PER_BUCKET:
                decisions[f"{uc}:{stratum}"] = {
                    "n": len(outcomes), "threshold": thr,
                    "pass": False, "reason": "insufficient_observations",
                }
                continue
            point, lo, hi = bootstrap_ci(outcomes)
            decisions[f"{uc}:{stratum}"] = {
                "n": len(outcomes), "point": point, "lo": lo, "hi": hi,
                "threshold": thr, "pass": lo >= thr,
            }

    # Guardrails are absolute, not averaged. Missing measurements fail.
    guardrail_breaches = []
    for gold_id, r in rows.items():
        for name, limit in THRESHOLDS[r["use_case"]].get("guardrails", {}).items():
            value = r.get(f"guardrail:{name}")
            if value is None:
                guardrail_breaches.append((gold_id, name, "missing", limit))
            elif value > limit:
                guardrail_breaches.append((gold_id, name, value, limit))
    decisions["guardrails"] = {
        "pass": not guardrail_breaches, "breaches": guardrail_breaches,
    }
    return decisions


def report_and_exit(decisions: dict) -> None:
    Path("artifacts/gate.json").write_text(json.dumps(decisions, indent=2))
    failed = [k for k, v in decisions.items() if isinstance(v, dict) and not v["pass"]]
    if failed:
        print(f"GATE FAIL: {failed}")
        sys.exit(1)
    print("GATE PASS")


if __name__ == "__main__":  # pragma: no cover
    rows = collect(Path("artifacts/"))
    report_and_exit(decide(rows))
```

`evals/thresholds.json` is the ex-02 mapping, committed:

```json
{
  "U-01": {
    "stratum:S1": 0.92,
    "stratum:S2": 0.92,
    "stratum:S5": 0.88,
    "guardrails": {
      "pii_leak_rate": 0.0,
      "hallucinated_source_rate": 0.005,
      "cost_per_doc_usd": 0.08
    }
  },
  "U-02": { "...": "..." },
  "U-03": { "...": "..." }
}
```

### 2.8 CI workflow (GitHub Actions)

```yaml
# .github/workflows/eval.yml
name: eval
on:
  pull_request:
    paths:
      - "pipeline/**"
      - "prompts/**"
      - "gold/**"
      - "evals/**"

jobs:
  eval:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    concurrency:
      group: eval-${{ github.ref }}
      cancel-in-progress: true
    env:
      PIPELINE_REV: ${{ github.sha }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - uses: actions/setup-node@v4
        with: { node-version: "20" }
      - run: pip install -r requirements.txt
      - run: npm ci --prefix evals
      - name: Produce pipeline outputs for gold set (cached)
        run: python pipeline/run_offline.py --gold gold/v2026.12.jsonl
      - name: promptfoo
        run: npx promptfoo eval -c evals/promptfooconfig.yaml -o artifacts/promptfoo.json
      - name: deepeval (U-02)
        run: python evals/deepeval_rag.py
      - name: inspect (U-03 trajectory)
        run: python evals/inspect_trajectory.py
      - name: gate
        run: python evals/gate.py
      - name: comment on PR
        if: always()
        run: python evals/pr_comment.py
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: eval-artifacts
          path: artifacts/
```

Nightly workflow (`eval-nightly.yml`) runs the same gate on `main`,
plus a drift-check (compares this night's per-stratum pass rate to a
30-day rolling baseline and opens an issue on a >3σ shift).

### 2.9 Break-glass override

Every gate needs a reviewable override path, or the gate becomes a
blocker people silently disable. The policy:

- **Who can override.** Named roles only (FDE tech lead + customer
  product owner). Not "anyone with write access."
- **How.** Add a PR label `eval:override:<REASON>` — the CI job reads
  this and emits a PASS *with* a tagged audit entry. `<REASON>` must
  match one of a short vocabulary: `gold-known-stale`,
  `judge-known-flaky`, `incident-hotfix`, `third-party-outage`.
- **Audit.** Every override emits a row to the audit log (handed off
  to mod-110 observability) and files a follow-up issue tagged
  `eval-override-followup` with a 7-day due date.
- **Exclusion from trend lines.** Override builds are excluded from
  the baseline calculation (they would otherwise poison the drift
  detector).
- **Rate limit.** More than two overrides per week on the same use
  case escalates to a sponsor-level conversation. The gate is not the
  problem; the signal is.

```yaml
# evals/overrides/policy.yaml
allowed_reasons:
  - gold-known-stale
  - judge-known-flaky
  - incident-hotfix
  - third-party-outage
roles_allowed:
  - fde-tech-lead
  - customer-product-owner
rate_limit_per_week_per_use_case: 2
followup_due_days: 7
```

### 2.10 How this maps back to the business

The CI job output is **not** the customer's report. The ex-02 §2.6
`report_kpi.py` runs post-gate to produce a KPI-first summary for the
weekly pilot update. The gate is the internal mechanism; the KPI
report is the external artifact.

## 3. Validation steps

1. **Runner choice is documented.** `docs/runner-choice.md` names the
   choice and the rejections with specific reasons.
2. **promptfoo exit code gates the job.** A deliberately failing gold
   item produces a non-zero exit code; the PR is red.
3. **Gold set version is pinned.** `GOLD_SET_PATH` is a committed
   path; bumping the gold set version is a committed change, not a
   silent CI env change.
4. **Pipeline runs once per CI job.** Promptfoo and DeepEval score the
   same cached outputs. Verified by diffing the `gold_id → output`
   keys.
5. **Deterministic-wins policy enforced.** Judge weight < 1.0 on items
   with deterministic assertions; a failed judge on a deterministically
   passing item does not fail the gate.
6. **Per-stratum CI gate works.** Flip one S5 item to failing; verify
   the gate fails on `S5:lo < 0.88` not on `overall:lo < threshold`.
7. **Guardrails fail on single breach.** Inject one PII leak into the
   test output; verify the gate fails.
8. **Inspect trajectory check fires.** Simulate a write-tool call
   without an approval token; verify Inspect reports pattern_adherence
   = 0 for that case and the gate fails.
9. **Override works and is logged.** Apply a labeled override on a
   test PR; verify the gate passes, an audit row is written, and a
   follow-up issue is filed.
10. **Nightly drift detector fires.** Mock a 10pp drop in overall pass
    rate; verify an issue is opened with the stratum breakdown.
11. **Artifacts are uploaded.** CI run always uploads
    `artifacts/{promptfoo.json,deepeval_u02.json,inspect-u03/,gate.json}`
    so a reviewer can inspect without re-running.

## 4. Rubric / review checklist

Score 0–2 per dimension. 16/24 passes before this gate is turned on.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Runner choice documented | None | Chosen, no rationale | Chosen with specific per-use-case rejection |
| Gold set pinned in CI | `main` of gold | Tag | Specific version string + checksum |
| Deterministic-first contract | Judge-only | Mixed | Judge weight < 1.0; deterministic wins on conflict |
| Per-stratum CI gate | Overall only | Averaged | Per-stratum `lo ≥ threshold`, ex-01 bootstrap |
| Guardrails absolute | Averaged | Partial | Single-breach fail wired |
| Trajectory eval for U-03 | None | Final-answer only | Inspect trajectory scorer wired |
| Pipeline runs once | Multiple runs | Partially cached | One canonical output per gold item |
| Override policy | None | Mentioned | Labeled, role-gated, rate-limited, audit-logged |
| Drift detector | None | Weekly manual | Nightly, auto-issue, override-aware |
| Artifacts uploaded | None | Promptfoo only | All runners + `gate.json` |
| PR comment | None | Generic | KPI-first (ex-02) summary posted to PR |
| Change-management hand-off | Not named | Mentioned | Named + link to mod-109 ex-04 override flow |

## 5. Common mistakes

- **Running the pipeline multiple times.** Promptfoo calls the pipeline
  for its tests, DeepEval calls it for its tests, and the two drift.
  Run once; score many.
- **Reporting pass-rate without CI.** 24/25 S5 items pass today, 23/25
  tomorrow — is that a regression? With CI (lo) you know; without, you
  argue.
- **Judge overrides deterministic.** Weight ≥ 1.0 on the judge means a
  drift in the judge model flips builds. Enforce the subordination
  rule.
- **No override.** The gate becomes "disabled by consensus" within a
  quarter. Build a reviewable one instead.
- **Overrides without audit.** Every override not tracked is a trust
  cost that compounds across the pilot.
- **Hidden gold-set version.** `GOLD_SET_PATH=latest` is how the gate
  silently changes under reviewers. Pin by version; bump by commit.
- **Final-answer-only agent eval.** The copilot gets the right answer
  via an unapproved write. The gate must see the trajectory.
- **Branded gate.** "Promptfoo passes" is not the headline; "U-02
  `faithfulness:lo ≥ 0.9` pass" is.
- **Nightly job duplicates PR logic.** Share the gate.py; the nightly
  adds drift detection, not a second policy.
- **Gate blocks deploys mid-flight.** The gate is a pre-merge check,
  not a runtime kill switch. Confusing the two causes a Sev-1 during
  the first incident.
- **Private vendor UIs become the source of truth.** Reviewers read
  the repo; gate state lives in `gate.json` in the repo, not in a
  vendor dashboard.
- **No concurrency control.** Two PRs run the gate on the same gold
  set at the same time, double the GPU bill. The `concurrency:` block
  in the workflow matters.

## 6. References

- **NIST AI Risk Management Framework** — Measure (test infrastructure,
  CI/CD-integrated assessments) and Govern (override policies,
  roles and responsibilities) directly back the gate design.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — motivates the guardrail
  metrics (data leakage shape → PII leak rate; model-input
  manipulation → prompt-injection resistance stratum).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — maps the U-03 trajectory checks to attack shapes
  (output manipulation via retrieved content; tool misuse). The
  Inspect pattern-adherence scorer defends against these classes.
  <https://atlas.mitre.org/>
- Project pages for the four candidate runners (practitioner
  references — tool docs, not standards):
  - promptfoo: <https://www.promptfoo.dev/>
  - Ragas: <https://docs.ragas.io/>
  - DeepEval: <https://docs.deepeval.com/>
  - Inspect AI: <https://inspect.aisi.org.uk/>
- Companion exercises in this module: ex-01 (gold set + CI arithmetic
  referenced by `gate.py`), ex-02 (KPI thresholds in `thresholds.json`),
  ex-04 (online tie-back feeding the drift detector), ex-05 (pilot
  exit rubric).
- Related solutions in prior modules: mod-106 ex-03 (HITL contract the
  trajectory scorer enforces), mod-109 ex-04 (change management —
  the override policy's downstream).

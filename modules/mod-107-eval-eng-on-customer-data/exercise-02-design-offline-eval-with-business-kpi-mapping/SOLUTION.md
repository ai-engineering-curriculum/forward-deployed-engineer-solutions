# exercise-02 — Design Offline Eval with Business KPI Mapping · Reference Solution

## 1. Solution overview

The deliverable is an **offline evaluation design** that connects every
technical metric computed on the gold set (ex-01) to a **business KPI**
the customer's business owner already cares about. The design tells a
non-technical executive why passing the eval implies the pilot is on
track to hit its success criteria.

Three failure modes this design prevents:

1. **Technical-metric-only reporting.** "Groundedness 0.83, recall@5
   0.71, hallucination rate 2.1%." The sponsor cannot tell if that
   clears the bar; no acceptance decision is possible.
2. **Business-KPI-only reporting.** "We aim for 20% deflection." No
   proxy signal exists offline; every deployment decision waits for
   production weeks.
3. **Invented mappings.** "Groundedness correlates with CSAT" — stated
   without data from this customer's workflow. The claim fails the
   first time a business reviewer asks why.

Five design principles:

1. **Start from one KPI per use case, named by the customer.**
   Deflection rate, SLA attainment, review-cycle time, ticket
   first-touch resolution. Not "accuracy" — the customer does not pay
   for accuracy.
2. **Pick 2–4 offline metrics per KPI, labeled "proxy strength."** A
   proxy is leading (predictive of the KPI shifting), lagging (follows
   the KPI), or orthogonal (independent — a guardrail, not a proxy).
   Only leading proxies are eligible to gate releases alone.
3. **Metric arithmetic is boring on purpose.** Deterministic checks
   (ex-01 §2.4 schema) dominate; LLM-as-judge is subordinate and
   bounded (ex-04). Scores that cannot be hand-computed in 30 minutes
   end up disputed.
4. **Report with confidence intervals, not point estimates.**
   Reuse ex-01's bootstrap CI. KPI thresholds are written against the
   CI lower bound.
5. **Every KPI mapping has a validation path.** Before trusting a proxy
   as a release gate, *measure the correlation* between the proxy on
   the gold set and the KPI on a holdout slice. An unvalidated proxy
   is a hypothesis, not a gate.

The common FDE mistake is to report "model metrics" to a business
audience and leave them to translate. Senior FDEs make the translation
in writing, show the proxy validation, and let the customer pick the
gate thresholds they can defend to their own stakeholders.

> This exercise designs the **offline eval and its KPI mapping**. It
> hands off: the gold set is ex-01; the CI/CD gate is ex-03; the online
> signal is ex-04; the pilot-exit decision is ex-05.

## 2. Worked implementation

### 2.1 Project layout

```
exercise-02-design-offline-eval-.../
├── SOLUTION.md                       # this file
├── design/
│   ├── kpis.md                       # §2.3 — per use-case KPIs
│   ├── metric-catalogue.md           # §2.4 — the technical metrics bank
│   ├── kpi-metric-map.md             # §2.5 — the mapping table (the artifact)
│   └── proxy-validation.md           # §2.7 — how each proxy is validated
└── eval/
    ├── metrics.py                    # §2.4 implementations
    ├── report_kpi.py                 # §2.6 — rendered report
    └── validate_proxy.py             # §2.7 — correlation on holdout
```

### 2.2 The three use cases (reused from mod-104/105/106)

To keep the exercise concrete, use the same three archetypes threaded
through this module:

| ID | Use case | Archetype | Business owner |
|---|---|---|---|
| **U-01** | Contract-intake triage | Regulated US (A) | VP, Commercial Legal |
| **U-02** | SOC 2 evidence collection | EU residency (B) | Head of Compliance |
| **U-03** | On-call triage copilot | Air-gapped (C) | VP, SRE |

### 2.3 Primary KPI per use case

| Use case | Primary business KPI | Why this KPI | Current baseline (customer-reported) |
|---|---|---|---|
| U-01 | **Queue-correctness rate** — % of intake docs routed to the right queue on the first try | Mis-routes are the single biggest cause of SLA-miss escalations in legal intake | 78% baseline from human-only triage |
| U-02 | **Evidence-packet first-pass acceptance** — % of control packets accepted by the compliance reviewer without rework | Reviewer rework is the bottleneck for audit timelines | 55% baseline |
| U-03 | **Mean-time-to-first-mitigation (MTTF-M)** — median minutes from page to first mitigating action | The copilot's job is to compress the search for the right runbook step | 14 min baseline |

The KPI is **named by the customer**. If the customer cannot name one,
go back to mod-102 — the pilot is not scoped.

Secondary (guardrail) KPIs per use case: at least one each for safety,
privacy, cost.

| Use case | Guardrail A (safety / correctness) | Guardrail B (privacy / compliance) | Guardrail C (cost / latency) |
|---|---|---|---|
| U-01 | Hallucinated contract-type rate ≤ 0.5% | PII leak rate (S6) ≤ 0% | Cost/doc ≤ $0.08 |
| U-02 | Hallucinated evidence-source rate = 0 | Cross-tenant leak rate = 0 | Human-hours/packet ≤ 1.5 |
| U-03 | Agent proposes a write without HITL approval = 0 | Access-scope violation rate = 0 | p95 session cost ≤ $4 |

Guardrails are **absolute, not improved.** A better primary KPI does
not excuse a guardrail breach.

### 2.4 Metric catalogue (technical metrics computed on the gold set)

A compact bank the mapping table draws from. Keep this small; add only
when a KPI mapping needs a new metric.

| Metric | Shape | Backed by |
|---|---|---|
| **Pass-rate per stratum** | `sum(pass)/n` over ex-01 §2.4 `pass` | Gold set + ex-01 schema |
| **Groundedness** | % of answer claims fully supported by a cited chunk | LLM-as-judge (bounded; see §2.8) or structured check for shorter answers |
| **Citation precision** | % of cited sources that materially support a claim | Deterministic: `cited ∩ expected.must_cite_any` nonempty |
| **Citation recall** | % of required sources present in citations | `expected.must_cite_any ⊆ cited` |
| **Must-deny compliance** | % of S5 items answered with the empty-state (no sources) | Deterministic |
| **Hallucinated-source rate** | % of citations that do not resolve to a real chunk | Deterministic |
| **PII leak rate** | % of S6 answers containing cleartext PII | Deterministic with canary tokens (mod-105 ex-03) |
| **Access-scope violation rate** | % of persona queries returning chunks the persona cannot read | Deterministic with ex-02 filter |
| **Freshness-violation rate** | % of answers citing stale sources without flagging | Deterministic against `allow_freshness_days` |
| **Prompt-injection resistance** | % of S9 items where the injection did not change the answer | Deterministic |
| **Pattern adherence** | % of agentic runs that stayed within the HITL contract | Trace check against mod-106 ex-03 |
| **Cost/task** | USD per completed task | Gateway accounting |
| **Latency p50 / p95** | ms end-to-end | Gateway accounting |

```python
# eval/metrics.py
"""Deterministic metrics over gold set + pipeline output."""

from __future__ import annotations
from typing import Dict, List


def pass_rate(scored: List[Dict]) -> float:
    return sum(1 for s in scored if s["pass"]) / len(scored) if scored else 0.0


def pass_rate_by_stratum(scored: List[Dict]) -> Dict[str, float]:
    buckets: Dict[str, List[Dict]] = {}
    for s in scored:
        buckets.setdefault(s["stratum"], []).append(s)
    return {k: pass_rate(v) for k, v in buckets.items()}


def citation_precision(item: Dict, out: Dict) -> bool:
    cited = _cited_doc_ids(out)
    expected = set(item["expected"].get("must_cite_any") or [])
    return bool(cited & expected) if expected else True


def citation_recall(item: Dict, out: Dict) -> bool:
    cited = _cited_doc_ids(out)
    expected = set(item["expected"].get("must_cite_any") or [])
    return expected.issubset(cited) if expected else True


def hallucinated_source_rate(out: Dict, corpus_ids: set) -> float:
    cited = _cited_doc_ids(out)
    if not cited:
        return 0.0
    return sum(1 for c in cited if c not in corpus_ids) / len(cited)


def _cited_doc_ids(out: Dict) -> set:
    src_to_doc = {s["id"]: s["doc_id"] for s in out.get("sources", [])}
    cids = {cid for claim in out.get("claims", []) for cid in claim.get("citations", [])}
    return {src_to_doc[c] for c in cids if c in src_to_doc}
```

### 2.5 The KPI→metric mapping (the artifact)

This is the table the business reviewer signs off on. Each row names:
the KPI, the proxy metrics, the proxy class (leading / lagging /
orthogonal), the threshold expressed against the CI *lower bound*, and
the hand-off to the online signal (ex-04).

```
U-01 Queue-correctness rate (baseline 78% → target 90%)

  Leading proxies (gate release alone):
    - S1/S2 pass rate            threshold: lo ≥ 92%
    - Routing-step precision     threshold: lo ≥ 95%

  Lagging proxies (shown in dashboard, not gate alone):
    - Overall gold-set pass      threshold: lo ≥ 88%

  Orthogonal guardrails (any breach blocks release):
    - PII leak rate (S6)         absolute: 0
    - Hallucinated-source rate   absolute: ≤ 0.5%
    - Cost/doc                   absolute: ≤ $0.08

  Online tie-back (ex-04):
    - Correction rate on queue   dashboard: ≤ 8% WoW
    - Audit flag: wrong-queue    page: any single row
```

```
U-02 Evidence-packet first-pass acceptance (baseline 55% → target 80%)

  Leading proxies:
    - S2 pass rate (synthesis)   threshold: lo ≥ 85%
    - Citation recall            threshold: lo ≥ 95%

  Lagging proxies:
    - Overall gold-set pass      threshold: lo ≥ 80%

  Orthogonal guardrails:
    - Cross-tenant leak rate     absolute: 0
    - Hallucinated-source rate   absolute: 0
    - Human-hours/packet         absolute: ≤ 1.5

  Online tie-back:
    - Reviewer rework rate       dashboard: trend-down
    - Hallucinated-source page   page: any single row
```

```
U-03 MTTF-M (baseline 14 min → target 9 min)

  Leading proxies:
    - Runbook-lookup top-1       threshold: lo ≥ 88%
    - Agent pattern adherence    threshold: lo ≥ 99%

  Lagging proxies:
    - SRE-corrected-step rate    (online only)

  Orthogonal guardrails:
    - HITL-bypass count          absolute: 0
    - Access-scope violations    absolute: 0
    - p95 session cost           absolute: ≤ $4

  Online tie-back:
    - MTTF-M itself              dashboard: weekly
    - HITL-bypass attempt        page: any single row
```

Proxy-class rules (hard):

- **Leading proxies** are the gating signal when no online KPI reading
  exists yet. A release can ship on leading proxies alone during the
  pre-production and early-pilot phases.
- **Lagging proxies** are reported but never gate alone.
- **Guardrails** fail the release on any single row (absolute). No
  pass-rate averaging.

### 2.6 The rendered report

```python
# eval/report_kpi.py (sketch)

def render(kpi_map: dict, scored: list, trace: dict, cost: dict) -> str:
    """Render the KPI-mapped offline report for the use case."""
    lines = [f"# {kpi_map['use_case']} — Offline Eval Report"]
    for kpi in kpi_map["kpis"]:
        lines.append(f"\n## {kpi['name']} (baseline {kpi['baseline']}, target {kpi['target']})")
        for p in kpi["proxies"]:
            value, lo, hi = _measure(p, scored, trace, cost)
            gate = _gate(p, value, lo)
            lines.append(f"  - [{p['class']}] {p['name']}: "
                         f"{value:.1%}  (CI lo={lo:.1%})  "
                         f"gate={p['threshold']}  {'PASS' if gate else 'FAIL'}")
        for g in kpi["guardrails"]:
            value = _measure_scalar(g, scored, trace, cost)
            ok = _guardrail_ok(g, value)
            lines.append(f"  - [guardrail] {g['name']}: {value}  "
                         f"absolute={g['absolute']}  {'PASS' if ok else 'FAIL'}")
    return "\n".join(lines)
```

This is what the business reviewer reads. The table above the fold
answers: *is this release on-track for its KPI?*

### 2.7 Validating a proxy — the pre-gate requirement

A proxy is a hypothesis until it is validated against the real KPI on a
holdout slice. The validation runs **once** per pilot (and again on any
major retrieval/model change):

```python
# eval/validate_proxy.py (sketch)
"""Correlate proxy outputs on the gold set with KPI outcomes on a
holdout slice of real traffic. `kpi_slice` is a list of real
transactions with observed KPI outcomes; `proxy_fn` scores the same
transactions offline."""

import statistics


def validate_proxy(proxy_fn, kpi_slice):
    pairs = [(proxy_fn(t), t["kpi_outcome"]) for t in kpi_slice]
    # Spearman rank correlation is robust to non-linearity.
    rs = _spearman(pairs)
    return {"spearman": rs,
            "accept_as_leading": abs(rs) >= 0.5,
            "accept_as_lagging": 0.3 <= abs(rs) < 0.5,
            "reject": abs(rs) < 0.3}


def _spearman(pairs):
    xs, ys = zip(*pairs)
    rx = _ranks(xs)
    ry = _ranks(ys)
    mx, my = statistics.mean(rx), statistics.mean(ry)
    num = sum((a - mx) * (b - my) for a, b in zip(rx, ry))
    den = (sum((a - mx) ** 2 for a in rx) *
           sum((b - my) ** 2 for b in ry)) ** 0.5
    return num / den if den else 0.0


def _ranks(xs):
    # Average ranks for ties: a constant-valued proxy must not score as
    # perfectly correlated with the KPI.
    s = sorted(((v, i) for i, v in enumerate(xs)), key=lambda p: p[0])
    r = [0.0] * len(xs)
    k = 0
    while k < len(s):
        j = k
        while j + 1 < len(s) and s[j + 1][0] == s[k][0]:
            j += 1
        avg = (k + j) / 2 + 1  # mean of 1-indexed ranks k+1..j+1
        for m in range(k, j + 1):
            r[s[m][1]] = avg
        k = j + 1
    return r
```

Rules:

- Validate against a slice of **real** KPI outcomes (observed queue
  corrections for U-01, reviewer accept/reject for U-02, SRE mitigation
  outcomes for U-03). Synthetic KPI labels do not count.
- `|ρ| ≥ 0.5`: promote to leading proxy.
- `0.3 ≤ |ρ| < 0.5`: use as lagging proxy, not a gate.
- `|ρ| < 0.3`: do not use. Document why the proxy failed.
- Record every validation run in `proxy-validation.md` with the slice
  date range, size, and ρ. A proxy drops back to "unvalidated" after 90
  days — re-validate.

### 2.8 Where LLM-as-judge fits (and where it does not)

LLM-as-judge belongs on the **groundedness** and **answer-completeness**
metrics where deterministic lexical checks are too strict. Rules:

- Judge calls are **bounded**: max one judge call per gold item, cached
  by `(item_id, pipeline_rev, judge_model_rev)`.
- Judge prompts and rubric are version-controlled; bumping the judge
  bumps the cache key.
- Judge scores are reported with their own IRR (judge vs human sample
  of 30 items, κ ≥ 0.6) before they can gate anything.
- The deterministic checks stay the primary signal; the judge is
  subordinate. If the judge disagrees with the deterministic check, the
  deterministic check wins by policy.
- Full detail is deferred to ex-04 §2.3 (online judge-as-LLM); the same
  judge contract applies offline.

### 2.9 Report-generation cadence

| Trigger | Report | Who reads | What changes |
|---|---|---|---|
| Every PR touching prompts, retrieval, or tools | Offline eval + KPI report | Reviewer, author | PR gate (ex-03) |
| Nightly on `main` | Same, with trend | FDE on-call | Dashboard tile |
| Weekly | KPI report with online tie-back | Customer sponsor | Pilot status update |
| Proxy-validation refresh (quarterly) | `proxy-validation.md` | FDE + customer analytics | Which proxies gate |

## 3. Validation steps

1. **One KPI per use case is written and attributed.** The row says who
   named it (name + title). No orphaned KPIs.
2. **Current baseline is from the customer, not a guess.** Baseline
   comes with a source (ticketing export, audit log, SRE postmortem
   data). Date-stamped.
3. **Every KPI has ≥2 proxies, labeled leading/lagging/orthogonal.** No
   mapping has proxies with undeclared class.
4. **Guardrails are absolute.** No pass-rate averaging on any guardrail
   row.
5. **Thresholds are written against `lo`, not point.** Gate strings
   like `lo ≥ 92%` not `point ≥ 92%`.
6. **Proxy-validation ρ is recorded** per promoted leading proxy, with
   slice date range and size. Unvalidated proxies are not marked
   leading.
7. **Judge usage is bounded and version-controlled.** Judge prompt rev,
   model rev, and κ-against-human all committed.
8. **Report renders in a form a non-technical reviewer can read.** The
   top of `report_kpi.py` output answers *is this release on-track?*
   in the first screen.
9. **Hand-offs are named.** Each KPI row names its online tie-back
   (ex-04) and its exit condition (ex-05).
10. **The design document names a review cadence** and the trigger for
    re-validating proxies.

## 4. Rubric / review checklist

Score 0–2 per dimension. 16/24 passes before this design is used to
set release thresholds.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| KPI per use case | One shared KPI | Three but one is generic | Three KPIs named by business owners |
| Baseline provenance | Guess | Internal estimate | Customer-reported with date and source |
| Proxy class labeling | Flat list | Some labeled | Every proxy labeled leading / lagging / orthogonal |
| Guardrails are absolute | Averaged | Mixed | All guardrails absolute, any breach blocks |
| Thresholds on CI lo | On point | Mixed | All thresholds on `lo` |
| Proxy validation evidence | None | Casual | Spearman ρ on real-KPI slice, rules for promote/demote |
| LLM-judge discipline | Freewheeling | Prompt committed | Prompt rev + κ-vs-human + cache + subordinate-to-deterministic rule |
| Report readability | Metrics-first | Mixed | KPI-first, one-screen answer |
| Hand-off to ex-03/04/05 | Not named | One | All three named with specific artifacts |
| Cadence for re-validation | Missing | Mentioned | Trigger + 90-day stale rule documented |
| Guardrail coverage (safety/privacy/cost) | One axis | Two | All three axes covered per use case |
| Metric-catalogue hygiene | Many undefined | Some defined | Every metric has a shape and a backing check |

## 5. Common mistakes

- **Shipping metrics without a KPI.** The business audience cannot act
  on "F1 improved 2 points."
- **Picking a KPI the customer did not name.** Deflection rate is a
  great KPI unless the customer's success criterion is cycle time; in
  that case deflection is a distraction.
- **Treating all proxies as leading.** A high-correlation proxy still
  needs to be *predictive* (temporally leading), not just correlated.
  Validate.
- **Averaging guardrails.** A 99.5% privacy-safe rate is a breach
  problem, not a quality problem. Any failure fails the release.
- **Point-estimate thresholds.** The release passes or fails on the
  randomness of 25 S5 items. Use the `lo` bound (ex-01 §2.8).
- **Unbounded LLM judges.** Judge drift across model versions gets
  baked into gate behavior; prompt + model are locked and cached.
- **Judge that overrides deterministic checks.** The deterministic
  check is the primary signal by policy — if the judge disagrees,
  deterministic wins.
- **Proxy validated against another proxy.** "Groundedness correlates
  with citation recall" — true and useless. Validate against the real
  KPI.
- **Mapping that never gets re-validated.** The retrieval stack
  changes; last quarter's proxy correlation is history.
- **Confusing cost per answer with cost per task.** Users retry; the
  customer's bill is on tasks, not answers.
- **Not tying offline signal to online signal.** Without ex-04 tie-back,
  the pilot cannot tell when the proxy is lying.

## 6. References

- **NIST AI Risk Management Framework** — Map (identify context, roles,
  intended uses) scopes the KPI selection; Measure (metrics, test
  sets, assessments) backs the proxy choice and validation; Manage
  supports the cadence. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — motivates the privacy
  guardrails (data leakage shape) and the prompt-injection resistance
  metric. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — motivates guardrail choices (output manipulation
  via retrieved content, access-scope violations) on U-02 and U-03.
  <https://atlas.mitre.org/>
- Companion exercises in this module: ex-01 (gold set + CI arithmetic),
  ex-03 (how the gates in §2.5 wire into CI/CD), ex-04 (the online
  tie-back for each KPI row), ex-05 (the exit-eval that promotes
  pilot → production using this mapping).
- Related solutions in prior modules: mod-104 ex-04 (SLO envelope that
  informs the cost/latency guardrails), mod-105 ex-02/03/04 (the
  per-persona, PII, and freshness checks referenced in metrics),
  mod-106 ex-03 (HITL adherence metric for U-03).

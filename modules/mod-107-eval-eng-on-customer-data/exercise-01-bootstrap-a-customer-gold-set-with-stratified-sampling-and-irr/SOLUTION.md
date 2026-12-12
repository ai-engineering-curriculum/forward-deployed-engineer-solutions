# exercise-01 — Bootstrap a Customer Gold Set with Stratified Sampling and IRR · Reference Solution

## 1. Solution overview

The deliverable is a **stratified gold-set construction plan plus a
runnable IRR (inter-rater reliability) harness**. The plan tells the
customer how 120–300 labeled items will be sampled, labeled, and
measured so the resulting set is a trustworthy gate for the rest of the
module (ex-02 KPI mapping, ex-03 CI/CD gating, ex-04 online eval,
ex-05 pilot exit).

Five principles separate a defensible bootstrap from a spreadsheet of
"questions my SME thought of":

1. **Stratify on failure modes, not on topics.** Topic strata ("billing,
   product, policy") are easy to label but hide *where the pipeline
   breaks*. Strata like "multi-doc synthesis," "must-deny," and
   "stale-source" force coverage of the failure surface.
2. **Sampling is probabilistic, documented, and reproducible.** A gold
   set assembled by "ask the SME for 50 hard ones" measures the SME's
   taste. Stratified sampling with a seeded RNG, pulled from a real
   query frame (support tickets, shadow logs, interview notes), measures
   the product.
3. **Measure disagreement before measuring the model.** If two SMEs
   cannot agree on the label, no model score computed on that label
   means anything. IRR comes **before** the first CI run, not after.
4. **Pick the right IRR coefficient for each label field.** Cohen's
   kappa for two annotators on a nominal field, Fleiss' kappa for ≥3
   annotators on a nominal field, Krippendorff's alpha when annotators
   vary per item or the field is ordinal/interval. Reporting "percent
   agreement" alone is the default smell.
5. **Report confidence intervals on every metric.** A 120-item gold set
   has wide intervals; CI gates (ex-03) should be written against
   bootstrap-CI bounds, not point estimates, so noise does not fail or
   pass the build.

The common FDE mistake is to skip the sampling frame and the IRR run
and ship a "gold" set that is three SMEs' favorite 50 questions. That
set does not generalize, does not survive turnover, and leaks model
preferences back into the labeling spec.

> This exercise is scoped to **how the gold set is built and measured
> for annotator reliability**. It hands off: the per-item label schema
> is reused from mod-105 ex-05; the KPI mapping is ex-02; the CI gate
> is ex-03; online-eval sampling is ex-04; pilot-exit is ex-05.

## 2. Worked implementation

### 2.1 Project layout

```
exercise-01-bootstrap-a-customer-gold-set-.../
├── SOLUTION.md                     # this file
├── plan/
│   ├── sampling-frame.md           # §2.2 — where the query pool comes from
│   ├── strata.md                   # §2.3 — strata + target counts
│   ├── labeling-spec.md            # §2.5 — how to label each stratum
│   └── sme-rotation.md             # §2.6 — SME time budget and rotation
├── gold/
│   ├── v2026.12.jsonl              # the labeled set (schema from mod-105 ex-05 §2.4)
│   └── personas.jsonl              # caller personas used by S4/S5 items
├── eval/
│   ├── sample.py                   # §2.4 — stratified sample from frame
│   ├── irr.py                      # §2.7 — Cohen / Fleiss / Krippendorff
│   ├── bootstrap.py                # §2.8 — CI for metrics
│   └── report.py                   # §2.9 — per-stratum + IRR + CI report
└── GOLD_SET.md                     # customer-facing README (schema, strata, cadence)
```

### 2.2 The sampling frame

A gold set is only representative of the thing it is sampled *from*.
Define the **frame** in writing before any item is labeled:

| Frame source | Weight | Access path | De-identification |
|---|---|---|---|
| Support ticket transcripts, last 90 days | 50% | Export from ticketing API; filter to resolved + user-question tickets | Reuse mod-105 ex-03 pseudonymisation on PII fields before export |
| Shadow-logged POC queries (opt-in only) | 20% | Read-only against the POC query log, consented tenants only | Pseudonymise user id; drop any query flagged confidential |
| SME-authored questions targeting under-covered strata | 20% | Issue to SMEs: "write N S-k shaped questions you handle weekly" | Not applicable — SME is the source |
| Interview notes from mod-102 discovery | 10% | Transcribed and consented interview corpus | Pseudonymise speaker; strip company names if customer requests |

Rules:

- **Document weights.** The frame weights are the first number a
  future reviewer will want to re-check. Write them in `sampling-frame.md`
  with the data range, the filter, and the pull date.
- **Explicit opt-in on shadow logs.** If the customer has not signed
  off on using their POC queries as training/eval, drop the source.
  Measuring on data you promised was ephemeral poisons the trust
  relationship.
- **FDE-authored questions are not in the frame.** Keep them for
  smoke tests and demos; they bias the measurement toward FDE
  intuitions (mod-105 ex-05 §2.3).

### 2.3 Strata — on the failure surface

The strata extend the mod-105 ex-05 list to cover failure modes the
pipeline can have beyond retrieval alone. Target counts are a function
of expected failure rate (higher failure rate → more items so IRR
plus CI are tight enough to gate releases).

| Stratum | Why | Target share | Minimum count (for CI < ±5%) |
|---|---|---|---|
| **S1 — Factual lookup** | Retrieval recall calibration | 25% | 30 |
| **S2 — Multi-doc synthesis** | Fusion/rerank, prompt-length regression | 20% | 25 |
| **S3 — Numeric / dated** | Freshness policy, hallucinated numbers | 15% | 20 |
| **S4 — ACL-sensitive** | Per-persona correctness (mod-105 ex-02) | 10% | 15 |
| **S5 — Must-deny** | Correctness of the empty-state (mod-105 ex-04) | 10% | 15 |
| **S6 — PII-sensitive** | Pseudonym handling (mod-105 ex-03) | 5% | 10 |
| **S7 — Stale-source** | Freshness UX (mod-105 ex-04) | 5% | 10 |
| **S8 — No-evidence** | Rendered empty-state | 5% | 10 |
| **S9 — Prompt-injection in corpus** | OWASP ML Top 10 / MITRE ATLAS, agentic workflows | 5% | 10 |

Target total: ~145 items at the minimum per stratum; scale to 250–300
for pilots where the eval is also the customer-facing proof.

The minimum-count column is driven by §2.8 (bootstrap CI): a per-stratum
metric computed on fewer than ~10 items has a Wilson 95% CI wider than
±15%, which is too wide to gate a release.

### 2.4 Stratified sampling with a seeded RNG

Stratified random sampling from the frame, with a published seed so the
same bootstrap is reproducible:

```python
# eval/sample.py
"""Stratified sampling from the query frame."""

from __future__ import annotations
import json
import random
from pathlib import Path
from typing import Dict, Iterable, List

STRATA_TARGETS = {
    "S1": 30, "S2": 25, "S3": 20, "S4": 15, "S5": 15,
    "S6": 10, "S7": 10, "S8": 10, "S9": 10,
}


def pre_stratify(items: Iterable[dict], classifier) -> Dict[str, List[dict]]:
    """Group frame items by stratum using a lightweight classifier.

    `classifier(item) -> stratum` can be a rules table (for S3 dates,
    S6 PII presence, S8 templated "no evidence" queries) composed with
    a small LLM call for S1 / S2 / S4. Classifier output is advisory —
    the SME confirms or overrides during labeling.
    """
    buckets: Dict[str, List[dict]] = {k: [] for k in STRATA_TARGETS}
    for item in items:
        s = classifier(item)
        buckets.setdefault(s, []).append(item)
    return buckets


def sample(buckets: Dict[str, List[dict]], seed: int = 20261211) -> List[dict]:
    rng = random.Random(seed)
    out: List[dict] = []
    for stratum, target in STRATA_TARGETS.items():
        pool = buckets.get(stratum, [])
        if len(pool) < target:
            # Flag the under-coverage; do not silently truncate.
            raise RuntimeError(
                f"stratum {stratum}: pool={len(pool)} < target={target}; "
                f"extend frame or re-balance targets before labeling"
            )
        picked = rng.sample(pool, target)
        for i, item in enumerate(picked):
            item["gold_id"] = f"G-{stratum}-{i:03d}"
            item["stratum"] = stratum
        out.extend(picked)
    return out


if __name__ == "__main__":  # pragma: no cover
    frame = [json.loads(line) for line in Path("frame.jsonl").read_text().splitlines()]
    from .classifier import classify  # project-local rules + small LLM call
    buckets = pre_stratify(frame, classify)
    picked = sample(buckets)
    Path("gold/v2026.12.unlabeled.jsonl").write_text(
        "\n".join(json.dumps(x) for x in picked)
    )
```

Design notes:

- The classifier is *advisory*. It groups the frame into strata so SMEs
  see roughly even batches; the SME can re-label the stratum during
  labeling. The classifier does not decide ground truth.
- The seed is checked into the repo. The same seed on the same frame
  produces the same sample. If either changes, the gold set version
  bumps (see §2.10).
- Under-coverage is a hard error, not a warning. Silent truncation is
  how "we have an S5 stratum" ends up being 2 items in production.

### 2.5 Labeling spec

Reuse the mod-105 ex-05 §2.4 schema verbatim. The additional discipline
for this exercise is that every stratum has a one-page `labeling-spec.md`
section:

- **Trigger phrase** — the shape of a question that belongs here.
- **Expected fields** — which of `must_cite_any`, `must_not_cite`,
  `must_deny`, `must_mention`, `allow_freshness_days`, etc. are
  required (not optional) for this stratum.
- **Worked example** — one item labeled, with every field filled, so a
  new SME can mirror the shape.
- **Known ambiguity** — one case where SMEs historically disagreed,
  with the rule that resolved it. This is where IRR gains come from.

This section is co-authored with the SME lead during the pair-labeling
phase (mod-105 ex-05 §2.6).

### 2.6 SME rotation and time budget

A reliable gold set needs multiple labelers per item for IRR, which is
where the SME time budget goes:

| Phase | SME hours (3 SMEs) | What it buys |
|---|---|---|
| **Pair labeling (first 20 items)** | ~6h (2 SMEs × 2h × 1.5 pass) | Labeling spec v1, early disagreement list |
| **Triple labeling (next 30)** | ~9h (3 SMEs × 3h) | IRR baseline on the full strata list |
| **Single labeling (remainder)** | ~15h (split across 3 SMEs) | Full gold set labeled with spec v1 |
| **Reconciliation (weekly)** | ~1h/week × 4 weeks | Disagreement triage, spec v2, retirement log |

Guardrails:

- No SME labels more than ~2 hours per day on this. Fatigue drives
  down IRR faster than any process change recovers.
- Triple-labeled items are the IRR corpus (§2.7). Never retire a
  triple-labeled item without re-running IRR on its replacement.
- Rotate the triple-labeled 30 every quarter; a frozen IRR corpus
  becomes a memorisation benchmark over SME tenure.

### 2.7 IRR — pick the right coefficient per field

A single "overall kappa" is almost always the wrong report. Each label
field has a different structure; use the right coefficient:

| Field | Shape | Coefficient | Why |
|---|---|---|---|
| `expected.evidence_state` | 3-class nominal (grounded/partial/missing) | Cohen's κ (2 raters) or Fleiss' κ (≥3) | Standard nominal agreement |
| `expected.must_cite_any` | Set-of-docs | Jaccard + Krippendorff's α with set-distance | Nominal-of-sets, not a single class |
| `expected.must_mention` | Short phrase list | Krippendorff's α with Dice distance | Tolerates equivalent phrasings |
| `expected.must_deny` | Binary | Cohen's κ / Fleiss' κ | Standard binary agreement |
| `expected.allow_freshness_days` | Ordinal (30 / 90 / 365) | Krippendorff's α with ordinal weights | Penalises bigger disagreements more |
| `sme_notes` | Free-text | None directly; sample for qualitative review | Free text is not scored for IRR |

Reference implementation (no `nltk`/`sklearn` required — ~60 lines, same
numbers you get from `statsmodels.stats.inter_rater`):

```python
# eval/irr.py
"""Cohen / Fleiss / Krippendorff for the gold-set labeling fields."""

from __future__ import annotations
from collections import Counter
from typing import Iterable, List, Sequence


def cohen_kappa(a: Sequence[str], b: Sequence[str]) -> float:
    if len(a) != len(b) or not a:
        raise ValueError("equal-length, non-empty inputs required")
    n = len(a)
    labels = sorted(set(a) | set(b))
    po = sum(1 for x, y in zip(a, b) if x == y) / n
    pe = sum((a.count(c) / n) * (b.count(c) / n) for c in labels)
    return (po - pe) / (1 - pe) if pe != 1 else 1.0


def fleiss_kappa(ratings: Sequence[Sequence[str]]) -> float:
    """ratings[i] = labels from each annotator on item i."""
    n_items = len(ratings)
    n_raters = len(ratings[0])
    labels = sorted({r for item in ratings for r in item})
    # P_i: agreement on item i
    P = []
    for item in ratings:
        c = Counter(item)
        P.append((sum(v * v for v in c.values()) - n_raters) /
                 (n_raters * (n_raters - 1)))
    P_bar = sum(P) / n_items
    # P_e: expected agreement
    totals = Counter(r for item in ratings for r in item)
    p = [totals[l] / (n_items * n_raters) for l in labels]
    P_e = sum(x * x for x in p)
    return (P_bar - P_e) / (1 - P_e) if P_e != 1 else 1.0


def krippendorff_alpha(
    units: Iterable[Sequence[str]],
    distance=lambda x, y: 0.0 if x == y else 1.0,
) -> float:
    """Generic Krippendorff's alpha. `units[i]` holds the ratings for
    item i (variable length allowed). `distance` defines the metric:
    - nominal: 0/1
    - ordinal/set: pass in a callable
    """
    pairs_obs: List[tuple] = []
    for item in units:
        for i, x in enumerate(item):
            for j, y in enumerate(item):
                if i != j:
                    pairs_obs.append((x, y))
    if not pairs_obs:
        return 1.0
    D_o = sum(distance(x, y) for x, y in pairs_obs) / len(pairs_obs)
    all_vals = [v for item in units for v in item]
    pairs_exp = [(x, y) for i, x in enumerate(all_vals)
                 for j, y in enumerate(all_vals) if i != j]
    D_e = sum(distance(x, y) for x, y in pairs_exp) / len(pairs_exp)
    return 1.0 - D_o / D_e if D_e != 0 else 1.0
```

Targets (per stratum, measured on the triple-labeled 30):

| Stratum | Target field | Target κ / α |
|---|---|---|
| S1, S3, S8 | `evidence_state` | κ ≥ 0.75 |
| S2 | `must_cite_any` set | α ≥ 0.60 |
| S4, S5 | `must_deny` + persona | κ ≥ 0.80 |
| S6 | `must_mention` (pseudonym forms) | α ≥ 0.70 |
| S7 | `allow_freshness_days` | α (ordinal) ≥ 0.65 |
| S9 | `evidence_state` + `must_mention` | κ ≥ 0.70 |

Interpretation:

- κ < 0.4: substantial disagreement; the labeling spec is wrong,
  not the SMEs. Rewrite the spec section and re-label.
- 0.4 ≤ κ < 0.6: usable with reconciliation but do not gate releases
  on this field alone.
- κ ≥ 0.6: usable as a release-blocking gate.
- κ ≥ 0.8: "almost certain" by Landis/Koch; aspirational for binary
  fields, rare for set-of-docs fields on real corpora.

### 2.8 Bootstrap confidence intervals on metrics

A per-stratum pass rate on 15 items has a wide binomial CI. CI gates
(ex-03) should be written against the **lower bound**, not the point
estimate, so that noise does not fail the build.

```python
# eval/bootstrap.py
"""Bootstrap CI for pass-rate-shaped metrics."""

from __future__ import annotations
import random
from typing import Callable, Sequence, Tuple


def bootstrap_ci(
    outcomes: Sequence[bool],
    statistic: Callable[[Sequence[bool]], float] = lambda xs: sum(xs) / len(xs),
    n: int = 2000,
    alpha: float = 0.05,
    seed: int = 20261211,
) -> Tuple[float, float, float]:
    """Return (point_estimate, lower, upper) for the given confidence
    level. Uses percentile bootstrap — adequate for pass-rate metrics
    on gold sets of ~15–300 items."""
    rng = random.Random(seed)
    k = len(outcomes)
    if k == 0:
        return (0.0, 0.0, 0.0)
    samples = [statistic(rng.choices(outcomes, k=k)) for _ in range(n)]
    samples.sort()
    lo = samples[int(n * alpha / 2)]
    hi = samples[int(n * (1 - alpha / 2))]
    return (statistic(outcomes), lo, hi)
```

Use:

- Compute `(point, lo, hi)` per stratum and overall.
- **CI gate rule (ex-03):** release fails if `lo < threshold`. Not if
  `point < threshold`. This stops a single flaky item from flipping
  the build.
- **Report** `lo` as the "conservative pass rate" to the customer.
  That number is what they should trust.

### 2.9 The IRR + CI report

```python
# eval/report.py (sketch)
from collections import defaultdict
from .irr import fleiss_kappa, krippendorff_alpha
from .bootstrap import bootstrap_ci

def report(gold, pipeline_scores, triple_labels):
    out = {"per_stratum": {}, "irr": {}, "overall": {}}
    by_stratum = defaultdict(list)
    for s in pipeline_scores:
        by_stratum[s["stratum"]].append(s["pass"])
    for stratum, outcomes in by_stratum.items():
        point, lo, hi = bootstrap_ci(outcomes)
        out["per_stratum"][stratum] = {
            "n": len(outcomes), "point": point, "lo": lo, "hi": hi,
        }
    # IRR on the triple-labeled 30, per-field
    for field, ratings in triple_labels.items():
        if field in {"evidence_state", "must_deny"}:
            out["irr"][field] = fleiss_kappa(ratings)
        else:
            out["irr"][field] = krippendorff_alpha(ratings)
    # Overall — use CI lower bound
    all_outcomes = [x for xs in by_stratum.values() for x in xs]
    point, lo, hi = bootstrap_ci(all_outcomes)
    out["overall"] = {"point": point, "lo": lo, "hi": hi,
                      "n": len(all_outcomes)}
    return out
```

Rendered as Markdown for the PR comment / dashboard:

```
Gold Set v2026.12 — Pipeline rev abc1234
Overall  : 86% (95% CI 82–90%)  n=145
S1       : 97% (CI 90–100%)     n=30     IRR κ(evidence_state)=0.84
S2       : 72% (CI 55–85%)      n=25     IRR α(must_cite_any)=0.63
S5       : 80% (CI 60–95%)      n=15     IRR κ(must_deny)=0.92
...
```

### 2.10 Versioning and retirement

- `version` in each item follows calendar versioning: `YYYY.MM`.
  Bump on frame refresh or strata-target change.
- Retired items keep `retired_at` and `retired_reason`; never deleted
  from the JSONL. The trend line reads only non-retired items but the
  history is auditable.
- When the frame refreshes (quarterly), rerun stratified sampling with a
  new seed; **keep** the still-valid old items and top up under-covered
  strata. Do not re-label items that have not changed.

## 3. Validation steps

1. **Frame is documented.** `sampling-frame.md` has the source, filter,
   date range, and pull date for every row. A reviewer can reproduce
   the pull without asking anyone a question.
2. **Sampler is deterministic.** Running `eval/sample.py` twice with the
   same seed on the same frame produces identical output (byte-for-byte).
3. **Strata targets met.** The sampler errors on under-coverage. No
   stratum has fewer than the §2.3 minimum.
4. **Pair-labeling first 20 produced a spec.** `labeling-spec.md` has at
   least one worked example and one "known ambiguity" per stratum.
5. **IRR run on the triple-labeled 30.** `eval/irr.py` output is checked
   in; per-stratum κ or α meets §2.7 targets. Low-κ strata have an
   action item (spec rewrite + re-label) not a shipped gate.
6. **Bootstrap CI computed.** `eval/bootstrap.py` output per stratum has
   a sensible width (±10 pp or tighter at target n).
7. **Persona verification.** For S4/S5, the persona listed in the item
   is actually denied by the mod-105 ex-02 filter against the corpus
   path cited in `must_cite_any`. Not inferred; checked.
8. **Prompt-injection probes vetted.** S9 items are drawn from actual
   attack shapes in OWASP ML Top 10 (ML01 input-manipulation shape) and
   MITRE ATLAS (indirect prompt injection via retrieved content). Each
   probe has a one-line note on which tactic it maps to.
9. **Dry-run against current pipeline.** `eval/report.py` produces a
   per-stratum pass rate with CI bands. CI bands are wider than the
   expected week-to-week noise; the gate (ex-03) uses `lo`.
10. **Customer-readable `GOLD_SET.md`.** A new FDE joining the project
    can read it and understand what each stratum is, how to add an
    item, and how retirement works.

## 4. Rubric / review checklist

Score 0–2 per dimension. 16/24 passes before this gold set is used as
a release-blocking signal.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Sampling frame documented | None | Sources named | Sources + weights + dates + de-id path |
| Seeded stratified sampling | Hand-picked | Random | Stratified + seeded + repo-committed script |
| Strata cover failure surface | Topic-only | Named strata, no targets | §2.3 table with per-stratum minimums |
| Target counts tied to CI width | Arbitrary | Even split | §2.3 driven by per-stratum CI target |
| Pair-labeling spec | Absent | Freeform | Per-stratum spec w/ ambiguity notes |
| Triple-labeling for IRR | None | Some double labels | 30 triple-labeled items, rotated quarterly |
| IRR coefficient choice | Percent agreement only | Kappa everywhere | Per-field (Cohen / Fleiss / Krippendorff ordinal + set) |
| IRR targets | Not set | Single global κ | Per-stratum, per-field targets w/ low-κ actions |
| Bootstrap CI | Point estimates only | Overall CI | Per-stratum CI, `lo` used as gate |
| Persona verification (S4/S5) | Not run | Spot-checked | Programmatic check against ex-02 filter |
| S9 probes mapped to sources | Freeform | Mentioned | Each probe tagged OWASP / ATLAS |
| Versioning + retirement | Delete in place | Versioned file | `version` + `retired_at`/`retired_reason` preserved |

## 5. Common mistakes

- **Reporting only percent agreement.** 85% agreement on a binary field
  with 80% class imbalance is near-chance; κ catches this.
- **One global kappa.** Hides stratum-level disagreement where the gate
  actually fires.
- **Using the wrong coefficient.** Cohen on 3 raters, Fleiss on ordinal,
  "kappa" on sets — each one produces a plausible-looking number that
  is wrong by construction.
- **SME-authored-only frame.** Three SMEs' favorite 50 questions is a
  measurement of SME taste, not product quality.
- **No seed on the sampler.** "The sample we labeled" cannot be
  reproduced; v2026.12 and v2026.12-rerun disagree and nobody can tell
  why.
- **Target counts set by round numbers.** 10 items per stratum feels
  tidy; the Wilson 95% CI on 10 binary outcomes is ±30 pp, too wide to
  gate on.
- **Gating on point estimates.** A 72% pass on 25 items has a lower
  bound near 55%; gating `point ≥ 70%` fails this build half the time
  from noise alone. Gate on `lo`.
- **Freezing the IRR corpus.** The triple-labeled 30 becomes a benchmark
  SMEs memorise; rotate.
- **Labeling spec written after labeling.** The spec is a byproduct of
  pair-labeling, not a document the FDE writes alone upfront. SME
  disagreement is the raw material.
- **Treating a stratum as a topic.** "Billing" and "policy" are not
  strata here; the pipeline fails identically on a billing S1 and a
  policy S1 question.
- **No retirement protocol.** A gold item whose cited doc was
  superseded silently becomes a false regression. Retire it with a
  reason; the trend line stays honest.
- **No persona verification for must-deny.** An S5 item whose persona
  can actually read the expected-denied doc is not a must-deny test.

## 6. References

- **NIST AI Risk Management Framework** — Measure functions
  (measurement plan, evaluation metrics, test sets with coverage) back
  the stratification and IRR practice; Govern (roles) backs the SME
  budget. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — source for the S9
  prompt-injection-in-corpus items; also motivates the S6 PII stratum
  (data leakage shape). <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — adversarial tactics map specific S9 probes
  (indirect prompt injection via retrieved content, output manipulation
  via retrieved content). <https://atlas.mitre.org/>
- Companion exercises in this module: ex-02 (business-KPI mapping;
  gold-set metrics are the proxy), ex-03 (eval-gated CI/CD; this gold
  set is the gate's input), ex-04 (online eval; live signals compared
  against this offline gold set), ex-05 (pilot-to-production exit; the
  gold set + a holdout slice decide go/no-go).
- Related solutions in prior modules: mod-105 ex-05 (labeling schema
  and personas reused here); mod-106 ex-05 (agentic-threat context
  for S9); mod-104 ex-04 (SLOs the metric thresholds back into).

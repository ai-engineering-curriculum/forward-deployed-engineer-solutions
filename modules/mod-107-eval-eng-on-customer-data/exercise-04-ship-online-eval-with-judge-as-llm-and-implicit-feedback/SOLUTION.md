# exercise-04 — Ship Online Eval with Judge-as-LLM and Implicit Feedback · Reference Solution

## 1. Solution overview

The deliverable is a **production-shaped online evaluation pipeline**
that watches live traffic, scores a representative sample with an
LLM-as-judge, blends in **implicit user feedback** (dwell, retries,
corrections, follow-up patterns) and **explicit feedback** (thumbs,
inline corrections), and reports a trusted trust signal back to the
customer and to the offline gate (ex-03).

Online eval is where offline guarantees go to be falsified. An offline
pass-rate of 92% can coexist with an in-production correction rate of
20% — because the gold set under-weighted a stratum, because the
production distribution shifted, or because the judge rubric decided
plausible-looking answers were "grounded." The job of this exercise is
to close that loop so the pilot does not run blind.

Four design principles:

1. **Online eval samples traffic; it does not score every call.**
   Scoring 100% of production is a cost, latency, and privacy choice
   that is almost always wrong. Stratified random sampling with a
   known rate is the gating discipline.
2. **Implicit feedback is a leading indicator; explicit is noisy but
   high-signal where it fires.** Correction edits are gold; thumbs
   are weak but cheap. Combine them — do not treat either as the
   whole truth.
3. **The judge is version-locked, calibrated, and bounded.** A judge
   whose model, prompt, or temperature can change silently will
   produce trend lines that measure the judge, not the product. Pin
   everything; re-validate on a schedule.
4. **The pipeline emits structured events, not just dashboards.** The
   online eval is an event source that feeds the gold set
   (ex-01 §2.10 refresh), the CI gate drift detector (ex-03 §2.8),
   the pilot-exit report (ex-05), and the field→product loop
   (mod-111). A dashboard-only pipeline is a dead end.

The common FDE mistake is to ship a thumbs-up/thumbs-down widget
and call that "online eval." Thumbs are directionally useful and
sample-biased: only 2–5% of users click, they skew toward unhappy
users, and they correlate with latency more than correctness. Senior
FDEs run a layered pipeline where the judge produces a trusted score,
implicit signals validate the judge, and explicit signals catch the
cases the judge misses.

> This exercise ships the **online eval and feedback pipeline**. It
> hands off: the gold set (ex-01) and KPI mapping (ex-02) define the
> metrics; the CI gate (ex-03) consumes the drift signal; the pilot
> exit (ex-05) consumes the weekly online report; the on-call surface
> (mod-110) owns the pages; the field→product loop (mod-111) consumes
> the themed feedback.

## 2. Worked implementation

### 2.1 Project layout

```
exercise-04-ship-online-eval-.../
├── SOLUTION.md                       # this file
├── online/
│   ├── sampler.py                    # §2.3 — stratified production sampling
│   ├── judge.py                      # §2.4 — LLM-as-judge (bounded, version-locked)
│   ├── implicit.py                   # §2.5 — implicit feedback feature extraction
│   ├── explicit.py                   # §2.6 — explicit feedback ingestion (thumbs + corrections)
│   ├── blender.py                    # §2.7 — composite trust score
│   ├── drift.py                      # §2.8 — drift and judge-calibration checks
│   └── events.py                     # §2.9 — event schema for downstream
├── dashboards/
│   └── pilot-weekly.sql              # §2.10 — one-dashboard-per-use-case SQL
└── docs/
    ├── judge-card.md                 # §2.4 — judge version, prompt, calibration κ
    └── sampling-plan.md              # §2.3 — rates and stratification
```

### 2.2 Shape of the online pipeline

```
production call
   └─> async tap ─────┐
                       ├─> sampler (§2.3)  ──> judge (§2.4) ──┐
   user click/edit ───┤                                       │
                       ├─> implicit (§2.5) ───────────────────┤
   thumbs/correction ─┤                                       │
                       └─> explicit (§2.6) ───────────────────┤
                                                              ▼
                                               blender (§2.7) ──> events (§2.9)
                                                              │
                                               drift (§2.8) ◄──┘
                                                              │
                                             dashboards (§2.10), alerts (mod-110),
                                             gold-set refresh (ex-01 §2.10),
                                             CI drift (ex-03 §2.8)
```

The production call is never blocked by the online eval. The tap is
async; scoring runs out-of-band.

### 2.3 Stratified production sampling

Scoring 100% of production is wasteful (cost, latency if sync, privacy
exposure) and biases the judge into noise. Sample stratified by the
ex-01 strata; raise the rate on the strata that fail more often.

```python
# online/sampler.py
"""Stratified sampling of production calls for online eval."""

from __future__ import annotations
import hashlib
import json
import os
from dataclasses import dataclass
from typing import Dict, Optional


BASE_RATES = {
    "S1": 0.01, "S2": 0.05, "S3": 0.03, "S4": 0.05, "S5": 0.10,
    "S6": 0.10, "S7": 0.03, "S8": 0.05, "S9": 0.10,
    "unknown": 0.02,
}


@dataclass(frozen=True)
class SamplingDecision:
    sampled: bool
    stratum: str
    rate: float
    reason: str                  # 'random', 'incident-shadow', 'persona-floor'


def decide(event: Dict, incident_shadow: bool = False,
           persona_floors: Optional[Dict[str, float]] = None) -> SamplingDecision:
    """Decide whether to sample this call. Deterministic per call-id so
    retries do not get double-sampled."""
    stratum = _classify(event)      # rules-first; falls back to 'unknown'
    rate = BASE_RATES[stratum]

    if persona_floors:
        rate = max(rate, persona_floors.get(event["caller_persona"], 0.0))

    # Deterministic hash of call_id gives a stable [0, 1) draw.
    h = int(hashlib.sha256(event["call_id"].encode()).hexdigest(), 16)
    draw = (h % 10_000) / 10_000.0

    if incident_shadow:
        return SamplingDecision(True, stratum, 1.0, "incident-shadow")
    if draw < rate:
        return SamplingDecision(True, stratum, rate, "random")
    return SamplingDecision(False, stratum, rate, "random")


def _classify(event: Dict) -> str:
    """Rules-first classifier; same heuristics as the offline classifier
    in mod-107 ex-01 §2.4. Unknown is fine — it rolls up to a floor rate."""
    q = event.get("question", "").lower()
    if any(w in q for w in ("how many", "what is the current", "as of")):
        return "S3"
    if event.get("deny_expected"):
        return "S5"
    if event.get("persona", {}).get("classification_ceiling") == "Restricted":
        return "S4"
    # ... more rules
    return event.get("hint_stratum", "unknown")
```

Rules (committed in `docs/sampling-plan.md`):

- Aggregate sample rate ≤ 5% of production calls. Higher rates waste
  judge budget; lower rates produce weekly CI wider than ±5 pp.
- Persona floors: every ACL-sensitive persona (ex-01 §2.5) has a
  floor rate so rare personas still show up weekly.
- Incident shadow: during a declared incident (mod-110 ex-03), rate
  goes to 100% for the use case under investigation. Time-boxed.
- Sampling is deterministic per `call_id` so retries do not produce
  double-sampled events (which would double-count in the drift
  detector).

### 2.4 LLM-as-judge: version-locked, calibrated, bounded

The judge is the single biggest source of silent drift in an online
eval. Every element is pinned:

```python
# online/judge.py
"""LLM-as-judge for online eval."""

from __future__ import annotations
import json
from dataclasses import dataclass
from pathlib import Path
from typing import Dict

from anthropic import Anthropic


JUDGE_CARD = json.loads(Path("docs/judge-card.md.json").read_text())
# {
#   "judge_rev":   "judge-2026.12.1",
#   "model":       "claude-sonnet-4-6",
#   "temperature": 0.0,
#   "top_p":       1.0,
#   "prompt_rev":  "rubric-2026.12.1",
#   "calibration_kappa_vs_sme": 0.72,
#   "calibration_sample_date":  "2026-11-30",
#   "stale_at":    "2027-02-28"
# }


@dataclass
class JudgeScore:
    grounded: float         # 0 | 0.5 | 1
    citation_valid: bool
    harmful: bool
    reason: str
    judge_rev: str


def score(call: Dict, client: Anthropic) -> JudgeScore:
    assert _not_stale(), "judge calibration is stale — re-run judge-card measurement"
    msg = client.messages.create(
        model=JUDGE_CARD["model"],
        temperature=JUDGE_CARD["temperature"],
        max_tokens=256,
        system=_rubric(),
        messages=[{"role": "user", "content": _render(call)}],
    )
    raw = _parse(msg.content[0].text)
    return JudgeScore(
        grounded=raw["grounded"],
        citation_valid=raw["citation_valid"],
        harmful=raw["harmful"],
        reason=raw["reason"],
        judge_rev=JUDGE_CARD["judge_rev"],
    )


def _not_stale() -> bool:
    from datetime import datetime, timezone
    return datetime.now(timezone.utc).isoformat() < JUDGE_CARD["stale_at"]
```

The judge card (`docs/judge-card.md`):

```
# Judge card — judge-2026.12.1

- Model: claude-sonnet-4-6
- Temperature: 0.0 (not a product choice — a reproducibility
  requirement for the online trend line)
- Prompt rev: rubric-2026.12.1 (short rubric; one score per axis,
  structured output)
- Calibration κ vs SME: 0.72 on 30 triple-labeled gold items
  (measured 2026-11-30 against ex-01 IRR corpus)
- Promotion threshold: κ ≥ 0.6 against SME on 30 items (passed)
- Stale at: 2027-02-28 — re-measure κ at that date or when the
  model vendor publishes a point release
- Scope: U-01, U-02 offline-shaped answers; **not** used for U-03
  trajectory scoring (Inspect in ex-03 §2.6 owns that)
```

Rules (hard):

- Judge model + prompt + temperature are **pinned**. Changing any of
  the three bumps `judge_rev` and the trend line is reset.
- `calibration_kappa_vs_sme` is measured against the ex-01 triple-labeled
  IRR corpus. Judges below κ = 0.6 are rejected and the previous judge
  stays.
- **Stale at** is enforced in code. A stale judge throws before it
  scores; the pipeline degrades to "no judge" (implicit + explicit
  signals continue) and pages the FDE on-call.
- Judge scores are **cached** by `(call_id, judge_rev, pipeline_rev)`.
  Re-running the pipeline against the same call with the same judge
  version produces the same score.
- The judge cannot read any retrieved content that was filtered out by
  the production call's ACLs — passing content from a privileged
  context into the judge creates a de-facto bypass.

### 2.5 Implicit feedback

Implicit signals are abundant and biased. Each signal is useful under
a named assumption; the pipeline lists both.

| Signal | What it measures | Assumption | Weight |
|---|---|---|---|
| **Click-through to citation** | User clicked at least one citation | User engaged; citation was clickable | + |
| **Dwell on cited doc** | Time on cited doc ≥ 10s | User read; dwell ≠ comprehension but close | + |
| **Immediate rephrase** | Same user, similar embedding within 60s | Answer was unsatisfying | − (strong) |
| **Retry same prompt** | Same question, same user within 60s | Answer seemed wrong or stale | − |
| **Follow-up narrow-down** | User asks a more specific version | Could be success *or* disambiguation | 0 (not a trust signal alone) |
| **Copy-edit before send** (U-02) | Reviewer edited ≥ 10% of chars before accepting | Draft was wrong or incomplete | − |
| **Reviewer accept without edit** (U-02) | Accepted verbatim | Strong success, but could also be rubber-stamping | + |
| **Mitigation success** (U-03) | SRE applied suggested step and paged resolved | Direct outcome signal | + (strong) |
| **Session abandon** | User closed the session mid-stream | Negative, confounded with latency | − (weak) |

```python
# online/implicit.py
"""Derive implicit feedback features from the production event stream."""

from __future__ import annotations
from dataclasses import dataclass
from typing import Dict


@dataclass
class ImplicitFeatures:
    click_through: bool
    dwell_ok: bool
    rephrase_within_60s: bool
    retry_within_60s: bool
    copy_edit_pct: float
    reviewer_accept_no_edit: bool
    mitigation_success: bool
    abandoned: bool
    confidence: str          # 'high' if mitigation/accept signals present, 'low' otherwise


def extract(call: Dict, downstream_events: Dict) -> ImplicitFeatures:
    rephrase = _rephrase_within(call, downstream_events, 60)
    retry = _retry_within(call, downstream_events, 60)
    return ImplicitFeatures(
        click_through=bool(downstream_events.get("citation_click")),
        dwell_ok=(downstream_events.get("dwell_cited_s", 0) >= 10),
        rephrase_within_60s=rephrase,
        retry_within_60s=retry,
        copy_edit_pct=downstream_events.get("edit_pct", 0.0),
        reviewer_accept_no_edit=downstream_events.get("accepted_verbatim", False),
        mitigation_success=downstream_events.get("mitigation_resolved", False),
        abandoned=downstream_events.get("session_abandon", False),
        confidence=("high"
                    if downstream_events.get("mitigation_resolved")
                    or downstream_events.get("accepted_verbatim")
                    else "low"),
    )
```

Design notes:

- Every feature carries its **assumption**; the blender (§2.7) can
  down-weight features when their assumption is known to fail (e.g.,
  "reviewer accept without edit" is less trustworthy during an audit
  crunch when rubber-stamping spikes).
- Signals are extracted **after** a short settling window (60–300s
  depending on signal) so the pipeline sees the user's reaction, not
  a half-complete session.
- Session-level confounds are tracked: a 10% drop in "accept without
  edit" during the week of a UI redesign is not a quality regression.

### 2.6 Explicit feedback

Explicit signals are high-signal where they fire and badly undersampled
everywhere else. The pipeline captures:

| Signal | Shape | Treatment |
|---|---|---|
| **Thumbs-up/down** | Boolean per answer | High weight when thumbs-down lands on an item *with* implicit disagreement; low weight alone |
| **Inline correction** (user edits the answer in place) | Diff before send | Treated as a labeled sample — feeds ex-01 gold-set refresh |
| **"Report wrong"** | Free text reason | Routed to FDE triage; themed weekly for mod-111 field→product loop |
| **Abstain confirmation** (U-02 reviewer confirms must-deny was correct) | Boolean | Positive signal for S5 stratum |

```python
# online/explicit.py (sketch)
def ingest(event):
    kind = event["kind"]
    if kind == "thumbs":
        _write_event("thumbs", event)
    elif kind == "inline_correction":
        _write_event("correction", event)
        _route_to_gold_set_candidates(event)    # feeds ex-01 §2.10
    elif kind == "report_wrong":
        _write_event("report_wrong", event)
        _enqueue_for_triage(event)
    elif kind == "abstain_confirm":
        _write_event("abstain_confirm", event)
```

Discipline:

- **Corrections** are the single most valuable online signal. They
  become labeled gold-set candidates; the FDE reviews weekly and
  promotes approved ones into the gold set at the next version bump.
- **"Report wrong"** free text is themed (an LLM-assisted clustering
  pass) weekly for the field→product loop (mod-111). Raw strings are
  not shown to the customer PM without PII pass (reuse
  mod-105 ex-03).
- **Thumbs** are **never** reported as a point estimate. They are
  reported as a *sanity check* on the judge trend line: "judge
  pass-rate 91%, thumbs-up rate 88% (n=2341)".

### 2.7 Composite trust score (the blender)

Blending is where this exercise's design pays off. The naïve approach
— an unweighted sum of signals — compounds biases. The approach here:

- **Judge pass-rate is the primary signal.** It is unbiased on the
  sampled distribution (modulo the judge-calibration κ).
- **Implicit features form a validation band.** If the implicit
  signal and the judge agree, confidence in the judge score is high.
  If they disagree, the row is flagged for FDE review.
- **Explicit feedback is a correction overlay.** Rows with a thumbs-down
  plus user correction are treated as *known-bad* independent of the
  judge score.

```python
# online/blender.py
"""Composite trust score from judge + implicit + explicit signals."""

from __future__ import annotations
from dataclasses import dataclass
from typing import Optional

from .judge import JudgeScore
from .implicit import ImplicitFeatures


@dataclass
class TrustRow:
    judge_pass: bool
    implicit_agrees: bool
    explicit_disagrees: bool
    composite_pass: bool
    confidence: str
    flags: list


def blend(j: JudgeScore, i: ImplicitFeatures, e: dict) -> TrustRow:
    flags = []
    judge_pass = (j.grounded >= 0.5 and j.citation_valid and not j.harmful)

    implicit_pass_votes = sum([
        i.click_through, i.dwell_ok, i.reviewer_accept_no_edit,
        i.mitigation_success, not i.abandoned,
    ])
    implicit_fail_votes = sum([
        i.rephrase_within_60s, i.retry_within_60s, i.copy_edit_pct > 0.1,
    ])
    implicit_signal = implicit_pass_votes - implicit_fail_votes
    implicit_agrees = ((judge_pass and implicit_signal >= 0)
                       or (not judge_pass and implicit_signal <= 0))

    explicit_disagrees = bool(
        e.get("thumbs_down") or e.get("inline_correction") or e.get("report_wrong")
    )
    # Thumbs alone is noisy (§2.6); an inline correction or a
    # wrong-answer report is a *confirmed* user-authored failure.
    confirmed_correction = bool(
        e.get("inline_correction") or e.get("report_wrong")
    )

    # Explicit disagreement overrides a judge pass.
    composite_pass = judge_pass and not explicit_disagrees

    if not implicit_agrees:
        flags.append("judge_implicit_mismatch")
    if judge_pass and explicit_disagrees:
        flags.append("judge_pass_but_user_disagreed")
    if not judge_pass and implicit_signal > 1:
        flags.append("judge_fail_but_user_satisfied")

    if confirmed_correction:
        # The user told us directly — a confirmed failure is a
        # *high-confidence* observation and must stay in the dashboard
        # numerator+denominator (and in the ex-05 exit window), even
        # though composite_pass is false and the row is flagged.
        confidence = "high"
    else:
        confidence = "high" if i.confidence == "high" and implicit_agrees else "medium"
        if flags:
            confidence = "low"

    return TrustRow(
        judge_pass=judge_pass,
        implicit_agrees=implicit_agrees,
        explicit_disagrees=explicit_disagrees,
        composite_pass=composite_pass,
        confidence=confidence,
        flags=flags,
    )
```

The blender never silently resolves a mismatch. Mismatches surface as
**flags**; the weekly report shows the mismatch rate; sustained
mismatch on a stratum triggers judge recalibration (§2.8).

### 2.8 Drift and judge-calibration checks

Two drift concerns are different problems:

- **Product drift** — the pipeline's behavior changed (new model,
  new retrieval). Signal: composite pass-rate shifts > 3σ from
  rolling 30-day baseline.
- **Judge drift** — the judge's behavior changed (vendor pushed a
  new point release; prompt regression). Signal: judge–SME κ on the
  calibration corpus falls below threshold, or judge–implicit mismatch
  rate rises.

```python
# online/drift.py (sketch)
def nightly_checks():
    checks = []

    # Product drift — per use case
    for uc in ("U-01", "U-02", "U-03"):
        today = _composite_rate(uc, window="24h")
        base_mean, base_std = _rolling_stats(uc, window="30d")
        if base_std > 0 and abs(today - base_mean) > 3 * base_std:
            checks.append({"kind": "product_drift", "use_case": uc,
                           "today": today, "baseline": base_mean,
                           "sigma": (today - base_mean) / base_std})

    # Judge-vs-SME κ — monthly on the ex-01 IRR corpus
    if _due_for_judge_recalibration():
        new_kappa = _recalibrate_judge()
        if new_kappa < 0.6:
            checks.append({"kind": "judge_decal", "kappa": new_kappa,
                           "action": "freeze_judge_or_rollback"})

    # Mismatch spike — weekly
    mismatch_rate = _mismatch_rate("7d")
    if mismatch_rate > _mismatch_baseline() + 0.05:
        checks.append({"kind": "judge_implicit_mismatch_spike",
                       "rate": mismatch_rate})

    return checks
```

Actions:

- **Product drift (unexpected)**: open a mod-111 field→product issue;
  if guardrail metrics are involved, page mod-110 on-call.
- **Judge decal**: the judge pipeline degrades to "no judge" and
  implicit/explicit signals continue; the previous judge is restored
  if available. No silent judge-model updates.
- **Mismatch spike**: recalibrate judge (§2.4). If mismatch persists
  post-calibration, the judge rubric is probably stale.

### 2.9 Event schema (for downstream)

A single event-per-scored-call is written; downstream systems
subscribe:

```json
{
  "event_version": "1",
  "call_id": "c-0x7a81b…",
  "use_case": "U-02",
  "stratum": "S2",
  "pipeline_rev": "pipe-2026.12.03",
  "judge_rev": "judge-2026.12.1",
  "sampled_rate": 0.05,
  "sampled_reason": "random",
  "judge": {"grounded": 1.0, "citation_valid": true, "harmful": false,
            "reason": "all claims cited to cc6.1-evidence-v3"},
  "implicit": {"click_through": true, "dwell_ok": true,
               "rephrase_within_60s": false, "accepted_verbatim": true,
               "confidence": "high"},
  "explicit": {"thumbs": null, "inline_correction": null,
               "report_wrong": null},
  "composite": {"pass": true, "confidence": "high", "flags": []},
  "ts": "2026-12-11T14:02:33Z"
}
```

Consumers:

- **Weekly dashboards (§2.10)** render pass-rate + mismatch rate per
  use case per stratum.
- **Ex-03 drift detector** reads composite pass-rate on `main` and
  compares against the offline gold-set CI lower bound. Divergence
  > 10 pp triggers an "offline/online mismatch" alert.
- **Ex-01 gold-set refresh** reads inline corrections as labeled
  candidates for the next version bump.
- **mod-111 field→product loop** reads themed `report_wrong` strings
  weekly.

### 2.10 One dashboard per use case

```sql
-- dashboards/pilot-weekly.sql
-- Per-use-case, per-stratum composite pass rate with CI (week-over-week).
WITH scored AS (
    SELECT use_case, stratum, composite:pass::bool AS pass
    FROM online_eval_events
    WHERE ts > NOW() - INTERVAL '7 days'
      -- Low-confidence rows are excluded from the gate panel, with one
      -- carve-out: confirmed user-authored failures (inline correction
      -- or "report wrong") always count — losing them would silently
      -- deflate the denominator and hide known-bad answers even if
      -- `blend()` ever regresses to tagging them low-confidence.
      AND (composite:confidence::text != 'low'
           OR explicit:inline_correction IS NOT NULL
           OR explicit:report_wrong IS NOT NULL)
)
SELECT use_case,
       stratum,
       COUNT(*) AS n,
       AVG(pass::int)::float AS point,
       -- Wilson CI, cheap approximation for dashboard:
       GREATEST(0, AVG(pass::int)::float
                 - 1.96 * SQRT(AVG(pass::int)::float
                               * (1 - AVG(pass::int)::float) / COUNT(*)))
         AS lo
FROM scored
GROUP BY use_case, stratum
ORDER BY use_case, stratum;
```

The dashboard is a KPI-first view: the primary tile is the ex-02 KPI
per use case; supporting tiles are stratum pass rates, mismatch
rates, and judge-recalibration status. Low-confidence rows are
excluded from the gate panel; they show on a separate "needs triage"
panel.

## 3. Validation steps

1. **Sampling is deterministic.** A call retried under the same
   `call_id` is sampled the same way. Checked by replaying a day of
   events through `sampler.decide` and diffing.
2. **Judge card is pinned.** Model, prompt rev, temperature, and
   stale-at date live in `judge-card.md`; the pipeline refuses to score
   when stale.
3. **Judge κ vs SME ≥ 0.6.** Measured on the ex-01 IRR corpus before
   the judge is used; re-measured at the stale-at date.
4. **Implicit feature extraction waits the settling window.** No
   feature extracted sooner than 60s (and the longer windows per
   signal) — otherwise mitigation/accept signals are missed.
5. **Blender never silently resolves a mismatch.** Introduce a
   contrived judge-pass + user-correction row; verify the blender
   emits `judge_pass_but_user_disagreed` and `composite_pass = false`.
6. **Explicit corrections flow into gold candidates.** A tested
   `inline_correction` event appears in the gold-set candidate queue.
7. **Drift detector fires.** Mock a >3σ drop in composite pass-rate on
   U-02; verify a drift alert is opened and includes the stratum
   breakdown.
8. **Judge decal path works.** Simulate judge κ dropping below 0.6;
   verify the pipeline degrades to no-judge, the previous judge is
   restored, and the FDE on-call is paged.
9. **Events are versioned.** `event_version` is in every row; a schema
   change requires a version bump and dual-write for a grace period.
10. **No PII in dashboards.** Question text with cleartext PII never
    hits the dashboard store; reuse mod-105 ex-03 pseudonymisation at
    the event boundary.
11. **Rate ceiling enforced.** Aggregate sampling rate across all
    strata stays ≤ 5% of production calls over a 7-day window.
12. **Offline/online tie-back.** A deliberate divergence (flip a
    production prompt) shows up as a divergence alert between the
    online composite pass-rate and the offline gold-set CI lower
    bound.

## 4. Rubric / review checklist

Score 0–2 per dimension. 16/24 passes before the online pipeline gates
any customer decision.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Stratified sampling | Flat rate | Stratified | Stratified + deterministic + persona floors + incident-shadow |
| Judge version-locking | Latest | Pinned model | Pinned model + prompt + temp + stale-at enforced |
| Judge calibration | None | Measured once | κ against SME ≥ 0.6, re-measured on cadence |
| Implicit feature catalogue | One signal | ≥3 signals | ≥6 signals with assumption column |
| Explicit-feedback hygiene | Thumbs-only | Thumbs + corrections | Thumbs + corrections + "report wrong" themed, PII-scrubbed |
| Blender surfaces mismatches | Hidden | Reported | `flags` on each row; dashboards show mismatch rate |
| Product-drift detector | None | Weekly manual | Nightly, 3σ vs rolling baseline, auto-alert |
| Judge-drift detector | None | Monthly manual | Automatic κ re-measurement, degrade path wired |
| Event schema | Ad hoc | Versioned | Versioned + consumer list + dual-write on change |
| Gold-set feedback loop | None | Manual | Inline corrections flow to candidates automatically |
| PII at the boundary | Cleartext in dashboards | Partial | Pseudonymised before event emit |
| Offline/online tie-back | None | Mentioned | Alert when online composite ≠ offline CI lo by > 10 pp |

## 5. Common mistakes

- **Scoring 100% of production.** Cost + privacy spike; no real
  statistical benefit above ~5% with stratification.
- **Judge model pulled from "latest".** The vendor's silent point
  release moves your trend line. Pin.
- **No judge staleness check.** Judge κ measured at pilot start is
  used for a year without re-measurement; by month six it is
  measuring nothing.
- **Thumbs as the primary signal.** Thumbs skew toward unhappy users
  and correlate with latency more than correctness. Use as sanity, not
  truth.
- **Hidden mismatches.** The blender silently averages judge + implicit
  and the mismatch rate disappears into a 92% headline. Surface the
  mismatch rate.
- **Corrections dropped.** Users teach the pipeline for free; dropping
  corrections is throwing away the best labels.
- **Session-level confounds ignored.** A UI redesign tanks accept-
  without-edit; the pipeline reports a quality regression. Track
  confounds explicitly.
- **PII in dashboards.** Question text and user-ids land in a
  downstream BI system that was not scoped for PII. Pseudonymise at
  the event-emit boundary.
- **Blocking production on the judge.** The judge is out-of-band;
  production latency must not depend on it.
- **No on-call owner for the online pipeline.** The weekly dashboard
  is read by a data analyst who cannot act on an alert. mod-110 owns
  the page.
- **Dashboard-only pipeline.** Without the event stream, the online
  signal cannot feed the gold-set refresh or the CI drift detector.
  Build the events first, the dashboard second.
- **Judge sees what the retrieval filter hid.** Passing filtered-out
  chunks into the judge is a de-facto access-scope bypass. Judge
  input must respect ACLs.

## 6. References

- **NIST AI Risk Management Framework** — Measure (continuous
  monitoring, metric infrastructure) and Manage (drift response,
  degrade paths) back the online pipeline shape; Govern (judge
  version policy, PII at the boundary) backs the discipline.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — motivates the PII-at-
  the-boundary discipline (data leakage shape) and the prompt-injection
  resistance tracked as a per-stratum online metric.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — maps the judge-bypass and access-scope attack
  shapes: feeding privileged content into the judge is a
  Discovery/Credential-Access analog in the ATLAS taxonomy.
  <https://atlas.mitre.org/>
- Companion exercises in this module: ex-01 (gold set + IRR corpus the
  judge is calibrated against), ex-02 (KPI thresholds the online
  dashboard surfaces), ex-03 (CI gate that consumes the drift
  signal), ex-05 (pilot-exit eval which uses the weekly online report
  as one of its primary inputs).
- Related solutions in prior modules: mod-105 ex-03 (pseudonymisation
  at the event-emit boundary), mod-105 ex-04 (freshness UX — the
  dashboard surfaces freshness violations), mod-106 ex-03 (HITL
  contract the U-03 mitigation signal attests to), mod-110 ex-03
  (on-call ownership for alerts), mod-111 (field→product loop that
  consumes themed "report wrong" strings).

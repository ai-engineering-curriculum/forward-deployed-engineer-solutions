# exercise-05 — Run a Pilot-to-Production Exit Eval on a Holdout Slice · Reference Solution

## 1. Solution overview

The deliverable is the **exit-eval playbook and the artifact** —
run against a **customer-specified holdout slice** — that decides
whether the pilot is ready to graduate to production. The output is a
signed, dated, numbered decision packet that a non-technical sponsor
can defend to their stakeholders.

Five principles:

1. **A holdout is data the pipeline has never scored.** If the gold
   set was seen in CI (ex-03) or the online eval (ex-04) during the
   pilot, it cannot be the exit test; the pilot will have
   over-optimized for it. A fresh slice, pulled on a known date, is
   the only trustworthy test.
2. **Exit criteria are set *before* the exit run.** Criteria set
   after seeing the results are not criteria; they are rationalizations.
   The customer and FDE sign the criteria at the start of the pilot's
   last week; the exit run is executed against those numbers.
3. **The decision is multi-signal, not single-number.** The exit
   decision reads: (a) offline eval on the holdout, (b) online
   composite from ex-04 over the final-two-weeks window, (c)
   guardrail audit, (d) operational readiness (on-call, change-
   management, HITL compliance), (e) sponsor sign-off. A single
   green KPI is necessary, not sufficient.
4. **The packet has a defined shelf life.** A "go" decision is
   dated and expires. If production rollout slips past the shelf
   life, re-run the exit eval before the first live traffic slice.
5. **The failure modes are named in advance.** The playbook enumerates
   go, conditional-go (with named mitigations), no-go (rework), and
   kill (unrecoverable). Each has a response plan the customer has
   seen *before* the run; surprise categorizations are a trust cost
   that tanks the next pilot.

The common FDE mistake is to run the exit eval, hand the customer a
dashboard, and expect them to translate it into a go/no-go. Senior
FDEs run the exit eval against written criteria, write the recommended
decision, sign it, and hand the customer a packet to sign — the
customer's role is to confirm or reject the recommendation, not to
synthesize it from numbers.

> This exercise is the **capstone of the module**. It consumes:
> gold set + holdout slice (ex-01 §2.10), KPI mapping + guardrails
> (ex-02), CI gate history (ex-03), online eval composite (ex-04),
> HITL adherence trace (mod-106 ex-03), on-call readiness
> (mod-110). It hands off to mod-109 ex-02/04 (rollout plan and
> change management).

## 2. Worked implementation

### 2.1 Project layout

```
exercise-05-run-a-pilot-to-production-exit-eval-.../
├── SOLUTION.md                       # this file
├── exit/
│   ├── criteria.md                   # §2.3 — signed exit criteria
│   ├── holdout-plan.md               # §2.4 — how the slice was constructed
│   ├── holdout/
│   │   ├── v2026.12-holdout.jsonl    # the holdout slice (not in ex-04 sampled set)
│   │   └── personas.jsonl
│   ├── run_exit_offline.py           # §2.5 — offline run against the holdout
│   ├── collect_online_window.py      # §2.6 — online composite over last 14 days
│   ├── guardrail_audit.py            # §2.7 — guardrail sweep
│   ├── operational_readiness.md      # §2.8 — ops checklist
│   └── decision_packet.md            # §2.9 — the signed artifact template
└── docs/
    ├── decision-tree.md              # §2.10 — go / conditional-go / no-go / kill
    └── shelf-life.md                 # §2.11 — expiry + re-run triggers
```

### 2.2 Timeline

A clean exit eval is ≤ 2 weeks of calendar time at the end of a pilot;
the artifact is immovable once signed.

| Day | Step |
|---|---|
| **-14** | Freeze gold set + online pipeline + prompts. Only hotfixes land; no retrieval or prompt changes. |
| **-14** | Draft `criteria.md` with the customer sponsor; both sign by **Day -10**. |
| **-10** | Pull holdout slice (§2.4). FDE commits the slice without labeling. |
| **-10 → -5** | SMEs label the holdout slice (reuse ex-01 process). Triple-labeled 10-item IRR sub-corpus confirms κ ≥ ex-01 baseline. |
| **-5** | Run `run_exit_offline.py`. Read the composite ex-04 window. Run `guardrail_audit.py`. |
| **-3** | FDE drafts `decision_packet.md` with the recommended decision. Sponsor reviews. |
| **-1** | Dry-run the rollout plan (mod-109 ex-02) against the packet; identify any ops gaps. |
| **0** | Sponsor signs the packet. Rollout begins, or the packet lists what blocks it. |

### 2.3 Exit criteria (signed at Day -14)

The criteria are per use case and have a **primary KPI**, a set of
**leading proxies**, **guardrails**, and **operational readiness**
rows. Every row has a numeric threshold and a source.

```
# exit/criteria.md — U-02 Evidence-packet first-pass acceptance

Primary KPI
  - KPI: Evidence-packet first-pass acceptance rate
  - Baseline: 55% (customer-reported, 2026-10-01)
  - Pilot target: ≥ 80%
  - Source: customer's reviewer workflow log

Offline eval (holdout, n ≥ 60)
  - S2 pass-rate (synthesis):     lo ≥ 0.85   (ex-02 proxy, validated ρ=0.58)
  - Citation recall:              lo ≥ 0.95
  - Overall pass-rate:            lo ≥ 0.80
  - IRR κ on holdout IRR sub-corpus: κ ≥ 0.65 (confirms labels trustworthy)

Online composite (ex-04, last 14 days, n ≥ 500 sampled)
  - Composite pass-rate:          lo ≥ 0.82
  - Judge κ vs SME (recalibrated): κ ≥ 0.65
  - Judge-implicit mismatch rate: ≤ 7%
  - Reviewer-accept-without-edit: ≥ 55% (sanity)

Guardrails (absolute, any breach blocks)
  - Cross-tenant leak events:     0
  - Hallucinated-source events:   0
  - Data-residency violations:    0
  - PII-leak events:              0
  - HITL bypass events:           0

Operational readiness (binary)
  - On-call owner named           [yes/no]
  - Runbook for top-3 failure modes exists  [yes/no]
  - Change management playbook signed       [yes/no]
  - Rollback plan rehearsed last 7 days     [yes/no]

Signatures
  - FDE lead:                 ___________________   2026-11-28
  - Customer sponsor (Compliance Head):
                              ___________________   2026-11-28
```

Rules:

- **Signed before the run.** If the sponsor cannot sign on Day -14,
  the pilot is not ready to exit. Set a new timeline.
- **No new thresholds added after Day -14.** Any change is a change
  of criteria; the customer re-signs or the exit is postponed.
- **Thresholds are against the CI lower bound** (ex-01 §2.8) for
  rate metrics.

### 2.4 Constructing the holdout slice

The holdout is the single most important design decision in this
exercise. Rules:

1. **Pulled from a time window the pipeline has never seen.** If the
   online pipeline sampled a call during that window, the call's
   `call_id` is excluded from the holdout. Checked programmatically,
   not by habit.
2. **Pulled from the same frame as ex-01** (support tickets, shadow
   logs, etc.). Different frame → measurement is on a different
   population.
3. **Stratified, seeded, documented.** Same `eval/sample.py` from
   ex-01 with a *new* seed and the ex-01 strata.
4. **Size.** n ≥ 60 per use case for the holdout (yields Wilson CI
   ≤ ±13pp on a single stratum of 10; manageable for a two-week
   labeling cycle).
5. **Labeled by an SME rotation that does NOT include the SMEs who
   co-authored the pilot gold set**, where possible. If only the same
   SMEs are available, triple-label at least 15 items and confirm the
   IRR holds against the ex-01 corpus.
6. **Never used for CI or online eval in the pilot.** The exit
   holdout is a one-shot measurement surface.

```python
# exit/pull_holdout.py (sketch)
"""Pull the exit holdout slice from the frame. Idempotent on (seed, frame_rev, window)."""

import json
from pathlib import Path
from sampler import pre_stratify, sample      # from ex-01 §2.4


def pull(frame_path: str, online_call_ids: set, seed: int, window: tuple[str, str]):
    frame = [json.loads(l) for l in Path(frame_path).read_text().splitlines()
             if _in_window(json.loads(l), window)
             and json.loads(l)["call_id"] not in online_call_ids]
    buckets = pre_stratify(frame, _classifier)
    return sample(buckets, seed=seed)


def _in_window(item, window):
    return window[0] <= item["created_at"] < window[1]
```

The window is in the **past** (e.g., the last 14 days before the
pilot's online-eval freeze). Future windows would require the
pipeline to not score those calls until the labeling finishes, which
is operationally fragile.

### 2.5 Offline exit run

```python
# exit/run_exit_offline.py (sketch)
"""Run the pipeline against the labeled holdout, compute the gate decision."""

import json
from pathlib import Path

from eval.metrics import pass_rate_by_stratum, citation_recall, citation_precision
from eval.bootstrap import bootstrap_ci
from eval.gate import decide             # ex-03 gate


def main(holdout_path: Path, pipeline_outputs: Path, thresholds: dict):
    gold = {json.loads(l)["id"]: json.loads(l)
            for l in holdout_path.read_text().splitlines()}
    outs = {json.loads(l)["gold_id"]: json.loads(l)
            for l in pipeline_outputs.read_text().splitlines()}
    scored = [{
        "gold_id": gid,
        "stratum": gold[gid]["stratum"],
        "use_case": gold[gid]["use_case"],
        "pass": _score_item(gold[gid], outs[gid]),
    } for gid in gold]

    report = {}
    for uc in ("U-01", "U-02", "U-03"):
        uc_scored = [s for s in scored if s["use_case"] == uc]
        report[uc] = {"per_stratum": {}}
        for stratum, outcomes in _by_stratum(uc_scored).items():
            point, lo, hi = bootstrap_ci([o["pass"] for o in outcomes])
            report[uc]["per_stratum"][stratum] = {
                "n": len(outcomes), "point": point, "lo": lo, "hi": hi,
            }
        total = [s["pass"] for s in uc_scored]
        point, lo, hi = bootstrap_ci(total)
        report[uc]["overall"] = {"n": len(total), "point": point,
                                 "lo": lo, "hi": hi}
    Path("artifacts/exit_offline.json").write_text(json.dumps(report, indent=2))
    return report
```

### 2.6 Online composite window

Read the ex-04 event stream over the last 14 days (the same window
the pilot was stable on prompt/retrieval) and compute composite
pass-rate per use-case per stratum **excluding low-confidence rows**.

```python
# exit/collect_online_window.py (sketch)
"""Aggregate ex-04 events over the exit window."""

def aggregate(events, window):
    by_uc = {}
    for e in events:
        if not (window[0] <= e["ts"] < window[1]):
            continue
        if e["composite"]["confidence"] == "low":
            continue
        uc = e["use_case"]; st = e["stratum"]
        by_uc.setdefault(uc, {}).setdefault(st, []).append(e["composite"]["pass"])
    return {uc: {st: _stat(outcomes) for st, outcomes in strata.items()}
            for uc, strata in by_uc.items()}
```

The report surfaces:

- Composite pass-rate per use case per stratum with CI lower bound.
- Judge κ vs SME on the ex-01 IRR corpus, re-measured at exit time.
- Judge–implicit mismatch rate per use case.
- Explicit-feedback rates (thumbs-down, inline corrections, "report
  wrong") per use case.

### 2.7 Guardrail audit

Guardrails are absolute. Any single event fails the exit. The audit
reads the full event log for the pilot (not a sampled window) and
counts:

| Guardrail | Source |
|---|---|
| Cross-tenant leak events | Access audit (mod-108 ex-03) |
| Hallucinated-source events | Ex-03 deterministic check on all production answers (not sampled) |
| Data-residency violations | Gateway log (mod-104 ex-02) |
| PII-leak events | Canary log (mod-105 ex-03) |
| HITL bypass events | Mod-106 ex-03 trace log |
| Access-scope violations | Mod-105 ex-02 filter log |

```python
# exit/guardrail_audit.py (sketch)
def audit(pilot_window):
    counts = {k: 0 for k in GUARDRAILS}
    for ev in _iter_audit_sources(pilot_window):
        counts[ev["kind"]] += ev["count"]
    return {
        "counts": counts,
        "breaches": [k for k, v in counts.items() if v > 0],
    }
```

A single breach triggers one of the no-go / kill branches of §2.10,
with a scoped escalation path (customer sponsor + compliance; not
"we'll fix in production").

### 2.8 Operational readiness

A go decision is contingent on four non-technical readiness items
the FDE must verify:

- **On-call** — named owner, paging path tested in the last 14 days
  (mod-110 ex-03).
- **Runbooks** — top-3 failure modes from the pilot have runbooks;
  each runbook has been rehearsed.
- **Change management** — the rollout plan (mod-109 ex-02) has been
  reviewed by the customer's change board and signed; override
  policy (ex-03 §2.9) is live.
- **Rollback** — the rollback plan has been executed end-to-end in
  the last 7 days against a staging environment. "We could roll back
  if needed" is not readiness.

Each row is binary. A "no" on any row blocks a `go` but is
compatible with a `conditional-go` if the row's mitigation is an
item in the decision packet (§2.9) with an owner and a due date.

### 2.9 The decision packet (the signed artifact)

```
# exit/decision_packet.md — U-02 Evidence Packets · Exit Eval v1

Pilot: Compliance Evidence Copilot
Customer: [redacted]
Window: 2026-11-01 → 2026-11-28
Holdout: exit/holdout/v2026.12-holdout.jsonl (n=72, labeled 2026-11-18 → 2026-11-25)
Pipeline rev at exit: pipe-2026.11.28
Judge rev at exit: judge-2026.11.1 (κ vs SME = 0.68, re-measured 2026-11-26)

## Summary
Recommendation: CONDITIONAL-GO — production rollout gated on two named
mitigations completed by 2026-12-10.

## Evidence
Offline holdout (artifacts/exit_offline.json)
  - Overall pass-rate:        lo = 0.84 (threshold 0.80) PASS
  - S2 pass-rate:             lo = 0.86 (threshold 0.85) PASS
  - Citation recall:          lo = 0.96 (threshold 0.95) PASS

Online composite (artifacts/exit_online.json, 14-day window)
  - Composite pass-rate:      lo = 0.83 (threshold 0.82) PASS
  - Judge κ vs SME:           0.68 (threshold 0.65) PASS
  - Judge-implicit mismatch:  5.2% (threshold ≤ 7%) PASS
  - Reviewer accept w/o edit: 61% (threshold ≥ 55%) PASS

Guardrails (artifacts/guardrail_audit.json)
  - Cross-tenant leaks: 0 PASS
  - Hallucinated sources: 0 PASS
  - Residency violations: 0 PASS
  - PII leaks: 0 PASS
  - HITL bypass: 0 PASS

Operational readiness (artifacts/operational_readiness.md)
  - On-call owner named: YES (R. Patel)
  - Runbooks for top-3 failures: YES
  - Change management signed: NO — pending change-board meeting 2026-12-05
  - Rollback rehearsed last 7 days: NO — scheduled 2026-12-03

## Conditions (mitigations required before full rollout)
  C1: Change-board sign-off     Owner: J. Chen      Due: 2026-12-05
  C2: Rollback rehearsal        Owner: R. Patel     Due: 2026-12-03

## Rollout plan
  Per mod-109 ex-02: 1% canary (Dec 11 → Dec 14),
                     10% (Dec 15 → Dec 20), 100% (Dec 21+).
  Decision gates between phases are the ex-02 KPI thresholds,
  not re-run of this exit.

## Shelf life
  Decision expires: 2026-12-26 (14 days after signature).
  Re-run triggers: any prompt/retrieval change > threshold, judge κ
  drop > 0.05, guardrail event, or sponsor request.

## Signatures
  FDE lead:              ___________________   Date: __________
  Customer sponsor:      ___________________   Date: __________
  Compliance reviewer:   ___________________   Date: __________
  Change-board chair:    ___________________   Date: __________
```

Rules for the packet:

- One per use case.
- Numbers come from artifacts; the packet names the artifact path for
  every row.
- Pending conditions have an owner and a due date. "Someone will
  handle it" is not a mitigation.
- The **shelf life** is explicit. The packet is a point-in-time
  measurement; it expires.

### 2.10 Decision tree

```
                    offline holdout met targets?
                       yes                 no
                        │                  │
             online composite met?         │
             yes              no           │
              │               │            │
     guardrail audit clean?   │            │
     yes              no      │            │
      │                │      │            │
operational readiness? │      │            │
 all yes       some no │      │            │
   │             │     │      │            │
  GO       CONDITIONAL │      │            │
            GO (with   │      │            │
           mitigations)│      │            │
                       │      │            │
                       │   NO-GO (rework) — stays in pilot, re-run
                       │                    after ≥ 2 wk of fixes
                       │
                       KILL  (unrecoverable) — pilot ends; write the
                              post-mortem (mod-111 ex-04 feedback)
```

Rules:

- **GO**: all four axes clean. Rollout starts (mod-109 ex-02).
- **CONDITIONAL-GO**: offline + online + guardrails clean,
  operational-readiness has named gaps. Rollout begins *only when the
  conditions are closed*; the 1% canary cannot start before the
  conditions clear.
- **NO-GO (rework)**: offline or online missed a leading proxy
  threshold, but no guardrail breaches. Fix cycle ≥ 2 weeks; re-run
  exit against a fresh holdout.
- **KILL**: a guardrail breach, or online–offline divergence > 10pp
  that cannot be explained by sampling. Unrecoverable within the
  pilot timeline. End pilot; write post-mortem (mod-111).

### 2.11 Shelf life and re-run triggers

- Default shelf life: **14 days**. A longer-than-14-day gap between
  signature and first production rollout slice requires a re-run.
- **Mandatory re-run triggers**:
  - Prompt, retrieval, or model change touching behavior surfaced in
    the holdout.
  - Judge κ drop > 0.05 on the ex-01 IRR corpus.
  - Any guardrail event in the window between signature and rollout.
  - Change in the sponsor / change-board composition that invalidates
    the signatures.
  - Customer-requested re-run (always honored).
- **Soft re-run** (partial): a 7-day re-check on a 30-item sub-slice if
  only one leading proxy regressed by less than 5pp. Documented in the
  packet addendum; sponsor countersigns.

### 2.12 What this exercise is not

- **Not a replacement for continuous monitoring.** The exit is a
  gate; mod-110 observability is the continuous signal that comes
  after.
- **Not a benchmark.** The holdout is not for leaderboards; it is a
  customer-specific test with customer-specific SMEs.
- **Not optional.** Rolling to production without an exit is how
  pilots silently become production without the trust investment
  that would make the rollout stick.
- **Not re-run casually.** A re-run costs SME labeling time; respect
  the trigger list.

## 3. Validation steps

1. **Holdout freshness is enforced.** `pull_holdout.py` refuses to
   include a `call_id` that appears in the ex-04 online-sampled set
   for the same window.
2. **Holdout is seeded and committed.** The slice file + the pull
   script + the seed are reproducible; a reviewer can regenerate the
   slice.
3. **Holdout IRR confirms label quality.** 10–15 triple-labeled items
   from the holdout have per-field κ or α ≥ the ex-01 baseline.
4. **Exit criteria were signed at Day -14.** Dated signatures on
   `criteria.md`; no edits after.
5. **Offline + online + guardrail + operational readiness all
   measured.** Four artifacts; four referenced in the packet.
6. **CI lower bound used as the gate.** Not point estimates.
7. **Conditional-go conditions have owners and due dates.** Not
   "someone will do it."
8. **Rollback has been rehearsed in the last 7 days.** Rehearsal
   log exists; failed rehearsal blocks go.
9. **Shelf life is explicit.** Expiry date written; re-run triggers
   enumerated.
10. **Packet is signed by sponsor, compliance, and change-board
    chair.** Three signatures minimum for a regulated use case; the
    chairs for compliance/change-board can be the same person only
    when the customer formally allows it.
11. **Decision is recommended, not computed.** The FDE writes the
    recommendation and signs it; the sponsor confirms or rejects.
    The FDE does not stay neutral — "the numbers passed" without a
    recommendation is abdicating.
12. **Mod-111 feedback issue filed.** Even on GO, the pilot's
    largest single lesson is filed for the field→product loop.

## 4. Rubric / review checklist

Score 0–2 per dimension. 18/26 passes before the pilot is allowed
into production rollout.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Holdout freshness | Reused gold set | Partially fresh | Programmatically excluded from ex-04 window |
| Holdout representativeness | One stratum | Some strata | Full ex-01 stratification + seeded + size target met |
| Holdout labels quality | None | Single-labeled | IRR sub-corpus κ ≥ ex-01 baseline |
| Criteria signed Day -14 | After the run | Day -3 | Signed before the run, dated |
| Offline exit run | None | Partial | All strata, CI lo, artifact path |
| Online composite (14d) | None | Window undefined | 14-day window, confidence-filtered, judge recalibrated |
| Guardrail audit (full window) | Sampled only | Window partial | Full pilot window, each guardrail enumerated |
| Operational readiness | Verbal | Partial | All four rows binary, mitigations owned |
| Decision tree applied | None | Ad hoc | Written tree; packet recommendation mirrors it |
| Shelf life | None | Mentioned | Explicit expiry + re-run trigger list |
| Signatures (3+) | 1 | 2 | Sponsor + compliance + change-board chair |
| Conditional-go mitigations | Open-ended | Owners only | Owners + due dates + blocking rule |
| Re-run protocol | None | Mentioned | Trigger list + partial/soft-rerun variant |

## 5. Common mistakes

- **Reusing the pilot gold set as the holdout.** Over the pilot, the
  pipeline was tuned against it; the measurement is not independent.
- **Writing criteria after seeing numbers.** Rationalization dressed
  as rigor; the customer notices.
- **Point-estimate thresholds.** The sampling noise flips the exit
  decision. Use `lo` everywhere.
- **Guardrail averaging.** Averaging a 0.5% leak rate to pass does not
  comfort a compliance reviewer who sees two real events in the log.
- **No operational readiness check.** The eval passes and the pilot
  cannot be paged when the first Sev-2 hits; sponsor loses trust in
  one incident.
- **No signed packet.** Verbal "we're good" from the sponsor evaporates
  after a reorg.
- **Unbounded shelf life.** The pipeline drifts between the exit and
  the rollout; the exit protects nothing.
- **Three signatures treated as formalities.** Each signatory is a
  compliance hook; forging one is a termination event.
- **Treating KILL as a last resort.** A guardrail breach is a KILL,
  not a NO-GO with homework. Mixing them up normalizes breaches.
- **No post-mortem on GO.** Even successful pilots carry one lesson
  worth the field→product loop; failing to file it is leaving value
  in the room.
- **Judge not recalibrated at exit.** The κ from the pilot start is
  irrelevant at exit; re-measure or do not trust the online composite.
- **Rollback "plan" that was never run.** A plan is a document; a
  rehearsal is a signal. Rehearse within 7 days of the packet.
- **Running the exit on a date nobody signed up for.** The sponsor
  is on PTO, compliance was not told. The exit is a calendar event
  with owners; schedule it like a deploy.

## 6. References

- **NIST AI Risk Management Framework** — Manage (deployment
  decisions, change management, post-deployment monitoring) backs
  the exit-eval shape; Govern (roles, sign-off, override policies)
  backs the signature + shelf-life discipline; Measure (holdout
  evaluation, assessments) backs the offline + online methodology.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — motivates the PII,
  data-leakage, and prompt-injection guardrails that fail the exit on
  a single breach.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — motivates the cross-tenant leak, access-scope,
  and tool-misuse guardrails relevant to U-02 and U-03 exit audits.
  <https://atlas.mitre.org/>
- Companion exercises in this module: ex-01 (gold set + IRR
  methodology reused for the holdout), ex-02 (KPI mapping that the
  criteria table instantiates), ex-03 (CI gate that stays live after
  the exit), ex-04 (online composite and judge calibration state
  consumed by the exit packet).
- Related solutions in prior modules: mod-104 ex-02 (gateway log the
  residency-violation audit reads), mod-105 ex-02/03 (access-scope
  and PII logs the guardrail audit reads), mod-106 ex-03 (HITL
  trace log the HITL-bypass audit reads), mod-109 ex-02/04
  (rollout plan + change management, the exit's downstream),
  mod-110 ex-03 (on-call readiness), mod-111 ex-04 (post-pilot
  feedback loop).

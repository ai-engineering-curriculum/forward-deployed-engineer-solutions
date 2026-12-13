# exercise-04 — Run a Shared On-Call Rota and Triage LLM Failure Modes · Reference Solution

## 1. Solution overview

The deliverable is a **shared on-call operation** for the pilot:
one rota that spans the vendor FDE/SRE and the customer's
operations function, a written triage playbook for the LLM-shaped
failure modes the first three modules can produce, and the
runbooks the rota reads during an incident. The rota reads the
dashboards from exercise-02 and the SLO alerts from exercise-03;
every incident it closes feeds the postmortem process in
exercise-05.

Three principles separate a defensible shared rota from "we added
a Slack channel":

1. **Shared, not overlapping.** Customer and vendor each own
   distinct responsibilities during an incident. A shared rota
   that leaves both sides waiting for the other to act is
   worse than two separate rotas.
2. **LLM failure modes are not generic incidents.** Hallucination,
   prompt injection, model-vendor regression, retrieval staleness,
   and content-filter false positives need triage paths different
   from "a 500 is firing." A generic sev-1/sev-2 matrix misses
   them.
3. **Every triage path ends in a decision, with a reversible
   action available first.** Kill switch → model pin → prompt
   rollback → retriever freeze. Reversibility beats cleverness;
   investigation follows.

> This exercise consumes the instrumentation (exercise-01),
> the deployment + access model (exercise-02), and the alerts
> (exercise-03); it produces the incident records that feed
> exercise-05. It does not reinvent the taxonomy; it operates
> against the OWASP ML Top 10 and MITRE ATLAS vocabulary.

Primary references (official):

- **NIST SP 800-61 Rev. 2 — Computer Security Incident Handling
  Guide.** The authoritative source for the incident lifecycle
  stages (preparation, detection/analysis, containment /
  eradication / recovery, post-incident). Used verbatim as the
  skeleton of §2.4.
  <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- **NIST AI Risk Management Framework — Manage function.**
  Response, recovery, and communication for AI-specific
  incidents.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Category labels
  used in §2.3 for failure-mode taxonomy.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Threat-technique IDs used in §2.3 for
  adversarial event triage.
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm the current OWASP ML Top 10 version and MITRE ATLAS technique IDs at pilot signoff; the taxonomy below reflects the lists at time of writing and is intended to be re-pinned, not frozen. -->

## 2. Implementation: worked rota, triage, and playbook

### 2.1 Pilot context

Worked for **pilot U-02** (contract-intake copilot, Archetype B,
EU-resident). Business hours: 09:00–18:00 CET, Mon–Fri. The
customer operates a 24×7 IT ops rota for the broader system; the
pilot only requires business-hours coverage for LLM-specific
events, with a documented after-hours policy for generic
availability events.

### 2.2 Rota design

The rota is **two adjacent single-slot rotas**, not one merged
rota — this is what keeps responsibilities clean while still
being a shared operation.

| Rota | Coverage | Primary responsibility | Escalation |
|---|---|---|---|
| **Vendor LLM-pilot oncall** (FDE / SRE) | Business hours CET; follow-the-sun for Sev1 | LLM-layer triage, model/prompt/retriever rollback, judge audit, evidence capture | Vendor engineering lead → vendor VP → shared incident commander |
| **Customer IT ops** (existing) | 24×7 | Platform, identity, network, customer-side egress, customer SIEM | Customer security → customer CISO |
| **Shared incident commander (IC)** | On-demand, Sev1 only | Coordination, comms, decision log | Named on each side; one acts per incident |

Shift mechanics:

- **Weekly primary + secondary** on each side. The secondary
  shadows for the first week to avoid cold starts.
- **A single shared Slack / Teams channel** per pilot. Paging
  goes to the right rota via tags; both rotas see every page.
- **No silent handoffs.** Shift-change notes are a short pinned
  message in the channel; incidents in flight are explicitly
  handed to a named person.

### 2.3 LLM failure-mode taxonomy (the triage index)

The playbook recognizes this fixed set first. A fast primary
triage step is *classify*: before any action, select a row from
this table.

| ID | Failure mode | Typical signal | OWASP ML / MITRE ATLAS tie |
|---|---|---|---|
| F-01 | Model-vendor outage / rate-limit | S1 availability SLO burns; `error.type=RateLimited` spikes | — (generic infra) |
| F-02 | Model-vendor regression (silent snapshot shift) | S4 groundedness drops at the time `gen_ai.response.model` changes | — |
| F-03 | Prompt-template regression | Burn starts at the deploy of a prompt SHA | — |
| F-04 | Retriever staleness / index corruption | S3 recall@k drops; `app.retriever.returned_doc_ids` set shrinks | — |
| F-05 | Hallucination surge | S4 groundedness drops with no infra change | OWASP ML:Output Integrity |
| F-06 | Prompt-injection attempts | `app.guardrail.decision=block` on injection category rises | OWASP ML LLM-equivalent / ATLAS Evasion techniques |
| F-07 | Data exfiltration / sensitive-data leak | Content-filter / DLP hits; break-glass audit log entries | OWASP ML:Data Exposure; ATLAS ML Attack Staging |
| F-08 | Content filter false-positive surge | Legitimate traffic blocked; customer complaint | — |
| F-09 | Cost spike | S6 cost-per-outcome SLO burns in hours | — |
| F-10 | HITL reviewer backlog | S7 approve-without-edit stalls; queue depth grows | — (operational) |
| F-11 | Tool / downstream failure | Tool span error rate up; LLM returns stale state | — |
| F-12 | Telemetry pipeline fault | Collector export errors; alerts go silent | — (meta) |

The primary's first act is to classify; if it does not fit, open
F-00 ("unclassified") and treat as Sev-? pending the IC's call.

### 2.4 Incident lifecycle (NIST SP 800-61 skeleton)

1. **Preparation** (pre-incident, continuous)
   - Rota populated, pager tested monthly, break-glass drilled.
   - Playbook (this doc) versioned in VCS; linked from every
     dashboard.
   - Runbooks per failure mode (§2.5) kept current.
2. **Detection and analysis**
   - Alert fires (exercise-03 burn rate, guardrail counter,
     pipeline health).
   - Primary acknowledges within SLA (Sev1: 5 min, Sev2: 15 min,
     Sev3: next business hour).
   - Classify (§2.3). Capture `trace_id`(s), affected tenants,
     window, suspected cause, hypothesis.
3. **Containment** — reversible action first
   - F-01/F-02: switch traffic to secondary provider / pinned
     model (if configured by mod-109).
   - F-03: roll back prompt SHA (mod-109 feature flag).
   - F-04: freeze retriever to last-known-good index.
   - F-05/F-06/F-07: enable the stricter guardrail profile or
     disable the affected feature.
   - F-08: lift the filter class *under IC approval* with a
     time-boxed exception.
   - F-09: hard-cap tenant spend; degrade to smaller model; stop
     non-critical background jobs.
   - F-11: circuit-break the tool; switch to cached / degraded
     path.
   - F-12: switch exporters to secondary; alert customer
     because telemetry retention clocks may be affected.
4. **Eradication and recovery**
   - Validate SLO burn stops; validate the specific failure-mode
     signal returns to baseline.
   - Re-enable the suppressed feature stepwise (mod-109 canary),
     watching the specific signal.
5. **Post-incident**
   - Handoff to exercise-05: blameless postmortem, regression
     fixture backfeed.

### 2.5 Runbooks per failure mode (abbreviated)

Each runbook has: **Signal → Immediate check → Containment →
Validation → Handoff**. Shown here for F-02, F-05, F-07 as the
instructive cases; the full set has one per F-ID.

#### Runbook F-02 — Model-vendor silent snapshot shift

- **Signal.** Groundedness SLO (S4) burns; latency may change in
  either direction; `gen_ai.response.model` value differs from
  prior day on same `gen_ai.request.model`.
- **Immediate check.**
  1. Open the quality dashboard; filter by
     `gen_ai.response.model`; compare last 24h to prior week.
  2. Pull three paired `trace_id`s (same prompt family, before
     and after the shift) and compare `gen_ai.completion` and
     judge verdict.
- **Containment.**
  - Pin `gen_ai.request.model` to a versioned snapshot id
    (mod-104 model pinning). Deploy via mod-109 canary.
  - Open an incident with the provider's status / support
    channel citing the response-id examples.
- **Validation.**
  - S4 groundedness returns to baseline on the pinned snapshot.
  - Cost (S6) within band on the pin.
- **Handoff.**
  - Postmortem must include: observed response-model values,
    duration of the shift, affected `trace_id`s sample,
    regression fixtures captured (mod-107 backfeed).

#### Runbook F-05 — Hallucination surge (no infra change)

- **Signal.** S4 drops; `gen_ai.response.model` unchanged;
  retriever metrics unchanged; prompt SHA unchanged.
- **Immediate check.**
  1. Pull last 50 failed-grounded traces; look for a shared
     retrieval topic or tenant.
  2. Run the mod-107 regression suite against the current
     config; which fixtures newly fail?
- **Containment.**
  - If a tenant-specific topic: narrow retriever scope or raise
     the confidence threshold for that domain.
  - If broader: tighten the groundedness guardrail (stricter
     retrieval citation requirement) and gate the affected
     workflows behind HITL (mod-106 exercise-03 tier upgrade).
- **Validation.**
  - Regression suite from mod-107 returns to prior green
    baseline.
  - S4 recovers on sampled traces for ≥24h.
- **Handoff.**
  - Postmortem must include: the newly-failing fixtures
    captured as production evidence (exercise-05 §2.3),
    hypothesised root cause, and whether the HITL tier upgrade
    is temporary or permanent.

#### Runbook F-07 — Suspected data exfiltration / sensitive-data leak

Treated as **security incident**; invokes the customer's existing
security IR procedure.

- **Signal.** DLP / content-filter hits on outbound traffic;
  break-glass audit log entries from an unexpected user; telemetry
  shows `gen_ai.prompt` payloads containing patterns matching
  the customer's sensitive-data classes.
- **Immediate check.**
  1. Freeze the affected session's tool calls (mod-106
     exercise-03 kill switch on tier-3 actions).
  2. Pull the full trace via break-glass; preserve as evidence
     (write-once bucket per mod-108 exercise-01 §2.6 NDA
     handling).
- **Containment.**
  - Disable the suspect feature flag (mod-109).
  - Rotate any affected secrets / tokens; invalidate active
     sessions if user compromise is suspected.
  - Notify customer security per the agreed notification SLA
    (mod-108 exercise-04 DPA).
- **Validation.**
  - No further DLP hits over the chosen observation window.
  - Preserved evidence chain is complete and signed.
- **Handoff.**
  - Customer security owns the root-cause investigation; vendor
    FDE supports with artifacts, model, and prompt provenance
    (mod-108 exercise-05 supply-chain package).
  - Postmortem is joint (exercise-05).

The full playbook has runbooks for F-01, F-03, F-04, F-06, F-08,
F-09, F-10, F-11, F-12 in the same shape; keep each on a single
screen so the primary can execute without scrolling.

### 2.6 Severity, SLA, and paging mechanics

| Sev | Definition | Ack SLA | Resolve SLA | Pages |
|---|---|---|---|---|
| Sev1 | Customer-facing outage, data incident, F-07 suspected | 5 min | 4 h | Primary + secondary + customer + IC |
| Sev2 | SLO breach imminent or in-progress; feature broken for one tenant | 15 min | 1 business day | Primary + secondary |
| Sev3 | Measurable degradation inside error budget | Next business hour | 3 business days | Primary only |

Paging mechanics:

- Pager choice (PagerDuty / Opsgenie / vendor-native) is the
  customer's choice when the customer runs the rota; vendor
  side uses a compatible tool and mirrors the escalation.
- Every page carries: incident id, failure-mode classification
  (F-ID or F-00), SLO tied, suspected cause, suggested runbook
  link.

### 2.7 Communication protocol

- **Internal updates every 30 min on Sev1**, every 2 h on Sev2.
  Even "no change" is an update; silence is a bug.
- **Customer updates per the DPA** (minimum for data incidents),
  on a cadence IC approves for other Sev1.
- **One decision log per incident** (owned by IC). Each decision
  is: timestamp → actor → decision → reasoning → reversible? →
  reversal path.
- **End-of-incident message** includes: timeline summary, known
  impact, follow-up postmortem ETA, link to the incident record.

### 2.8 On-call hygiene

- **Load caps.** No primary carries >2 Sev1 pages per week;
  breaching that trips a tempo review.
- **No-page windows.** PTO is PTO; shadows cover. A rota that
  pages PTO is a broken rota.
- **Shadow-week for new starts.** First week on rota is shadow
  only; graduates after one real incident and one drill.
- **Monthly drill.** One scheduled fault-injection drill per
  month hits a different F-ID. Drill outcomes update the
  runbook; drilled runbooks are the ones that work.

### 2.9 Relationships to adjacent processes

- **Rollout freezes.** Exercise-03's error budget policy at 75%
  freezes non-critical rollouts (mod-109); the oncall rota is
  the body that enforces the freeze during operations.
- **Change windows.** Prompt / model / retriever changes are
  gated to business-hours deploy with the primary available;
  weekend / off-hours deploys need IC approval.
- **Break-glass.** The exercise-02 §2.5 procedure is the only
  path for a primary to see full-fidelity bodies; using it is a
  page to customer security.
- **Evidence capture.** On every Sev1 the primary captures the
  trace set + guardrail counters + collector slice into a
  write-once incident bundle; mod-108 exercise-01's evidence
  packet referential structure applies.

## 3. Validation steps

Before the rota is declared operational:

1. **Both rotas populated.** Named people, holiday coverage,
   backup paths. No TBDs.
2. **Pager drilled.** A test alert reaches each side's pager in
   under one minute; ack flows wired.
3. **Playbook linked from every dashboard.** Exercise-02
   dashboards carry explicit links to the right runbook.
4. **Each failure-mode runbook fits on one screen.** Cut words
   until it does.
5. **Monthly drill ran.** Last drill is dated ≤30 days; the drill
   produced at least one runbook change.
6. **Shared Slack / Teams channel exists** with correct tag
   routing; a tagged test page reaches only the intended rota.
7. **Decision log template is in use.** Last Sev1 (real or drill)
   has a decision log attached.
8. **Severity SLAs met in last 90 days** (ack and resolve).
   Measure, don't claim.
9. **Break-glass paths exercised.** Last quarter's break-glass
   use has customer security sign-off and audit log entry.
10. **Handoff to exercise-05** happens: last closed Sev1/Sev2 has
    a postmortem in motion within 2 business days.

## 4. Rubric / review checklist

Score 0–2 per dimension; 22/30 passes before the rota is customer-
ready.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Rota shape (shared, not overlapping) | Single blended rota | Two rotas, unclear boundary | Two adjacent rotas with named responsibility split |
| LLM failure-mode taxonomy | Generic | Partial list | F-01..F-12 mapped to OWASP ML / ATLAS |
| Runbooks per failure mode | None | Narrative | One-screen playbook per F-ID |
| Reversible-action-first discipline | Not stated | Noted | Enforced in runbook structure |
| NIST SP 800-61 lifecycle alignment | Loose | Partial | All five stages |
| Severity matrix + SLAs | None | Narrative | Signed SLAs, measured |
| Comms protocol (cadence + log) | Ad hoc | Written | Decision log live-used |
| Monthly drill cadence | Never | Occasional | Monthly, with runbook updates |
| Pager routing + ack | Manual | One side | Both sides, verified |
| Break-glass integration | None | Informal | Written + customer-owned audit |
| Rollout gate wiring | Missing | Manual | Automated via burn metric |
| Evidence capture per Sev1 | None | Ad hoc | Write-once bundle per packet layout |
| On-call hygiene (cap + shadow + PTO) | None | Verbal | Written policy, enforced |
| Postmortem handoff SLA | None | Target | Measured and met |
| Playbook in VCS with review | No | Yes | VCS + peer review + review date |

## 5. Common mistakes

- **One merged rota.** Blurred ownership; "someone will take it"
  is the failure mode.
- **Treating hallucination as generic latency.** Without F-02 /
  F-05 in the taxonomy, the triage reaches for "restart the
  pod" and fails upward.
- **No kill switch for tier-3 actions.** Agent-initiated writes
  during an incident compound the incident.
- **Reading prompts without break-glass.** Convenient in the
  moment; audit-failing and contract-breaching.
- **Updating runbooks only after an incident.** Monthly drills
  are how runbooks survive.
- **Paging PTO.** Guaranteed burnout; guaranteed rota attrition.
- **No decision log.** The postmortem then reconstructs from
  memory, and grows an "optimistic" version of events.
- **Model-vendor regression blamed on prompt.** Without pinning
  `gen_ai.response.model` and comparing paired traces, the
  team will change the prompt and "fix" it until the vendor
  rolls again.
- **Security-incident path reinvented.** Use the customer's
  existing security IR for F-07; do not duplicate it with a
  parallel AI IR.
- **Alerts without runbook links.** Primary wastes 10 minutes
  finding where to look; mean time to classify balloons.

## 6. References

- **NIST SP 800-61 Rev. 2 — Computer Security Incident Handling
  Guide.** Source of the incident lifecycle used in §2.4.
  <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- **NIST AI Risk Management Framework — Manage function.**
  Anchors the response-and-recovery disciplines for AI
  incidents.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy used in
  the failure-mode table (§2.3).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Threat-technique vocabulary used in the
  failure-mode table and in guardrail tagging.
  <https://atlas.mitre.org/>
- **Google SRE Workbook — On-call.** Load discipline, shadowing,
  no-page windows cited in §2.8.
  <https://sre.google/workbook/on-call/>
- Companion exercises: exercise-01 (instrumentation the triage
  reads); exercise-02 (dashboards and break-glass); exercise-03
  (SLOs and alerts that page); exercise-05 (postmortem the
  rota feeds).
- Companion modules: mod-104 (model pinning used in F-02);
  mod-106 exercise-03 (HITL tiers / kill switches used in
  F-05, F-07); mod-107 (regression suite used in F-05 and the
  handoff); mod-108 exercise-01 (evidence packet structure);
  mod-108 exercise-04 (DPA notification SLAs); mod-109
  (feature-flag rollback, canary, freeze gates).

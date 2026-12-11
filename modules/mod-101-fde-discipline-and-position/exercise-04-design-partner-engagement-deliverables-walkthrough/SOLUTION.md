# exercise-04 — Design-Partner Engagement Deliverables Walkthrough · Reference Solution

## 1. Solution overview

The deliverable is a **phase-by-phase walkthrough of a design-partner
engagement**, with the concrete artifact the FDE ships at each phase,
who signs it off, what triggers the transition to the next phase, and
which standards function each artifact operationalizes.

Design-partner engagements are the single most leveraged commercial
shape available to an FDE: the customer is motivated to co-invent,
tolerates ambiguity, and in exchange gets early access and
disproportionate influence on the product. The engagement is *not* a
sales cycle and *not* a billable implementation. Treating it as either
produces a bad deliverable list.

Three design principles separate a working deliverable walkthrough
from an engagement plan that collapses mid-pilot:

1. **Every phase ships a concrete artifact.** "We did discovery" is
   not a deliverable; a one-page discovery memo with the signed-off
   problem statement is. Artifacts travel across hand-offs; vibes do
   not.
2. **Every artifact names a signer.** Signer is on the customer side,
   not the FDE's. The FDE authors; the customer accepts. An artifact
   without a named signer is marketing material.
3. **Transitions are gated, not calendar-driven.** Advancing from
   "scoping" to "pilot build" because four weeks passed is how pilots
   die. Advance when the gate criteria for the previous phase are met;
   otherwise extend or kill.

The common FDE failure mode is to compress the early phases ("we
already know what to build") and over-weight the build phase. The
early phases are where risk is cheapest to retire. A trainee who
produces a single-page scoping doc and a Jira backlog, then disappears
to code for six weeks, has failed this exercise even if the pilot
ships.

> This exercise consumes exercise-01 (invariants that each artifact
> honors), exercise-02 (role card, one artifact per role-card row),
> and exercise-03 (hand-offs to adjacent roles at phase transitions),
> and feeds exercise-05 (escalation decisions during the pilot build).

## 2. Implementation — the phase and deliverables walkthrough

### 2.1 The six phases

Design-partner engagements vary across firms; the six-phase shape
below is general enough to apply to nearly all AI-product FDE work.
Phase names vary; the shape is the point.

```
  Discovery  →  Scoping  →  Pilot Build  →  Pilot Validation  →  Handoff / Deployment  →  Learning Loop
  (weeks 0–2)   (weeks 2–4)  (weeks 4–10)    (weeks 10–12)       (weeks 12–14)             (weeks 14+)
```

Weeks are illustrative. Early phases can be shorter at well-scoped
customers; the build phase frequently stretches at regulated
customers. Do not advertise fixed-week numbers to a customer; they
set expectations the engagement cannot keep.

### 2.2 Per-phase deliverables, signers, gates

For each phase, the solution lists the FDE-owned artifact, the signer
on the customer side, the transition gate, and the standards anchor.
Each artifact is deliberately small — a page or two, not a deck.

#### Phase 1 — Discovery

- **Artifact:** **Discovery memo** (≤2 pages). States the customer
  problem in the customer's language, the workflow being improved,
  the users, the current pain in observable terms (a number or a
  quote), and the three alternative framings the FDE considered.
- **Signer:** customer sponsor (usually an executive or senior line
  leader) + customer technical owner.
- **Transition gate to Scoping:** sponsor acknowledges the problem
  statement matches their intent, in writing. If the FDE cannot
  write a problem statement the sponsor endorses, the engagement
  is not yet ready to scope.
- **Standards anchor:** NIST AI RMF **Map** function — context
  identification, affected users, and intended-use framing.
- **Common pitfall:** writing the memo in model-firm-speak rather
  than customer-speak. If the memo mentions "RAG" or "agent"
  anywhere in the problem statement, it has drifted into solutioning.

#### Phase 2 — Scoping

- **Artifact bundle:**
  - **Pilot scope doc** (≤3 pages): success criteria for the pilot,
    including one hard-pass metric, two soft-pass metrics, an eval
    approach, in-scope and out-of-scope items, and the timeline
    with named gates.
  - **Role card** (exercise-02): OWN / CO-OWN / DEFER / OUT, with
    named signers per deferral.
  - **Risk and standards mapping** (one page): OWASP ML Top 10 and
    MITRE ATLAS tactics relevant to the pilot, with mitigations
    stubbed; vertical regime obligations named (HIPAA / FFIEC / GDPR
    / EU AI Act Annex III classification / FedRAMP, as applicable).
  - **Commercial letter** or design-partner agreement (owned by
    commercial ops, not the FDE, but the FDE must hold the pen on
    the technical exhibit).
- **Signer:** sponsor + technical owner + customer security/compliance
  owner on the risk mapping.
- **Transition gate to Pilot Build:** the four artifacts are signed;
  the DEFER rows have committed dates from their named owners;
  the vendor-risk packet is approved or on a tracked path to
  approval; data-rights for the pilot data are confirmed.
- **Standards anchor:** NIST AI RMF **Govern** (role card, vendor
  risk, commercial posture) and **Map** (scope, data and user
  framing).
- **Common pitfall:** writing a scope doc without a pass metric.
  "Qualitative feedback positive" is not a pass metric.

#### Phase 3 — Pilot Build

- **Artifact bundle:**
  - **Pilot repo** inside the customer's environment, or at a
    mutually acceptable boundary, with a README that points to the
    scope doc. Code is the primary deliverable; everything else
    serves this.
  - **Eval harness** with the eval set from scoping, run on every
    change (mod-107 is the deep dive; this exercise is the
    engagement-level gate).
  - **Weekly status memo** (≤1 page per week): what shipped, what
    slipped, what moved, open risks, open decisions requested. In
    the customer's working repo; not slides.
  - **Living threat model** updated as the architecture changes;
    one page, mapped to OWASP ML Top 10 / MITRE ATLAS / mod-108
    mitigations.
- **Signer (ongoing):** technical owner on the weekly; security
  owner on threat-model updates.
- **Transition gate to Pilot Validation:** the pilot meets its
  one hard-pass metric on the eval set; the threat model has no
  open P0 items; the role card's DEFER rows are green.
- **Standards anchor:** NIST AI RMF **Measure** (eval harness,
  validation of claims) and **Manage** (threat model turning into
  mitigations).
- **Common pitfall:** running the eval on a stale set that the
  sponsor has not re-signed since scoping. Re-affirm the eval set
  if the problem statement moved.

#### Phase 4 — Pilot Validation

- **Artifact bundle:**
  - **Validation report** (≤3 pages): results on the hard-pass and
    soft-pass metrics; worked examples (both successes and failures);
    residual risks; the decision the sponsor is being asked to make.
  - **User-study notes** (if end-users were in the loop): how many
    users, what tasks, what they said. No invented metrics.
  - **Operational runbook** stub for the deployed service (handed
    off in Phase 5, drafted here) — mod-110 is the deep dive.
  - **Rollback plan** — mod-109 is the deep dive; one paragraph
    here naming the rollback trigger and the rollback mechanism.
- **Signer:** sponsor + technical owner + end-user representative
  if applicable + security owner on residual risks.
- **Transition gate to Handoff:** sponsor accepts the validation
  report and commits in writing to the next phase — expansion,
  deployment, or sunsetting. "Next phase" includes "do not
  proceed" as a legitimate outcome.
- **Standards anchor:** NIST AI RMF **Measure** (validation) and
  **Manage** (rollback, residual risk register).
- **Common pitfall:** writing the validation report to argue for
  continuation. The report should be legible to a sponsor who is
  prepared to kill the pilot. Argue against yourself in it.

#### Phase 5 — Handoff / Deployment

- **Artifact bundle:**
  - **Deployment plan** (change management, rollout, rollback —
    mod-109): includes the change window, approvers, and the
    rollback drill result.
  - **Oncall and observability handoff** (mod-110): the customer
    SRE / platform team takes primary oncall; the FDE is secondary
    for a bounded period, then fully exits oncall. Named rotation,
    named runbook, named dashboards.
  - **Updated role card**: the role card from scoping is updated
    for steady state — OWN shrinks for the FDE, OWN grows for
    customer SRE and TAM; the FDE's remaining A items are
    typically "field-to-product loop" and "pilot-extension
    design" if the engagement continues.
  - **Security sign-off** on the production stack from the
    customer's AppSec/compliance owner (mod-108). This is the
    gate; without it the stack is not production.
- **Signer:** sponsor + technical owner + SRE lead + security
  owner + TAM / CSE taking relationship ownership.
- **Transition gate to Learning Loop:** customer has primary oncall
  on the deployed service; FDE is off oncall by date D; the
  security sign-off is in hand; the TAM has the account.
- **Standards anchor:** NIST AI RMF **Manage** across the board.
- **Common pitfall:** FDE remains "informally on oncall" because
  the customer team isn't ready. If the team isn't ready, don't
  hand off; if they are, let go.

#### Phase 6 — Learning Loop

- **Artifact bundle:**
  - **Field-to-product memo** (mod-111): what this engagement
    taught the central product team that should change the
    roadmap. Written as issues/tickets with the central product
    PM, not as a one-way doc.
  - **Expansion scoping** if the sponsor is contemplating a next
    pilot phase (Phase 1 restart for the new problem, not a
    continuation of this one).
  - **Reference materials for future FDE deployments** at
    similarly shaped customers (pattern notes, anti-patterns, a
    sanitized role card example).
- **Signer:** FDE's internal product owner + the central product
  PM for the field-to-product memo; sponsor for expansion
  scoping.
- **Transition gate:** none — this phase is continuous, bounded
  only by whether the engagement is active.
- **Standards anchor:** NIST AI RMF **Govern** (improving the
  organization's AI risk practices based on field learning).
- **Common pitfall:** skipping the loop because the engagement
  "shipped." Without the loop, the next engagement starts from
  scratch and the product team never improves from this pilot.

### 2.3 The deliverable table at a glance

| Phase | Primary artifact | Signer (customer) | Gate to next phase | NIST AI RMF function |
|---|---|---|---|---|
| 1. Discovery | Discovery memo | Sponsor + technical owner | Sponsor endorses problem statement | Map |
| 2. Scoping | Scope doc + role card + risk mapping + commercial exhibit | Sponsor + technical owner + security owner | Signed bundle; DEFER rows green; data rights confirmed | Govern + Map |
| 3. Pilot Build | Pilot repo + eval harness + weekly status + living threat model | Technical owner (weekly); security owner (threat model) | Hard-pass metric met; no P0 risks; DEFERs green | Measure + Manage |
| 4. Pilot Validation | Validation report + user-study notes + runbook stub + rollback plan | Sponsor + technical owner + end-user rep + security owner | Sponsor accepts; commits to next phase in writing | Measure + Manage |
| 5. Handoff / Deployment | Deployment plan + oncall handoff + updated role card + security sign-off | Sponsor + SRE lead + security owner + TAM | Customer on primary oncall; sign-off in hand | Manage |
| 6. Learning Loop | Field-to-product memo + expansion scope (if any) + reference materials | Internal product owner + central PM; sponsor on expansion | Continuous | Govern |

### 2.4 Negative-space list — what is *not* a design-partner deliverable

Write this down to resist scope creep:

- **Not a marketing case study.** A case study may come later with
  explicit customer permission; it is not a pilot deliverable.
- **Not a reference architecture for the industry.** Those live in
  Solutions Architecture, not the pilot repo.
- **Not a procurement package for other customers.** Procurement and
  productization of the pilot is downstream work owned by product
  and professional services.
- **Not a long-form academic paper.** Field-to-product memos are
  product-team-shaped documents, not whitepapers.
- **Not the customer's internal change-management program.** The
  pilot's change plan is scoped to the pilot; broader customer
  change management is the customer's job.

## 3. Validation steps

Before the engagement plan ships:

1. **Every phase has exactly one primary artifact.** Bundles are
   fine; the primary artifact is the one named at the top of the
   phase. If there is no single primary artifact, the phase is
   under-defined.
2. **Every artifact names a signer with a real identity.** No
   "customer leadership"; a person.
3. **Every transition gate is observable.** "Sponsor is happy" is
   not observable; "sponsor has signed the validation report" is.
4. **Every artifact maps to a NIST AI RMF function.** Govern, Map,
   Measure, Manage — one per cell, sometimes two. An artifact with
   no mapping is not graded.
5. **The negative-space list has ≥3 items.** Engagements without an
   explicit "no" list scope-creep by Phase 3.
6. **A kill-the-pilot path exists at every gate.** For each
   transition, there is a legitimate outcome in which the engagement
   ends here. If every path is "go forward," the plan is a sales
   funnel, not an engagement plan.
7. **Dry-run with the sponsor.** Walk the sponsor through the
   phases and ask at each gate: "if we fail this gate, what
   happens?" If the sponsor cannot name a kill outcome, the plan
   has not been understood.

## 4. Rubric / review checklist

Score 0–2 per row. 14/22 passes.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Phases are named and non-overlapping | ≤4 phases or overlapping | Named but ambiguous | Six phases (or an equivalent shape) with clean transitions |
| Primary artifact per phase | None | Some phases | Each phase has exactly one primary artifact |
| Signer named per artifact | "Customer" | Role named | Named person + role per artifact |
| Transition gate is observable | Vague | Mixed | Every gate is a written, observable condition |
| Kill-the-pilot paths exist | None | One or two | Every gate has a legitimate kill outcome |
| NIST AI RMF mapping | None | Some | Every artifact maps to Govern / Map / Measure / Manage |
| Standards-aware risk mapping in Scoping phase | Omitted | Present, shallow | OWASP ML Top 10, MITRE ATLAS, and vertical regime named in the risk-mapping artifact |
| Build phase has a weekly deliverable cadence | Absent | Monthly | Weekly status memo in the working repo |
| Validation phase can argue against the pilot | One-sided | Mixed | Validation report legible to a sponsor prepared to kill |
| Handoff phase takes the FDE off oncall by a date | Open-ended | Date exists but soft | Hard off-oncall date; backup named |
| Learning Loop has outputs for product | Missing | Informal | Field-to-product memo as issues/tickets with the central PM |
| Negative-space list present | Missing | 1–2 items | ≥3 items with redirects |

## 5. Common mistakes

- **Collapsing Discovery into Scoping.** The two phases do different
  jobs: Discovery asks "what is the problem?" and Scoping asks "what
  pilot addresses it?" Combining them produces scope docs that solve
  the wrong problem elegantly.
- **No pass metric.** The pilot's hard-pass metric is the single
  most useful artifact in the whole engagement. Without it, Phase 4
  (Validation) is just vibes.
- **Treating the weekly memo as optional.** The weekly memo is how
  the FDE stays out of "we need an update" meetings. Skipping it
  for a week means losing an entire week of alignment.
- **Treating the validation report as a sales document.** If the
  report cannot plausibly recommend "do not deploy," it is not a
  validation report; it is a sales artifact and will be read that
  way by the customer.
- **Hand-off without a date.** "We'll hand off oncall when the team
  is ready" means the FDE is still oncall at month twelve. Pick a
  date; miss it on purpose if you have to; do not avoid picking.
- **Skipping the field-to-product loop.** The pilot's learnings
  evaporate without the loop. Mod-111 is the deep dive; the pilot's
  loop artifact lives in this exercise and feeds that module.
- **Standards framing only in Phase 2.** Phase 2 is where the
  framing is introduced; Phase 3 keeps it alive via the living
  threat model; Phase 4 validates the residual risk; Phase 5 ships
  the sign-off. A plan that only names standards in Phase 2 has
  effectively opted out of them.
- **Advertising calendar dates to the customer.** Dates leak as
  commitments. Advertise *gates*; keep the dates internal; share
  only when the gate is close.
- **Confusing "design partner" with "paid implementation."** Design
  partners co-invent; the FDE accepts the mess. Implementations
  configure a known thing to a known spec; the FDE should not take
  one of those on as a design-partner engagement, and vice versa.
- **Assuming the customer's standards fluency.** Many customers
  have not fully adopted NIST AI RMF yet. The FDE's role is to
  bring the vocabulary, not to assume it. Write the risk-mapping
  artifact to be legible to a customer compliance owner who is just
  starting their AI RMF journey.

## 6. References

- **NIST AI Risk Management Framework** — Govern, Map, Measure,
  Manage functions mapped per phase in §2.3. The pilot's standards
  conformance story is built incrementally across phases; the
  framework is the spine.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — threat vocabulary
  cited in the Scoping-phase risk-mapping artifact and maintained
  through the Build-phase living threat model.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — adversarial-tactics vocabulary; used in the
  risk mapping and threat-model artifacts alongside OWASP ML Top
  10. <https://atlas.mitre.org/>
- Cross-references: exercise-01 (invariants each artifact honors),
  exercise-02 (role card is a Scoping artifact), exercise-03
  (adjacent-role hand-offs at Phase 5), exercise-05 (escalation
  calls during Build), mod-105–110 (deep dives on individual
  artifacts), mod-111 (field-to-product loop that Phase 6
  operationalizes).

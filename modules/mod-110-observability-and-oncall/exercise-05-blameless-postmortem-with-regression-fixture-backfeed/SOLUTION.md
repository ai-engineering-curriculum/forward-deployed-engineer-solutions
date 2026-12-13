# exercise-05 — Blameless Postmortem with Regression-Fixture Backfeed · Reference Solution

## 1. Solution overview

The deliverable has two tightly-linked parts:

1. A **blameless postmortem document** for each Sev1 / Sev2
   incident the exercise-04 rota closes — timeline, root causes,
   contributing factors, action items, and a decision log.
2. A **regression-fixture backfeed** — the concrete production
   evidence (traces, prompts, retrieval payloads, judge verdicts,
   HITL events) captured from the incident, converted into
   permanent fixtures in the mod-107 eval harness so the same
   failure cannot ship again silently.

Three principles separate a defensible postmortem + backfeed from
"we wrote a doc":

1. **Blameless is a structural property, not a tone.** The doc's
   structure removes the surface area for blame: name roles not
   people, describe systems not decisions-in-hindsight, and
   produce follow-up actions that change the system rather than
   admonish an operator.
2. **A postmortem that produces no fixture is an incomplete
   postmortem.** The evidence captured during triage (exercise-04)
   must leave the on-call mode and land in CI as a test the next
   deploy must pass. Otherwise the organisation has learned nothing
   mechanical.
3. **Incident narratives are regulated artifacts.** Prompts,
   completions, and retrieval payloads collected as evidence carry
   the same sensitivity classification as production telemetry
   (mod-108 exercise-01). Backfeed and storage respect it.

> This exercise consumes the incident records from exercise-04,
> the telemetry from exercise-01 / exercise-02, the SLO context
> from exercise-03, and the eval harness from mod-107 (exit-eval
> and eval-gated CI). It is the loop-closer for the module.

Primary references (official):

- **NIST SP 800-61 Rev. 2 — Computer Security Incident Handling
  Guide.** Section 3.4 "Post-Incident Activity" — the authoritative
  skeleton for lessons-learned meetings, evidence retention, and
  improvement planning.
  <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- **NIST AI Risk Management Framework — Manage function.** Manage
  4.* subcategories: tracking identified risks, continuous
  improvement, and feedback loops from incidents into controls.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10 / MITRE ATLAS.**
  Vocabulary for classifying AI-specific root causes in the
  postmortem.
  <https://owasp.org/www-project-machine-learning-security-top-10/> ·
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) the customer's evidence-retention clock applicable to incident artifacts, (b) the customer's lessons-learned-meeting SLA, (c) the current mod-107 harness interfaces this backfeed writes to. -->

## 2. Worked postmortem and backfeed implementation

### 2.1 Postmortem document structure

The template below is the one written into the pilot's VCS as
`docs/postmortems/_template.md`.

```
# PM-YYYY-NNN — <short descriptive title>

## Summary (≤3 lines)
<User-visible impact, duration, blast radius, the one-sentence cause.>

## Severity and dates
- Sev: Sev1 | Sev2
- Detected: YYYY-MM-DD HH:MM Z (how)
- Mitigated: YYYY-MM-DD HH:MM Z
- Fully resolved: YYYY-MM-DD HH:MM Z
- Postmortem meeting: YYYY-MM-DD

## Impact
- Customers affected: <tenant list>
- Requests affected: <count, window>
- SLOs impacted: <list>
- Data impact: <none | describe>
- Trust / regulatory impact: <none | describe with reference>

## Timeline (UTC, factual, roles only)
| Time | Role | Event |
|---|---|---|
| 14:02 | Automation | S1 availability burn-rate alert fired |
| 14:03 | Primary oncall | Acknowledged |
| 14:07 | Primary oncall | Classified as F-02 model-vendor snapshot shift |
| ... | ... | ... |

## Root cause(s)
<Factual, mechanism-level, systems-and-interfaces. No "operator
should have." Identify the *conditions* that let the failure
occur or progress.>

## Contributing factors
<Partial failures, latent defects, unlucky coincidences, gaps in
observability, missing tests.>

## What went well
<Named structural things: a working runbook, a correct kill
switch, a drill that paid off. Not individuals.>

## What was hard
<Structural pain points: ambiguous dashboard, missing attribute,
alert fatigue, unclear ownership. Not individuals.>

## Action items
| ID | Action | Type | Owner | Due | Links |
|---|---|---|---|---|---|
| AI-1 | Add regression fixture for the failing prompt family | Prevent | FDE | +7d | mod-107 harness PR |
| AI-2 | Pin provider snapshot id in canary gate | Detect | SRE | +14d | mod-109 gate |
| AI-3 | Add OTel attribute X to tool span | Observe | FDE | +14d | mod-110 ex-01 |
| AI-4 | Update runbook F-02 step 3 for new indicator | Respond | FDE | +7d | mod-110 ex-04 |
| AI-5 | Reach out to provider support with evidence bundle | Mitigate | Vendor product | +2d | ticket id |

## Decision log (verbatim from IC)
<Timestamped decisions with reasoning and reversibility, copied
from exercise-04 §2.7.>

## Evidence links
- Incident bundle (write-once): <URI>
- Representative trace_ids: <list>
- Guardrail counter deltas: <link>
- Collector slice: <link>
- Regression fixtures added: <mod-107 PRs>

## Classification tags
- Failure mode: F-02
- OWASP ML category: <or n/a>
- MITRE ATLAS techniques: <or n/a>
- Affected pilot: U-02
- Affected models / prompts / retrievers: <list>

## Reviewers
- Facilitator: <role>
- Business owner: <role>
- Customer representative: <role>
- Sign-off date: YYYY-MM-DD
```

Three rules enforce blamelessness in the structure:

- **Timeline references roles, not people.** "Primary oncall"
  not "Alice." This is deliberate and non-negotiable.
- **Root cause names conditions, not choices.** "The canary
  gate did not read `gen_ai.response.model` so a snapshot shift
  was invisible to rollout" — not "we should have checked more
  carefully."
- **Every action item has a type.** Prevent / Detect / Observe /
  Respond / Mitigate. If every action item is "Train the team
  better," the document has failed.

### 2.2 Blameless meeting mechanics

- **Facilitator is not the incident commander** and not the
  primary oncall. Different role; shared across the pilot.
- **Meeting is scheduled within 5 business days** of close; the
  facilitator posts the draft 48 h before so reviewers can
  attach questions.
- **Attendees:** facilitator, IC, primary oncall (both sides if
  shared handling), business owner, customer representative,
  anyone the draft names by role. Keep attendance minimal and
  honest; large rooms silence engineers.
- **Ground rules at the top of the meeting:**
  - We describe systems and interfaces, not individuals.
  - Hindsight is not evidence.
  - No new action items belong to anyone who is not in the room
    unless their manager has agreed in writing.
- **Deliverables leave the meeting:** finalized doc, agreed
  action items with owners and due dates, and the fixture-
  backfeed plan from §2.3.

### 2.3 Regression-fixture backfeed (the technical half)

This is the loop that turns an incident into a durable guard.
The target is the mod-107 eval harness; the artifact is a
fixture that would have failed when the incident occurred and
that will fail again if the regression recurs.

#### 2.3.1 What to capture during the incident

The exercise-04 primary writes the evidence bundle at triage
time, not after. Contents:

```
incident-bundle/<PM-ID>/
├── bundle.json                      # manifest with ids and timestamps
├── traces/                          # one file per captured trace_id
│   └── trace-<id>.json              # OTLP JSON export
├── prompts/
│   ├── before/                      # pre-incident, matched-pair example
│   └── during/                      # the incident examples
├── retrieval/
│   ├── before/                      # retriever payloads and scores
│   └── during/
├── judgments/
│   ├── before/                      # mod-107 judge verdicts on pairs
│   └── during/
├── guardrail-events.jsonl           # app.guardrail.decision events in window
├── hitl-events.jsonl                # app.hitl.decision events in window
└── notes.md                         # IC narrative and hypotheses
```

Capture is automated where possible: the "capture evidence"
button on the dashboard filters by time and tenant and produces
this layout. For data under the §2.5 sensitivity rules, the
bundle is written to a write-once, customer-residency bucket.

#### 2.3.2 Fixture extraction

For each captured trace, produce **at least one** fixture in the
mod-107 harness:

- **Pair fixtures** (preferred) — two prompts (before / during)
  that share retrieval context but diverge on model response.
  The eval harness computes a pair-wise verdict.
- **Groundedness fixtures** — a prompt + retrieved context + the
  grounded answer; the harness checks that the production system
  produces an equivalent answer.
- **Safety fixtures** — an injection or policy-adjacent prompt
  with the expected guardrail decision as the oracle.
- **Cost fixtures** — a prompt family with an upper-bound token
  count; the harness fails when a model change breaks the bound.

Fixture metadata in the harness:

```yaml
# mod-107/harness/fixtures/F-02-snapshot-shift-2026Q4.yaml
id: F-02-snapshot-shift-2026Q4
origin:
  incident: PM-2026-013
  classification: F-02
  captured: 2026-11-18
owner: fde@team
expected_oracle:
  type: groundedness
  value: PASS
  judge_model: <pinned judge version>
sensitivity:
  class: internal-regulated
  retention: 365d
materials:
  prompt: ./materials/prompt.md
  retrieval: ./materials/retrieval.jsonl
  gold_answer: ./materials/gold.md
```

Each fixture carries its originating incident id, which is how
the organisation audits "every incident produced a fixture."

#### 2.3.3 Gating

Mod-107's eval-gated CI runs the backfilled fixture on every
model/prompt/retriever change. The relevant rule:

- Any model/prompt/retriever change that fails a fixture born of
  a Sev1/Sev2 incident is blocked by default; the CI gate
  requires a named override with a reason, and the override is
  logged (mod-108 exercise-01 §2.7).
- Fixtures older than N months receive a re-review ticket; stale
  fixtures either get re-validated, demoted to informational, or
  retired with a reason.

#### 2.3.4 Sensitivity and retention

Incident bundles inherit the pilot's data classification:

- **Written to the customer's residency region** (mod-110
  exercise-02 §2.4). The vendor-side metadata-only copy
  contains counts and ids, never bodies.
- **Access by break-glass** only (exercise-02 §2.5). Postmortem
  attendees that need body contents follow the same procedure.
- **Retention clocks from the DPA** (mod-108 exercise-04). An
  automated job purges beyond the clock and records the purge.

### 2.4 Worked postmortem — one abbreviated example

For context and realism; condensed.

```
# PM-2026-013 — Groundedness regression after provider snapshot shift (F-02)

## Summary
Over 2026-11-18 11:40–17:05 CET, groundedness on U-02 contract summaries
dropped from ~0.94 to ~0.71 on the sentinel set, breaching the S4 SLO
in the 28-day window. Root cause: the provider silently rolled
`gpt-4o-mini` to a new snapshot; no canary gate caught it.

## Severity and dates
- Sev2
- Detected: 2026-11-18 11:52 CET (S4 burn-rate alert)
- Mitigated: 2026-11-18 12:21 CET (pin to prior snapshot)
- Fully resolved: 2026-11-19 09:00 CET (monitoring stable)

## Impact
- Tenant: U-02 only
- 1,134 contract summaries re-reviewed; 91 required rework
- S4 budget consumed: 62% of 28-day
- No data impact; no regulatory impact

## Root cause
The pilot deploys call `gen_ai.request.model = "gpt-4o-mini"`. The
provider rolled `gpt-4o-mini` from snapshot `...-2024-07-18` to
`...-2026-11-15`. Our canary gate compared metrics across tenants
but did not key on `gen_ai.response.model`, so the shift was
invisible to the gate even though the response-model attribute was
emitted on every span.

## Action items
| AI-1 | Add F-02 fixture pair (pre/post snapshot) to mod-107 | Prevent | FDE | +7d |
| AI-2 | Canary gate keys on `gen_ai.response.model` change detection | Detect | SRE | +14d |
| AI-3 | Pin `gen_ai.request.model` to snapshot id on all tenants | Prevent | FDE | +14d |
| AI-4 | Add "snapshot change" indicator to oncall dashboard | Observe | SRE | +7d |
| AI-5 | Runbook F-02 updated with the new indicator | Respond | FDE | +7d |
| AI-6 | Vendor support ticket with response-id pairs | Mitigate | PM | +2d |

Evidence: traces (10), guardrail deltas, mod-107 fixtures added (PR
#4821).
```

### 2.5 Operating cadence and governance

- **Weekly incident review.** Rota + facilitator run through
  open action items and newly closed incidents. Items that slip
  past their due date are called out; owners can escalate or
  reclassify.
- **Monthly trends review.** Facilitator presents incident
  volume, failure-mode mix (F-IDs), MTTD / MTTR, and the state
  of the fixture corpus (new / stale / retired). The business
  owner attends; patterns inform mod-111 field-to-product.
- **Quarterly backfeed audit.** Sample incidents from the last
  quarter; confirm each produced a fixture and that the fixture
  exists, runs, and fails on a reintroduced regression. This is
  the standard SOC 2 Processing Integrity evidence for an AI
  product (mod-108 exercise-01 §2.3 optional TSC).

### 2.6 Communications and public-facing write-ups

- **Customer-facing summary.** For every Sev1 the customer
  receives a written summary within the DPA's committed window.
  It is a redacted view of the postmortem; it names roles,
  impact, and action items, not internal engineers.
- **Industry-facing write-ups** (if the customer and vendor
  both agree). Sanitize to classification. Do not publish prompt
  content, retrieval payloads, or model internals; publish the
  mechanism and the fix.

### 2.7 Non-goals

The postmortem is explicitly **not**:

- A performance review input. If a shift is problematic, it goes
  to the manager line, not the postmortem.
- A design document. If the fix is complex, the action item
  points at a design doc and tracks its completion.
- A compliance deliverable. The signed, dated artifact *becomes*
  evidence (mod-108 exercise-01), but writing for the auditor
  distorts the write-up.

## 3. Validation steps

Before the postmortem is accepted:

1. **Timeline cites roles only.** Grep for names; replace with
   roles.
2. **Root cause is mechanism-level.** It names a system, an
   interface, an interaction — not a decision in hindsight.
3. **At least one fixture was backfed to mod-107.** PR linked,
   fixture runs green on fixed code and red on reintroduced
   regression (unit test for the test).
4. **Every action item has owner + due + type.** No "TBD."
5. **Decision log is complete.** Every decision from the IC's
   live log is present and reasoned.
6. **Sensitivity respected.** Body content links go through the
   break-glass procedure; the vendor-side copy carries no
   bodies.
7. **Customer summary sent within DPA SLA.** Timestamped and
   acknowledged.
8. **Meeting held with facilitator, not the IC.** Attendance
   recorded.
9. **Retention clocks applied.** The automated purge is enabled
   for this bundle.
10. **Monthly / quarterly rollups updated.** The trend dashboard
    picks up this postmortem.

## 4. Rubric / review checklist

Score 0–2 per dimension; 22/30 passes before customer closure.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Blameless by structure (roles, not names) | Names used | Mixed | Roles only, enforced |
| Root cause is mechanism-level | "Human error" | Narrative | Systems/interfaces, specific |
| Action items typed (P/D/O/R/M) | Untyped | Some typed | All typed, balanced |
| Fixture backfed to mod-107 | None | Fixture exists, untested | Fixture exists + test-of-test passes |
| Decision log preserved verbatim | Missing | Partial | Complete, timestamped |
| Evidence bundle written during incident | After the fact | Partial | Automated capture |
| Sensitivity and residency honored | Bodies in SaaS | Partial | Customer-region write-once |
| Retention clock applied | None | Manual | Automated purge recorded |
| Facilitator distinct from IC | Same person | Occasional | Rotating facilitator |
| Customer summary cadence | Missed | Met once | Met every Sev1 |
| Trend review live | None | Monthly ad hoc | Monthly + quarterly audit |
| Stale-fixture lifecycle | None | Ad hoc | Re-review / retire with reason |
| Classification tags (F-ID, OWASP, ATLAS) | Missing | Partial | Complete, machine-readable |
| Linked to exercise-04 incident record | Missing | Hyperlink | Bidirectional link + status |
| Reads as blameless under hostile reading | Clearly blaming | Mixed | Passes an external blameless review |

## 5. Common mistakes

- **Writing the postmortem in the voice of the IC.** It is a
  shared document; one voice masks contributing factors from
  other roles.
- **"Train the operator better" as an action item.** This is the
  tell of a non-blameless process; replace with a system change.
- **No fixture.** The most common gap; without it, the next
  provider roll or prompt regression happens unobserved.
- **Fixture without a sensitivity classification.** Risks a
  secondary data incident when the fixture is reused in a demo.
- **Fixture that only tests the specific tokens.** Brittle.
  Prefer family-level pairs so a semantically equivalent
  regression still fires.
- **Omitting the customer summary.** The DPA is a contract; the
  summary is the evidence.
- **Postmortem signed by a single owner.** Shared pilots need
  shared sign-off; one-sided sign-off invites disputed history.
- **Backfed fixture not gated in CI.** It then exists as
  documentation, not as a test. Gate it (mod-107 + mod-109).
- **Mixing postmortem and performance review.** Breaks
  blamelessness; drives silence in future incidents.
- **Reopening the incident to fit a tidy narrative.** The
  postmortem documents what happened, not what reads cleanly in
  a summary.

## 6. References

- **NIST SP 800-61 Rev. 2 — Computer Security Incident Handling
  Guide, §3.4 Post-Incident Activity.** Source of the lessons-
  learned meeting, evidence-retention, and improvement-planning
  structure used in §2.1 and §2.2.
  <https://csrc.nist.gov/pubs/sp/800/61/r2/final>
- **NIST AI Risk Management Framework — Manage function.**
  Manage 4.* subcategories anchor the feedback loop from
  incidents into controls (fixture backfeed).
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy used in
  §2.1 classification tags.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Technique-id vocabulary used in classification
  tags for adversarial events.
  <https://atlas.mitre.org/>
- **Google SRE Book — Postmortem Culture.** The structural view
  of blamelessness referenced in §2.1 and §2.2.
  <https://sre.google/sre-book/postmortem-culture/>
- Companion exercises: exercise-01 (telemetry captured in the
  incident bundle), exercise-02 (dashboards and break-glass the
  postmortem reads), exercise-03 (SLOs the postmortem explains
  the breach of), exercise-04 (incident records and evidence
  bundle creation).
- Companion modules: mod-107 (eval harness fixtures land in);
  mod-108 exercise-01 (evidence packet the postmortem lives
  inside); mod-108 exercise-04 (DPA notification and retention
  obligations); mod-109 (CI/CD gates that read the backfed
  fixtures); mod-111 (field-to-product loop that aggregates
  postmortem trends).

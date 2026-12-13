# exercise-05 — Customer-Side Admin Dashboards and SME Training · Reference Solution

## 1. Solution overview

The deliverable has two parts:

1. **Information architecture for a customer-side admin dashboard**
   split across three audiences — IT admin, domain lead / SME, and
   compliance / risk owner — each with its own pages, widgets, data
   sources, retention windows, RBAC, and export formats.
2. **A SME training curriculum** spanning day-0 onboarding,
   first-month in-flight enablement, and steady-state cadence, with
   named artifacts (triage SOP, prompt-change intake, release-note
   template, acceptance-test checklist) that make SME oversight
   auditable rather than ceremonial.

Three principles separate a useful admin-and-enablement surface
from a generic "AI admin console":

1. **One surface per audience.** IT admins, domain SMEs, and
   compliance owners have different jobs, different data, and
   different tolerances for detail. A single catch-all dashboard
   pleases nobody and leaks information across role boundaries.
2. **Dashboards are the mouth of the field-to-product loop.** Every
   widget that shows a problem must be one click from the artifact
   that fixes it — a rubric change request, a prompt change
   request, an incident ticket, or a release-approval decision.
   If the dashboard surfaces pain without a path to resolution, it
   is monitoring theater.
3. **SME sign-off is a gate, not a courtesy.** Release promotion
   (exercise-04) and progression gates (exercise-03) must flow
   through an approval queue the SME sees, owns, and can refuse,
   with the refusal captured as audit evidence. "Meaningful human
   oversight" under the EU AI Act is only meaningful if the human
   has the information, the authority, and the record.

> This exercise builds the **customer-facing control surface and
> enablement program** that make the rest of mod-109 operable by
> the customer. It is distinct from the internal release pipeline
> (exercise-04), the progression-gate design (exercise-03), the
> feature-flag plane (exercise-02), and the deployment topology
> (exercise-01). The dashboards *read* telemetry from mod-110
> observability and *write* approvals and feedback back into
> mod-111 field-to-product loops.

<!-- needs-research: confirm exact EU AI Act article number governing "human oversight" for high-risk AI systems (commonly cited as Article 14) and its consolidated-text location before customer delivery. -->

## 2. Worked answer and implementation

### 2.1 Audience split (who the surface is for, and why three not one)

| Audience | Primary job on the surface | Representative decisions | Blast radius of a bad decision |
|---|---|---|---|
| **IT admin** | Keep access, cost, and health boundaries intact | Add/remove user, assign role, rotate key, set budget cap, respond to health alert | Tenant-wide outage, overspend, access regression |
| **Domain lead / SME** | Keep output quality high; curate prompts and rubrics | Triage flagged output, request prompt or rubric change, approve release, override a model decision | Customer-facing quality incident, missed regression, unsafe pattern shipped |
| **Compliance / risk owner** | Keep the system audit-defensible | Approve material release, export audit log, sign model-card diff, accept residual risk | Regulatory exposure, failed audit, customer-side incident with no trail |

Three audiences, three surfaces. They share telemetry; they do not
share pages. Tenant admins should not see rubric debates; SMEs
should not see key material; compliance owners should not have
operational toggles. RBAC enforces the split; information
architecture makes the split obvious before RBAC has to.

### 2.2 Information architecture (pages × widgets × data × RBAC)

```
admin-surface/
├── /it-admin/
│   ├── users-and-roles              # provisioning, SCIM state, role matrix
│   ├── sso-and-identity             # IdP binding, MFA posture, JIT rules
│   ├── audit-log                    # tenant-scoped; filter + export
│   ├── cost                         # per-tenant / per-workflow spend
│   ├── health                       # SLOs, error budget, incident ticker
│   └── settings                     # retention windows, egress toggles
├── /sme/
│   ├── quality                      # eval scores, regressions, drift
│   ├── feedback-triage              # thumbs, escalations, SME overrides
│   ├── sample-reviews               # curated recent outputs with context
│   ├── prompts-and-rubrics          # pinned versions, change requests
│   ├── release-notes                # what shipped, by whom, on what date
│   └── release-approval-queue       # pending promotions awaiting sign-off
└── /compliance/
    ├── data-contract-telemetry      # residency, retention, sub-processor use
    ├── release-approvals-history    # decisions, approvers, timestamps
    ├── audit-log-export             # signed bundles, hash manifest
    ├── model-card-changes           # diff view with sign-off
    └── risk-register                # residual risks, review dates
```

Each page has a one-paragraph header that states its purpose, its
data freshness, and who can see it. Every table and chart carries
an "as-of" timestamp and a link to the source system.

#### 2.2.1 IT-admin surface — widgets, data, RBAC

| Page | Widget | Source | Freshness | RBAC (read) | RBAC (write) | Export |
|---|---|---|---|---|---|---|
| users-and-roles | User list with role, SSO status, last-active | IdP + app DB | Near-real-time (<1 min) | `tenant_admin` | `tenant_admin` | CSV |
| users-and-roles | Role matrix (role → permission) | App config | On change | `tenant_admin` | vendor only | PDF |
| sso-and-identity | IdP metadata, MFA coverage % | IdP | Daily | `tenant_admin` | `tenant_admin` | — |
| audit-log | Who did what to which object | OTel → warehouse | <5 min | `tenant_admin`, `compliance` | — | CSV, JSON, signed `tar.gz` |
| cost | Spend by workflow / by model / by tenant unit | Metering → warehouse | Hourly rollup, daily close | `tenant_admin`, `compliance` | `tenant_admin` (budgets) | CSV |
| health | SLOs, error budget burn, incident ticker | mod-110 SLO store + incident manager | Near-real-time | `tenant_admin`, `sme`, `compliance` | — | — |
| settings | Retention windows, egress toggles | App config | On change | `tenant_admin` | `tenant_admin` | — |

Cost deserves a note. Per-tenant cost **must** include sub-processor
spend (model API, vector store, evaluator-as-LLM). A cost dashboard
that stops at the vendor's own fees is a common anti-pattern and
makes the customer's FinOps conversation impossible.

#### 2.2.2 SME surface — widgets, data, RBAC

| Page | Widget | Source | Freshness | RBAC (read) | RBAC (write) | Export |
|---|---|---|---|---|---|---|
| quality | Task-volume × outcome distribution (success / low-confidence / HITL / failure) | OTel traces + outcome labels | Hourly | `sme`, `compliance` | — | CSV |
| quality | Eval score trend per workflow | mod-107 eval store | Per release + daily | `sme`, `compliance` | — | CSV |
| quality | Regressions since last release | mod-107 eval store diff | Per release | `sme`, `compliance` | — | CSV |
| quality | Drift signals (input / output / retrieval) | mod-110 drift monitors | Daily | `sme` | — | — |
| feedback-triage | Feedback funnel: thumbs → escalations → SME overrides → change requests | App feedback log | Near-real-time | `sme` | `sme` (triage state) | CSV |
| sample-reviews | Stratified sample of recent outputs (success, low-confidence, failure) with trace link | OTel + sampler | Daily refresh | `sme` | `sme` (labels) | CSV |
| prompts-and-rubrics | Currently pinned prompt / rubric versions; change ledger | Prompt registry (mod-104) | On change | `sme`, `compliance` | `sme` (request) | diff |
| release-notes | Release history: what, when, who approved, eval delta | Release pipeline (exercise-04) | Per release | `sme`, `compliance` | — | Markdown |
| release-approval-queue | Pending promotions with eval delta, risk note, approver assignment | Release pipeline (exercise-04) | Near-real-time | `sme`, `compliance` | `sme` (approve/reject) | Signed JSON |

The **feedback funnel** is the loop into mod-111. Each thumbs-down
has a one-click path: "Request prompt change" (uses the intake
template from §2.5), "Request rubric change" (attaches sample
outputs), or "Open incident" (routes to mod-110 on-call). Captured
on the dashboard; captured with the trace; never captured in
email.

#### 2.2.3 Compliance surface — widgets, data, RBAC

| Page | Widget | Source | Freshness | RBAC (read) | RBAC (write) | Export |
|---|---|---|---|---|---|---|
| data-contract-telemetry | Region map of request processing; retention posture; sub-processor touches | OTel + policy engine | Daily | `compliance` | — | CSV, PDF |
| release-approvals-history | Immutable list of release decisions with approver, eval delta, risk note | Release pipeline + approvals store | Append-only | `compliance` | — | Signed `tar.gz` |
| audit-log-export | Tenant-scoped signed bundles with hash manifest | Audit log store | On demand | `compliance` | `compliance` (export) | Signed `tar.gz` |
| model-card-changes | Diff view of model-card updates with sign-off record | Model registry | On change | `compliance`, `sme` | `compliance` (sign) | PDF |
| risk-register | Residual risks from exercise-02 compliance matrix with review dates | Risk register store | Weekly | `compliance` | `compliance` | CSV |

### 2.3 Data sources and freshness (what's real-time, daily, weekly)

The dashboards do not query production services directly. Data
flows:

```
Production  ──►  OTel (traces, metrics, logs)  ──►  Warehouse  ──►  Dashboard API  ──►  UI
                                                      ▲
                                              Metering & eval stores
                                              Prompt / model registry
                                              Approvals store
                                              Risk register
```

See mod-110 for the observability contracts this pipeline relies on
(OpenTelemetry semantic conventions, SLO definitions, incident
schema). OpenTelemetry documentation:
<https://opentelemetry.io/docs/>.

Freshness tiers:

| Tier | Latency | Examples | Rationale |
|---|---|---|---|
| **Real-time (<1 min)** | Streamed | Health ticker, release-approval queue, user list | Operational decisions can't wait for a nightly rollup |
| **Near-real-time (<5 min)** | Streamed with batch rollup | Audit log, feedback funnel | High signal, moderate cost |
| **Hourly** | Batch | Task-volume × outcome, cost rollup intraday | Dashboards readable without re-rendering on every event |
| **Daily** | Batch | Drift signals, sample reviews, data-contract telemetry, SSO coverage | Analytical, not operational |
| **Per release** | Event-triggered | Eval score, regressions, release notes | Aligned with release cadence (exercise-04) |
| **Weekly** | Batch | Risk-register review state | Governance cadence |
| **On demand** | Query-time | Audit-log export bundles | Exports are rare, expensive, and signed |

Retention windows differ from freshness and must be stated per
widget. A representative default:

| Data class | Retention | Export format on expiry |
|---|---|---|
| Audit log | 1 year hot, 7 years cold | Signed `tar.gz` on expiry |
| Traces (full detail) | 30 days | Aggregates retained |
| Eval runs | 2 years | CSV |
| Approvals history | 7 years | Signed `tar.gz` |
| Model cards and diffs | Lifetime of model + 2 years | PDF archive |

Retention is a customer-tunable setting on the IT-admin surface
and a reported value on the compliance surface. The two must
agree; dashboards that let admin lower retention silently are a
compliance-surface failure.

### 2.4 Release-approval workflow (how the gate works on the surface)

Promotion from staging to production (exercise-04) and progression
gates between pilot phases (exercise-03) both land in the SME
release-approval queue. The queue row carries:

- Candidate version and diff vs pinned production
- Eval delta: per-workflow scores, regressions flagged, red-team
  summary (mod-107)
- Change notes (links to prompt/rubric diffs)
- Data-contract telemetry delta (any new sub-processor touch?)
- Risk note from compliance (if any residual risk is material)
- Approver assignment (`sme` by default; `compliance` co-sign for
  material releases)

Actions available:

- **Approve** — writes an immutable approval record (approver,
  timestamp, version, eval delta hash, comment).
- **Request changes** — routes back to the engineering team with a
  structured note; the candidate stays in the queue.
- **Reject** — closes the candidate; must carry a reason that goes
  into the risk register if the reason is a compliance concern.

Approvals are the primary audit artifact for "meaningful human
oversight." They are exported on the compliance surface as a
signed bundle. See EU AI Act human-oversight obligations
<!-- needs-research: confirm Article 14 text and consolidated-text URL before customer delivery -->.

### 2.5 SME training curriculum (onboarding → in-flight → steady-state)

Training is **not** slide-decks. Each session has a learning
objective, a hands-on exercise, and a produced artifact the SME
keeps.

#### Phase 1 — Day-0 onboarding kit (self-serve, <2 hours)

Handed to the SME before the live workshop.

| Artifact | Purpose | Format |
|---|---|---|
| Welcome and role charter | What the SME is accountable for and what they are not | 1-page Markdown |
| Dashboard tour (annotated) | Named screenshots of each page with "what to look at first" | PDF |
| Glossary | eval, rubric, prompt version, pin, promotion, HITL tier, drift | 1-page Markdown |
| Day-0 exercise | Log in, approve a sandboxed release candidate, triage a seeded flagged output, request a prompt change (sandbox) | Scripted walkthrough |

#### Phase 2 — Two-hour live workshop (end of day-0)

| Minute | Session | Learning objective | Hands-on |
|---|---|---|---|
| 0–15 | Intro + role charter | SME knows what sign-off means and does not mean | Read and sign the charter |
| 15–45 | Dashboard deep-dive | SME can locate quality, feedback, approvals, release notes | Guided tour on live data |
| 45–75 | Triage walkthrough | SME applies the triage SOP to three live-ish examples | Produces three triage decisions |
| 75–100 | Prompt-change intake walkthrough | SME writes a prompt-change request end-to-end | Produces one intake ticket |
| 100–120 | Release-approval walkthrough | SME approves/rejects a staged release candidate with eval-delta evidence | Produces one approval record |

#### Phase 3 — First-month in-flight enablement

Weekly 45-minute **rubric-review** session for four weeks. FDE
runs it; SME drives.

| Week | Focus | Produced artifact |
|---|---|---|
| 1 | Review the last week's feedback funnel; discuss any thumbs-down patterns | Updated triage SOP exceptions |
| 2 | Walk the rubric; propose one refinement based on sample-review disagreements | Rubric change request |
| 3 | Review one release-candidate end-to-end; practice the approve/reject decision | Annotated release-note template |
| 4 | Retrospective: what's been noisy, what's missing on the dashboard | Dashboard change requests + enablement plan update |

#### Phase 4 — Steady-state rhythm

| Cadence | Session | Owner | Produced artifact |
|---|---|---|---|
| Monthly (45 min) | Release review — the month's releases, their eval deltas, any post-release incidents | SME (chairs); FDE (supports) | Monthly release-review minutes |
| Quarterly (2 hours) | Rubric refresh — formal review of the rubric vs the last quarter's SME overrides and escalations | SME + FDE + Compliance | Rubric diff, model-card update, risk-register review |
| Quarterly (30 min) | Feedback funnel audit — are any categories of feedback not reaching the fix side? | SME + FDE (mod-111 owner) | Field-to-product loop health report |
| Annually | Charter and role review; residual-risk acceptance | SME + Compliance | Signed charter |

### 2.6 Training artifacts (templates the SME uses after training ends)

Four artifacts, kept small, kept templated.

#### 2.6.1 Triage SOP — "how to triage a flagged output"

```
1. Open the item from the feedback-triage queue.
2. Read the trace: input, retrieved context, model output, HITL path.
3. Classify in one of:
   a. Correct (feedback was wrong) — label, close, note why
   b. Wrong, data-contract issue — route to compliance surface
   c. Wrong, retrieval issue — route to retrieval team (mod-105)
   d. Wrong, prompt issue — open prompt-change request (2.6.2)
   e. Wrong, rubric issue — open rubric-change request
   f. Wrong, model issue — note for next model review
   g. Potential incident — open incident (mod-110)
4. Set a review date if the resolution is not immediate.
5. Attach the trace ID to the ticket.
```

#### 2.6.2 Prompt-change intake template

```
Title:
Workflow affected:
Current pinned prompt version:
Observed problem (one paragraph):
Sample outputs (3+ trace IDs):
Proposed change (plain-language):
Eval rubric this should improve on:
Risk if deployed and wrong:
SME requesting:
Date:
```

The template lands as a ticket in the engineering backlog with the
`prompt-change` label; the SME surface shows the ticket's state.

#### 2.6.3 Release-note to SME template

```
Release:        <version>
Date:           <date>
Workflows:      <list>
What changed:
  - Prompt: <diff summary with link>
  - Rubric: <diff summary with link>
  - Model:  <model/version change, if any>
  - Data:   <retrieval/index change, if any>
Eval delta:
  - <workflow>: <before> → <after>, regressions: <list or 'none'>
Red-team summary:
  - <one line; link to full>
Data-contract delta:
  - <any new sub-processor touch, residency change, retention change>
Rollback plan:
  - <who, how, time>
Approver asks:
  - <explicit questions the SME must answer before approving>
```

#### 2.6.4 Acceptance-test checklist for a new release

```
[ ] Eval scores reviewed; regressions explained
[ ] Red-team summary reviewed
[ ] Data-contract delta reviewed (or none)
[ ] Rubric change (if any) reviewed and signed
[ ] Model-card diff (if any) reviewed and signed
[ ] Sample-review spot-check on 5+ outputs against candidate
[ ] Rollback plan readable and timeboxed
[ ] Approval recorded via the queue, not out-of-band
```

### 2.7 Role in change management (how SME sign-off becomes audit evidence)

The approval queue is the hinge. Release promotion (exercise-04)
cannot proceed without a queue record; progression between
pilot phases (exercise-03) cannot proceed without a queue record.
Each record is immutable, signed, and exported on the compliance
surface.

That record — approver identity, timestamp, eval delta hash,
candidate version, comment — is the artifact the customer's
compliance owner hands to an auditor to show that human oversight
was meaningful: the SME had the information (eval delta, risk
note, red-team summary), the authority (approve / request changes
/ reject), and the record (signed, retained, exportable). This
maps directly to EU AI Act human-oversight obligations for
high-risk AI systems
<!-- needs-research: confirm Article 14 article number and consolidated-text URL at pilot signoff -->
and to NIST AI RMF **Govern** and **Manage** functions
(<https://www.nist.gov/itl/ai-risk-management-framework>). For
GenAI-specific risks that must surface on the release-approval
queue's risk note, see NIST AI 600-1
(<https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>).

### 2.8 Field-to-product loop (how feedback becomes a shipped change)

The dashboard is one end of the mod-111 loop. The round trip:

```
SME sees a flagged output on /sme/feedback-triage
      │
      ▼
SME triage SOP (§2.6.1) classifies it
      │
      ├── prompt issue   ─► intake ticket (§2.6.2) ─► backlog ─► next release candidate
      ├── rubric issue   ─► rubric-change request ─► rubric diff ─► next quarterly refresh
      ├── eval gap       ─► eval update (mod-107)   ─► eval store ─► next release
      ├── retrieval      ─► retrieval ticket (mod-105)
      ├── data contract  ─► compliance surface (exercise-02 / exercise-04 of mod-108)
      └── incident       ─► mod-110 on-call
      │
      ▼
Release candidate carries the fix, shows up on /sme/release-approval-queue
      │
      ▼
SME approves (or rejects), record exported on /compliance/release-approvals-history
      │
      ▼
Release notes (§2.6.3) close the loop back to the SME's release-notes page
```

Every branch of that tree must be visible on the dashboard. A
feedback funnel that shows volume but hides whether volume became
fixes is the most common failure mode of this surface; the funnel
widget should show thumbs-down → triaged → change-requested →
shipped counts so the SME sees whether their feedback actually
moved product.

See exercise-01 of mod-111 (field-to-product intake) for the intake
contract this feeds, and MITRE ATLAS
(<https://atlas.mitre.org/>) and OWASP Machine Learning Security
Top 10
(<https://owasp.org/www-project-machine-learning-security-top-10/>)
for the adversarial-feedback categories the SOP must not mis-triage
as mere quality issues.

### 2.9 Cross-tenant and least-privilege boundaries

The admin surface is tenant-scoped. Every query carries a tenant
filter enforced at the API, not the UI. Vendor-side support users
operating across tenants (for example to help an SME debug) use a
separate, audited "support console" that is not the customer-facing
surface. A customer-facing admin surface that exposes vendor-global
data is the most serious anti-pattern in this exercise.

Shared-responsibility note: user-and-role data is the customer's
IdP's source of truth; the dashboard renders state but does not
own it. SSO binding changes happen in the IdP; the dashboard
reflects them within a bounded sync window. State the window
explicitly on the page.

## 3. Validation steps

Before the admin surface and training program go live with a pilot:

1. **Every widget has an owner, a source, a freshness tier, a
   retention window, and an RBAC read/write pair.** Walk the tables
   in §2.2; any blank cell is a gap.
2. **Audience split is enforced by RBAC, not by UI hiding.** Attempt
   to GET an SME-only page as an `it_admin` role; the API must
   refuse. Hiding links is not enforcement.
3. **The queue is wired to the release pipeline.** Attempt to
   promote a release candidate from exercise-04 without a queue
   approval record; the pipeline must refuse.
4. **The feedback funnel widget shows the whole funnel, not just
   the top.** Count `thumbs_down`, `triaged`, `change_requested`,
   `shipped`; if any number is missing, the loop is unobservable.
5. **Cost dashboard includes sub-processors.** Reconcile the
   per-tenant cost total against the vendor invoice and the model
   API invoice; if they do not match, the widget is undercounting.
6. **Audit-log export produces a signed bundle with a hash
   manifest.** Re-verify the signature and the hash of each file;
   any mismatch is a release blocker.
7. **Cross-tenant isolation holds.** Issue a request bearing
   tenant A's token for tenant B's data; the API must refuse and
   log the attempt in tenant B's audit log, not tenant A's.
8. **SME onboarding checklist is produced artifacts, not
   attendance.** The day-0 exercise outputs (triage decision,
   intake ticket, approval record) exist in the system under the
   SME's identity before the workshop ends.
9. **Monthly release-review minutes and quarterly rubric-refresh
   notes exist for the previous cadence.** Absence means the
   steady-state rhythm has broken.
10. **Model-card diffs are co-signed by SME and compliance.** Any
    diff in the model-card-changes widget without both signatures
    is an audit gap.
11. **Data-retention window declared on the compliance surface
    agrees with the value set on the IT-admin settings page.**
    Divergence is a silent-downgrade bug.
12. **The approval record format is machine-verifiable.** Pull one
    record; schema-validate it against the published schema; it
    must round-trip through the signed export without losing
    fields.

## 4. Rubric / review checklist

Score 0–2 per dimension. 13/18 passes before pilot rollout.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Audience-split clarity | One dashboard for all | Pages split but widgets leak | Three surfaces, enforced split, charters per role |
| RBAC enforcement | UI hiding only | API checks, no cross-tenant test | API-enforced, cross-tenant tests in CI |
| Feedback loop closure (mod-111) | Volume only | Volume + triage state | Full funnel (thumbs → triaged → shipped), round-trip visible |
| Release-approval workflow | Email approvals | Queue exists, non-blocking | Queue is the gate; immutable, signed record |
| Eval visibility on SME surface | Scores hidden | Scores shown, no deltas | Scores + regressions + red-team summary per release |
| Cost transparency | Vendor fees only | Vendor + model API | Vendor + sub-processors + per-workflow/tenant unit |
| SME onboarding depth | Slides-only | Dashboard tour + glossary | Hands-on workshop producing real artifacts |
| Cadence and artifacts | None | Monthly only | Day-0 + weekly first month + monthly + quarterly refresh |
| Integration with mod-111 field-to-product loop | Email intake | Ticketed intake | Templated intake, state-visible on dashboard, closed via release notes |

## 5. Common mistakes

- **One dashboard for everyone.** The three audiences disagree on
  what is signal and what is noise. A merged surface overloads
  everyone, and it leaks role-sensitive information.
- **SME training delivered as slides-only.** SMEs who have not
  produced a triage decision, an intake ticket, and an approval
  record on day 0 do not remember how to on day 90.
- **Feedback captured in email.** Email defeats the funnel, defeats
  the audit trail, and defeats the loop to engineering. If it is
  not on the dashboard, it did not happen.
- **Release-approval queue invisible to the SME.** If the SME has
  to be told "a release is pending," the queue is not the gate.
  The queue is the gate when the SME sees it before anyone asks.
- **Cost dashboard excludes sub-processors.** A per-tenant cost
  that omits the model API, vector store, and evaluator-as-LLM
  spend is systematically low and makes the customer's FinOps
  conversation impossible.
- **Admin dashboard that leaks cross-tenant data.** Vendor-side
  support consoles must be separate from the customer-facing
  surface. Mixing them is the most serious anti-pattern here.
- **Approval queue with no risk note or eval delta.** An SME
  approving based on a title and a version string is approving
  blind. "Meaningful oversight" requires the information to be in
  the record.
- **Model-card diffs with no co-sign.** Model cards are the
  audit-side description of the system; letting them change
  without a sign-off breaks the compliance surface's claim.
- **Retention windows declared on compliance but editable on
  admin without notice.** The two pages must agree; silent
  divergence is a compliance failure dressed as a configuration
  feature.
- **"Dashboard health is good" based on uptime alone.** For an AI
  product, health includes quality score, regression count, drift
  signals, and feedback-funnel throughput. Uptime without quality
  is "the lights are on."
- **Rubric refresh pushed off indefinitely.** Rubrics that never
  move are rubrics that no longer describe the product. Quarterly
  is a floor, not a ceiling.
- **No path from a flagged output back to the fix.** If a thumbs-down
  on the SME page is not one click from an intake template, the
  dashboard surfaces pain without a path to resolution and SMEs
  learn to ignore the signal.

## 6. References

- **NIST AI Risk Management Framework.** Govern and Manage
  functions are the primary standards basis for SME sign-off as
  meaningful oversight, and for the role-charter / approvals-as-
  evidence pattern used in §2.4 and §2.7.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **NIST AI 600-1 — Generative AI Profile.** Source for the
  GenAI-specific risks that must appear on the release-approval
  queue's risk note.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- **OWASP Machine Learning Security Top 10.** The adversarial-
  feedback categories the triage SOP must not mis-triage as plain
  quality issues.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Threat techniques that inform the "potential
  incident" branch of the triage SOP (§2.6.1) and the red-team
  summary on the release-approval queue.
  <https://atlas.mitre.org/>
- **OpenTelemetry documentation.** Semantic conventions for the
  telemetry pipeline feeding the dashboards (§2.3).
  <https://opentelemetry.io/docs/>
- **EU AI Act — human oversight obligations.** The audit-defensible
  basis for the approval-queue record format.
  <!-- needs-research: confirm Article 14 article number and the current consolidated-text URL at pilot signoff. -->
- **VeriSwarm admin-surface patterns** (practitioner implementation
  example only; not a source of facts):
  <https://veriswarm.ai>.
- Companion exercises in mod-109: exercise-01 (deployment topology
  and tenancy — bounds the admin surface's blast radius),
  exercise-02 (feature-flag strategy — the flag plane the dashboard
  reads for pinned model / prompt / tool versions), exercise-03
  (canary / shadow / A-B rollouts — progression gates that feed the
  approval queue), exercise-04 (per-tenant versioning and replay —
  the TenantRelease pipeline that feeds the approval queue and the
  "replay this trace" surface).
- Companion modules: mod-104 (prompt and model registries the
  prompts-and-rubrics page reads); mod-105 (retriever telemetry
  for the quality page's drift signals); mod-106 (agentic HITL
  tiers surfaced in the feedback funnel); mod-107 (eval store
  that powers the quality page); mod-108 (compliance surface
  shares data-contract telemetry with exercise-04 of mod-108);
  mod-110 (OTel pipeline, SLOs, incident manager — the telemetry
  substrate); mod-111 (field-to-product intake — the destination
  of the feedback loop).

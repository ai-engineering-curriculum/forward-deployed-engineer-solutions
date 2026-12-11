# exercise-02 — Role Scope and Deferral Contract Diagram · Reference Solution

## 1. Solution overview

The deliverable is a **scope diagram plus a deferral contract**: a single
page that says, for a given customer engagement, (a) what the FDE owns,
(b) what the FDE *co*-owns with named counterparts, (c) what the FDE
defers to a specific named owner, and (d) the handoff mechanism for each
boundary. Call it the "role card" for the engagement.

Three design principles separate a working deferral contract from
org-chart fiction:

1. **Scope is drawn against a concrete engagement, not against the role in
   the abstract.** An FDE at a regulated US bank with no AI governance
   committee has a different scope than one at an EU manufacturer with a
   mature committee. A generic chart is useless at the moment of
   conflict; a specific chart resolves it.
2. **Defer with a named person, not with a function.** "Defer to
   Security" has no owner; "defer to `priya.k@customer.com`, VP Security"
   does. A boundary with no named owner is the boundary that will collapse
   onto the FDE at crunch time.
3. **Every deferral has a return edge.** If the FDE defers access
   provisioning to customer IT, the deliverable from IT is "credentials
   provisioned by date D" — written down, with D. Deferral without a
   commitment is dumping.

The common FDE failure mode is scope creep in both directions: taking on
work the role should defer (because it's faster to do yourself today,
even though it hollows out the customer's own ownership) and deflecting
work the role should own (because it is culturally uncomfortable to be a
generalist). The role card makes both failure modes visible on day one.

> This exercise depends on exercise-01 for the invariants and names the
> adjacent roles that exercise-03 will contrast. Exercise-04's engagement
> deliverables each have a scope cell in this chart; exercise-05 is the
> drill for escalations across the "co-own" and "defer" boundaries.

## 2. Implementation — the role card

### 2.1 The scope frame

Any engagement scope can be partitioned into exactly four buckets. Draw
the scope diagram as four nested regions, not as a Venn (Venns invite
"who's that overlap?" questions the card is supposed to answer):

```
  ┌───────────────────────────────────────────────────────────────┐
  │  D. OUT OF SCOPE (not this engagement; defer with a pointer)   │
  │  ┌─────────────────────────────────────────────────────────┐   │
  │  │  C. DEFER (named owner elsewhere; FDE consumes the       │   │
  │  │     deliverable with a committed date)                   │   │
  │  │  ┌───────────────────────────────────────────────────┐   │   │
  │  │  │  B. CO-OWN (FDE + named counterpart; RACI pinned)  │   │   │
  │  │  │  ┌─────────────────────────────────────────────┐   │   │   │
  │  │  │  │  A. OWN (FDE is the single DRI; ships the    │   │   │   │
  │  │  │  │     artifact and takes the page at 03:00)    │   │   │   │
  │  │  │  └─────────────────────────────────────────────┘   │   │   │
  │  │  └───────────────────────────────────────────────────┘   │   │
  │  └─────────────────────────────────────────────────────────┘   │
  └───────────────────────────────────────────────────────────────┘
```

### 2.2 What goes in each bucket (the "typical" cells)

Below is a worked example for a mid-sized pilot — a design-partner
engagement building a document-grounded assistant inside a regulated
US customer. Adjust per engagement; do not treat as a template answer.

#### A — OWN (single DRI = the FDE)

- Prototype application code: the app, the retriever wiring, the eval
  harness, the gateway config for this pilot.
- Prompt architecture and model-stack choices for the pilot (see
  mod-104 ex-01 for the stack matrix).
- Pilot eval set construction and iteration cadence (see mod-107).
- Observability and oncall for the pilot's own services (see mod-110),
  until the handoff to customer SRE is explicitly accepted.
- The weekly status writeup to the customer sponsor and to the internal
  product team (see exercise-04 for the deliverables).
- The field-to-product feedback to the central product organization
  (see mod-111).

#### B — CO-OWN (FDE + named counterpart; use a RACI cell)

Each co-owned item is a two-column row: FDE's piece + counterpart's
piece. The RACI should be drawn with specific names.

| Co-owned item | FDE piece | Counterpart (named) piece |
|---|---|---|
| Data source selection and access | Enumerate what the app needs; pressure-test against retrieval design | Customer data steward provisions access with the right scope, retention, and residency |
| ACL and row-level security on the retriever | Implement the enforcement in code (mod-105 ex-02) | Customer IAM / records-management owner validates the policy and signs off |
| Security review of the deployed stack | Produce the threat model, data-flow diagram, and standards mapping | Customer AppSec lead schedules and chairs the review |
| Change management for the pilot | Produce the change plan, release notes, and rollback path | Customer change-advisory board (CAB) chair approves the window |
| Human-in-the-loop checkpoint model (mod-106 ex-03) | Design and implement the checkpoints | Customer process owner validates "this is what my people actually do" |

Co-ownership is not "we meet weekly." It is a single, named RACI cell
per item.

#### C — DEFER (named external owner; FDE consumes)

Each deferred item has a *committed deliverable*, not just a pointer.
Write it as "Owner → Deliverable → Date."

| Deferred item | Named owner | Deliverable to FDE | Committed date |
|---|---|---|---|
| Vendor-risk assessment and paper | Customer Vendor Risk Management (VRM) lead | Approved vendor packet; zero-retention clause landed in MSA | Before pilot start |
| Network path from customer VPC to model-serving endpoint | Customer Cloud Networking | Private endpoint + egress rules | Before first inference call |
| Residency sign-off for the data plane | Customer Data Protection Officer (DPO) | Region pinning decision in writing | Before data ingest |
| Compliance mapping to vertical regime (HIPAA / FFIEC / GDPR / EU AI Act Annex III / FedRAMP) | Customer compliance owner | Named obligations the pilot must satisfy | Before design finalized |
| Identity provider integration | Customer IAM | SAML/OIDC client with the right scopes | Before user acceptance test |
| Production oncall for the deployed app post-handoff | Customer SRE lead | Named on-call rotation, runbook ownership | At handoff |
| Model red-teaming / adversarial-robustness eval beyond baseline | Customer AI governance / AppSec red team | Findings report with severity mapping | Before GA |
| Legal review of third-party terms (model provider, vector store, observability) | Customer Legal | Executed DPA / SCCs / BAA as applicable | Before production data flows |

Each deferral names the standards-level anchor so the owner knows which
framework their work slots into — NIST AI RMF **Govern/Map** for VRM
and residency, **Measure** for red-teaming, **Manage** for change and
oncall; vertical regime obligations layered on top where applicable.

#### D — OUT OF SCOPE (not this engagement)

Write the explicit "no" list, with the pointer:

- Replacing the customer's identity provider (no — use existing).
- Rewriting the customer's vector store choice beyond this pilot
  (no — any change after pilot GA is a separate engagement).
- Training a foundation model (no — adapters only, if any; see mod-104
  ex-05).
- Running production for other workloads on the same stack (no — this
  is a single-pilot change envelope).
- Owning the central product roadmap (no — the FDE feeds it; the
  product team owns it; see mod-111).

### 2.3 The deferral contract — how a boundary is written

Each boundary — every C row — is formalized as a tiny contract:

```
BOUNDARY: <item>
OWNER:    <named person, role, email>
BACKUP:   <named person>
OUTPUT:   <concrete deliverable to the FDE>
INPUT:    <what FDE commits to provide to the owner>
DATE:     <committed date>
STANDARD: <NIST AI RMF function / OWASP ML Top 10 item / vertical regime
           obligation this boundary operationalizes>
IF LATE:  <agreed escalation path; typically: FDE → sponsor → the
           owner's manager>
```

Store these as a short markdown table or a shared document the customer
sponsor signs. The contract is what the FDE waves at a 10am standup
when a dependency slips: *we had a date and an escalation path.*

### 2.4 The visual — one page, one diagram, one table

The role card has three visual elements, in this order:

1. **The scope diagram** (the nested-regions sketch in §2.1), with the
   top-5 items labeled per region for this engagement.
2. **The co-own RACI table** (from §2.2 B).
3. **The deferral contract rows** (from §2.2 C) — eight to fifteen rows
   is typical. Fewer means something is quietly on the FDE; more means
   the engagement is under-scoped.

This card lives at the top of the engagement's working repo (not in a
slide deck). It is updated when scope changes, with a dated changelog.

## 3. Validation steps

Before the role card ships:

1. **Sponsor signs the card.** Not a chat ack — an actual acceptance,
   logged. A card unsigned by the customer sponsor is an FDE's
   unilateral declaration and will not hold at crunch time.
2. **Every C row has a real person's name and a date.** Any row without
   both is an open risk; promote to the top of the risk register.
3. **Every B row has one FDE piece and one counterpart piece, and a
   RACI that assigns exactly one R and one A.** Multiple R's mean no
   one owns it.
4. **Every A row is something the FDE will actually execute this
   engagement.** "Owns the long-term product strategy" is not in A; it
   is in B or D depending on the firm.
5. **Every deferred item maps to a named standard function.** NIST AI
   RMF Govern/Map/Measure/Manage covers most; vertical regime
   obligations go on top. A deferral with no standard anchor is a hobby
   deferral.
6. **Dry run: an escalation walk-through.** Walk through three
   hypothetical breakdowns (VRM delay, IAM misconfig, red-team finding)
   and confirm the contract names who is paged and when.
7. **The negative list (D) is non-empty and has ≥3 concrete items.**
   An engagement with no explicit "no" items is scope-creeping already.

## 4. Rubric / review checklist

Score 0–2 per row. 14/22 passes.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Scope diagram is engagement-specific | Generic role chart | Specific but shallow | Specific; top-5 items per region for this customer |
| OWN list has single DRI per item | DRIs unclear | Mostly single DRIs | Every A item names the FDE explicitly as sole DRI |
| CO-OWN uses named-person RACI | "Security owns X" | Named but not RACI'd | Named RACI with one R and one A per item |
| DEFER rows have owner, deliverable, date | Owner only | Owner + deliverable | Owner + deliverable + committed date + backup |
| Standards anchors per DEFER row | None | Some | Each row names the NIST AI RMF function or vertical regime it operationalizes |
| OUT-OF-SCOPE list is specific | Empty / generic | ≥1 item | ≥3 specific items, each with a redirect pointer |
| Escalation path per boundary | None | Implicit | Explicit "if late" path; tested in a dry-run |
| Negative-side scope creep caught | FDE silently owns deferrable items | One or two | All silently-owned items surfaced and moved |
| Signed by sponsor and dated | Unsigned | Acked informally | Signed and dated; changelog started |
| Role card lives in the working repo | Elsewhere / nowhere | Linked | In repo at engagement root |
| Survives tabletop with customer security lead | Fails | Passes with edits | Passes as-is with named-standard mappings |

## 5. Common mistakes

- **Role card as org chart.** The role card is written against *this
  engagement*. A reusable chart that doesn't vary by customer is almost
  certainly wrong — your scope at a regulated customer is not the same
  as at an air-gapped one.
- **Naming functions instead of people.** "Security owns red-teaming"
  will quietly resolve to "the FDE owns red-teaming" on day 60. Name a
  person; name a backup.
- **Deferring without a return edge.** "VRM will approve this" is not a
  deferral; "VRM will approve the vendor packet by Friday, otherwise we
  escalate to the sponsor" is a deferral.
- **No negative list.** Engagements with no written "no" items drift.
  Writing down the no-list is the cheapest piece of risk management
  available to the FDE.
- **Confusing co-own with own-with-help.** If the counterpart's piece
  is advisory, it is OWN with a stakeholder, not CO-OWN. Reserve CO-OWN
  for items where the counterpart can block completion.
- **Taking on the customer's toughest work "to be helpful."** The FDE
  is tempted to own IAM, residency, or compliance because they're
  slow-moving. Doing it once hollows out customer ownership forever.
  The role card prevents this by writing the boundary down.
- **Role card lives in slideware.** A card that doesn't live in the
  engagement repo (or equivalent single source of truth) is not a
  working document. Put it in git.
- **No update cadence.** Scope changes. Without a dated changelog on
  the role card, Monday-you and Friday-you will have different
  scopes.
- **No standards anchor on deferrals.** If a customer's compliance
  owner cannot map the FDE's deferral row to a NIST AI RMF function or
  a vertical regime obligation, the boundary will be re-litigated at
  audit time.
- **Pilot vs. production conflation.** The role card is for the
  engagement in its current phase. The post-handoff production role
  card will be different (less A for the FDE, more A for customer SRE).
  Write them separately; name the handoff event (exercise-04).

## 6. References

- **NIST AI Risk Management Framework** — Govern, Map, Measure, Manage
  functions. Use to anchor each deferral row; especially useful for
  defending the role card to a customer's risk / compliance function.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — threat vocabulary for
  boundary negotiations with customer AppSec.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — adversarial-tactics vocabulary; useful when the
  customer SOC pushes back on a CO-OWN or DEFER row around
  red-teaming or model-level threats. <https://atlas.mitre.org/>
- Cross-references: exercise-01 (invariants that the OWN column must
  honor), exercise-03 (adjacent-role contrast that sharpens CO-OWN and
  DEFER boundaries), exercise-04 (engagement deliverables — each is a
  concrete artifact for one cell of this card), exercise-05
  (escalation drill across CO-OWN and DEFER boundaries), mod-111
  (field-to-product loop that keeps the FDE-OWN "customer → product
  feedback" edge honest).

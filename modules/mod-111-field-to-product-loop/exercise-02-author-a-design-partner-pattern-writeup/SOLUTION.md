# exercise-02 — Author a Design-Partner Pattern Writeup Ready for Product Consumption · Reference Solution

## 1. Solution overview

The deliverable is a **design-partner pattern writeup** — a short,
evidence-cited document that a product manager (PM) or platform
tech lead can read in ten minutes and act on in the next planning
cycle. The writeup aggregates multiple field-signal (FS) records
from exercise-01 into a named, bounded pattern, and ends in a
*product-shaped question* (not a feature demand): what should the
product do, under what constraints, with what evidence?

Three principles separate a pattern writeup from a feature
request or a customer anecdote:

1. **A pattern is a plurality.** One FS record is an observation;
   two is a coincidence; three or more across different sources,
   workflows, or tenants is a pattern. Write patterns, not
   anecdotes.
2. **The writeup is for product consumption, not FDE catharsis.**
   The reader is a PM or platform TL with a prioritization
   backlog. The writeup gives them enough evidence to prioritize
   *and* enough constraint to design — no more.
3. **The pattern names the problem, not the fix.** The FDE's job
   is to crystallize the field signal; the fix belongs to product
   or platform. A writeup that prescribes a solution gives
   product no room to design and gives platform no room to say
   "there is a better primitive."

> This exercise consumes exercise-01's FS corpus. Its output
> feeds exercise-03 (platform requests derived from
> platform-gap patterns) and exercise-04 (patterns are the
> units of the roadmap-influence conversation). The writeup
> format here is the contract; downstream exercises cite
> pattern ids and do not re-derive them.

Primary references (official):

- **NIST AI Risk Management Framework — Govern and Map
  functions.** `GOVERN 5.*` (feedback from third parties /
  users), `MAP 5.*` (impacts on individuals and groups), and
  `MANAGE 4.*` (feedback loops into controls) anchor why the
  pattern writeup is a legitimate governance input, not just
  a product artifact.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** When a pattern
  is security-adjacent, the writeup's taxonomy tag comes
  from this list.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Technique-id vocabulary for adversarial
  patterns observed across pilots.
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) which product manager / platform TL receives the writeup, (b) the planning cadence (weekly, biweekly, quarterly) the writeup is targeting, (c) whether the customer has agreed to be cited by pilot code in internal product docs, (d) whether aggregated patterns across customers can be shared externally (case studies, conference talks). -->

## 2. Worked implementation

### 2.1 When to write a pattern

A pattern is ready to be written when **at least one of** the
following is true:

- **Plurality.** Three or more FS records (across different
  tenants, workflows, or sources) describe variations of the
  same problem.
- **Severity.** A single FS record of high severity touches
  multiple SLOs or a customer-committed obligation (mod-108
  exercise-04 DPA scope).
- **Blocker.** Multiple downstream FS records cannot progress
  without a shared decision from product / platform.

If none of the three applies, the record stays in the FS
corpus; a pattern writeup now would be an anecdote.

### 2.2 Writeup schema and template

Patterns live in-repo at
`docs/field-patterns/FP-YYYY-NNN-<slug>.md`. Target length:
≤ 2 pages when rendered; absolutely no more than four. The
template:

```markdown
# FP-2026-004 — <short, product-shaped pattern name>

**Status**: draft | in product review | accepted | wontfix | superseded-by:FP-XXX
**Author**: fde@team · **Last updated**: 2026-12-04
**Reviewers**: PM (product), TL (platform), TPM-customer

## Summary (≤ 4 lines)
<The pattern in plain words. What the customer is trying to do,
where it breaks or strains, and what kind of decision is needed.>

## Evidence (field-signal records)
| FS id | Tenant | Source | One-line observation |
|---|---|---|---|
| FS-2026-0471 | U-02 | oncall | groundedness fell after provider snapshot shift |
| FS-2026-0468 | U-05 | eval  | same fixture failed cross-tenant on a different prompt |
| FS-2026-0463 | U-02 | 1on1  | sponsor flagged "model changed under us" as a trust risk |

## Context
<Why this pattern exists now. Which workflows, which personas,
which committed behavior is at stake. Two short paragraphs.>

## The pattern (≤ 6 bullets)
- What the customer wants to do.
- What the customer has to do today to work around it.
- Where the workaround breaks.
- Who notices (operator / sponsor / end user).
- How often (frequency and spread across pilots).
- Business impact (quantified where possible).

## Classification
- Primary bucket: bug | feature | platform-gap (the modal bucket
  across the evidence set)
- Failure-mode ids: F-02, F-05 (mod-110 ex-04 taxonomy)
- OWASP ML: ML05 (if applicable)
- MITRE ATLAS: AML.T0043 (if applicable)

## Constraints the product or platform must respect
- **Must honor**: committed SLOs, DPAs, residency, access
  controls (reference the specific commitment).
- **Cannot break**: existing workflows / tenants (reference
  the specific interface or screen).
- **Should respect**: current eval-gated CI (mod-107), canary
  gates (mod-109), oncall playbook (mod-110 ex-04).

## Product-shaped questions (the ask)
1. What is the smallest product change that resolves ≥ 80 %
   of the observed cases?
2. What is a change that generalises — beyond the observed
   cases — without over-building?
3. What should *not* change? (Guardrails against scope creep.)

## Candidate directions (illustrative only)
<One to three directions the FDE has seen work in pilots or in
other published vendor / user accounts. Each labelled as
illustrative, not recommended; product decides. Each with its
own tradeoff bullets.>

## Data, metrics, and eval signal
- **How we would measure success.** Which SLO, which mod-107
  fixture family, which oncall indicator would move.
- **How we would detect regression.** Which eval-gated CI
  check or canary indicator would catch a backslide.

## Non-goals
- <Things the pattern does *not* ask product to decide.>
- <Scope creep we are explicitly avoiding.>

## Next step
- Owner (role, not name).
- Decision needed by (date, aligned to the next planning
  cadence).
- Follow-on artifacts: platform request (exercise-03) if
  platform-gap, roadmap-review slot (exercise-04) if a
  product decision is required.
```

### 2.3 Deriving the pattern from the FS corpus

Suggested weekly workflow for turning FS records into a
pattern writeup.

1. **Cluster.** Group open FS records in the last two weeks
   by three keys at once: `failure_mode` tag, `source`
   channel, and the lexical overlap of their `observation`
   fields. An LLM can propose clusters; the FDE confirms.
2. **Promote.** A cluster of three or more → candidate
   pattern. A single high-severity record with a customer-
   committed obligation → candidate pattern. Record the
   candidate as `FP-YYYY-NNN draft` with an empty body.
3. **Write.** Fill the template above. Rules:
   - The summary is written first and fits in ≤ 4 lines.
   - The evidence table lists every FS id in the cluster,
     even duplicates.
   - The classification bucket is the *modal* bucket across
     the evidence; disagreement goes in "Constraints" or
     "Non-goals."
   - Candidate directions are illustrative; the FDE must
     write at least two, or none at all. One direction is
     an advocacy document.
4. **Review internally.** FDE lead reads the writeup for
   evidence-to-claim fidelity. A claim without an FS id is
   either removed or demoted to "anecdotal evidence."
5. **Circulate to product and platform.** PM + platform TL
   get the draft asynchronously, 48 h before any review
   meeting.
6. **Decide.** Status moves to `accepted` (with an owner and
   date) or `wontfix` (with a reason). `wontfix` is a valid
   outcome and gets written back into the FS corpus so the
   same cluster is not re-written next month.

### 2.4 Worked example — one complete pattern writeup

Short enough to read in one sitting.

```markdown
# FP-2026-004 — Silent provider snapshot shifts erode trust in committed groundedness

**Status**: draft · **Author**: fde@team · **Last updated**: 2026-12-04
**Reviewers**: PM (product), TL (platform), TPM-customer

## Summary
Across two pilots in the last six weeks, provider-side model
snapshot rolls have silently degraded groundedness on contract-
summary workflows. Our canary gate does not key on the
`gen_ai.response.model` attribute, so the shift was invisible
until an SLO breached. Customers describe this as "the model
changed under us"; it is the single most recurring trust risk.

## Evidence
| FS id | Tenant | Source | One-line observation |
|---|---|---|---|
| FS-2026-0471 | U-02 | oncall | groundedness fell after provider snapshot shift |
| FS-2026-0468 | U-05 | eval  | same fixture failed cross-tenant on a different prompt |
| FS-2026-0463 | U-02 | 1on1  | sponsor flagged "model changed under us" as a trust risk |
| FS-2026-0459 | U-05 | postmortem | PM-2026-011 named canary-gate blindness as contributing factor |

## Context
Both pilots run mod-107 eval-gated CI against pinned fixtures and
expect `gen_ai.request.model` pins to be respected. When the
provider rolls a snapshot and the gateway accepts the new
response model without alarm, the pilot's groundedness and
safety fixtures can fail silently — mod-110 exercise-05
documents the specific F-02 failure mode.

## The pattern
- Customers commit to summary quality SLOs on top of our
  platform; these SLOs assume the model they qualified against.
- Today, the only defence is manual: FDE notices via oncall
  and rolls back.
- Workaround breaks when the snapshot roll coincides with a
  release; mitigation takes hours.
- Operator and sponsor both notice, in different ways
  (operator: SLO burn; sponsor: "model changed").
- Observed in two of six active pilots in six weeks.
- Business impact per event: ~2 h of oncall, 10–100
  documents of rework; one near-escalation to legal in U-02.

## Classification
- Primary bucket: platform-gap
- Failure modes: F-02 (model-vendor regression)
- OWASP ML: ML06 (AI supply chain weakness — vendor model)
- MITRE ATLAS: n/a

## Constraints
- Must honor: `gen_ai.request.model` pinning for pilots on
  the "qualified snapshot" tier.
- Cannot break: pilots on the "latest" tier that opted in
  to automatic rolls.
- Should respect: existing canary gate shape (mod-109);
  break-glass procedure (mod-110 ex-02).

## Product-shaped questions
1. Should the platform expose *snapshot pinning* as a
   first-class tenant config? If yes, in which plane
   (gateway, prompt template, canary gate), and who sets
   the policy?
2. What is the right signal when a provider breaks a
   snapshot (deprecation, capacity, eol)? Dashboard,
   alert, forced re-qualification, auto-rollback?
3. What should *not* change: the "latest" tier remains for
   pilots that want it; nothing is forced.

## Candidate directions (illustrative)
- **A. Gateway-side pinning**: the model gateway rejects
  responses whose `gen_ai.response.model` is not the pinned
  snapshot; a policy at the tenant level selects per-pilot
  behavior. Tradeoff: coarse; works today.
- **B. Canary-gate response-model keying**: the canary gate
  in mod-109 keys on `gen_ai.response.model` change and
  blocks release until re-qualification. Tradeoff: narrow;
  catches rolls that reach canary, not production drift.
- **C. Per-prompt snapshot contract**: the prompt
  definition declares its qualified snapshot; drift
  fails the prompt's eval. Tradeoff: strongest;
  requires prompt-registry changes.

## Data, metrics, and eval signal
- Success: mod-107 F-02 fixture pair green across all pilots
  for 60 days with ≥ 1 provider roll observed.
- Regression detection: new SLO indicator "pinned-snapshot
  compliance %" visible on the exercise-02 dashboard.

## Non-goals
- Does not ask product to rewrite the prompt registry
  wholesale.
- Does not ask the provider for new APIs we do not control.
- Does not require every pilot to pin.

## Next step
- Owner: TPM-Platform.
- Decision needed by: 2026-12-18 (next platform planning
  cadence).
- Follow-on: platform request FP→PR-2026-004 to be filed as
  exercise-03 this week; roadmap-influence slot in the
  2026-12-15 review (exercise-04).
```

### 2.5 Ready-for-product-consumption criteria

A pattern writeup is *consumable* when all of the following
hold; otherwise the PM or TL will push it back.

- **Every claim is backed by an FS id or a cited source.**
  No "customers often say ..." without a record.
- **The ask is product-shaped.** Questions, not demands.
- **Constraints are explicit.** The product team should know
  what it may not break on the way to a fix.
- **Non-goals are named.** Prevents scope creep in review.
- **Candidate directions are illustrative** and labelled as
  such. One direction with no alternatives reads as
  advocacy, not synthesis.
- **Metrics of success are named** and map to existing
  instrumentation (mod-110 exercise-01) or a named new
  signal.
- **Owner and decision date** are set. A writeup with no
  owner is a note, not a request.

### 2.6 Sensitivity, residency, and how patterns leave the pilot

Patterns are cross-cutting artifacts; they can aggregate
signal from multiple customers and are therefore more
sensitive to how they are shared.

- **Default classification**: `internal`, same as FS
  records.
- **Cross-pilot aggregation**: evidence rows reference
  pilots by code (U-02, U-05), not customer name.
  Customer-identifying narrative belongs in a separate
  customer-facing redaction.
- **Customer-facing version**: if the pattern is shared
  with a customer, produce a redacted variant with only
  that customer's FS rows and a generalized narrative.
  Other customers are never named without permission.
- **External publication**: case studies / conference talks
  require explicit customer agreement and MSA / DPA review
  (mod-108 exercise-04). Default is "no external
  publication."
- **Retention**: patterns retain for the life of the
  resulting product change plus one year; `wontfix`
  patterns retain for one year with a "revisit if
  conditions change" note.

### 2.7 Operating cadence

- **Weekly**: FDE sweeps FS corpus for cluster candidates
  (§2.3 steps 1–2). One to three candidates is typical.
- **Biweekly**: at least one pattern writeup draft.
- **Monthly**: pattern-writeup health — how many were
  accepted, how many `wontfix`, how many deferred, mean
  time to decision. Trend is the input to exercise-04.
- **Quarterly**: patterns that produced accepted changes
  are revisited to confirm the metric actually moved. A
  pattern marked `accepted` whose metric did not move is
  re-opened or demoted.

### 2.8 Non-goals

The pattern writeup is explicitly **not**:

- A design document. The platform or product team writes
  the design doc *in response to* the writeup.
- A roadmap entry. Exercise-04 decides roadmap placement;
  the writeup is input.
- A customer-facing document by default. Share redacted
  variants, not the internal one.
- A substitute for FS records. A pattern must cite FS ids;
  without them, it has no evidence.
- A one-FDE opinion. Internal review is mandatory before
  the writeup reaches product.

## 3. Validation steps

Before the pattern writeup pipeline is accepted:

1. **Template exists** at `docs/field-patterns/_template.md`
   and renders in ≤ 2 pages.
2. **Every draft cites ≥ 2 FS ids** (plurality rule).
3. **Internal review is enforced**: at least one non-author
   reviewer signs off before the writeup leaves the FDE
   team.
4. **Product and platform ingestion is explicit**: each
   writeup names a PM or TL as reviewer with a decision
   date.
5. **Decision outcomes are tracked**: `accepted` /
   `wontfix` / `deferred` counts rolled up monthly.
6. **At least one writeup produced per two-week cycle**
   while the pilot has active FS activity.
7. **Candidate directions are illustrative and plural**
   (≥ 2 or 0; never exactly 1).
8. **Classification tags populated** (failure-mode id;
   OWASP / ATLAS where applicable).
9. **Sensitivity respected**: cross-pilot patterns name
   pilots by code; customer-facing redaction exists for
   any shared externally.
10. **Retrospective review**: quarterly, accepted writeups
    whose metric did not move are re-opened; rate reported.

## 4. Rubric / review checklist

Score 0–2 per dimension; 22/30 passes before the writeup is
sent to product.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Plurality (≥ 2 FS ids) | 0–1 | 2 | 3+ across sources/tenants |
| Summary fits in ≤ 4 lines | Longer | Exactly at limit | ≤ 4 and self-contained |
| Evidence table complete | Missing | Partial | Every row traceable |
| Classification set (bucket + tags) | Missing | Bucket only | Bucket + F-id + OWASP/ATLAS |
| Constraints explicit | None | SLOs only | SLOs + workflows + guardrails |
| Non-goals named | None | One | Multiple and specific |
| Product-shaped questions | Demands | Mixed | Questions, scoped |
| Candidate directions illustrative + plural | 1 | 2 | ≥ 2 with tradeoffs |
| Metrics for success + regression | Missing | One | Both named, map to mod-110 / mod-107 |
| Owner + decision date | None | Owner only | Owner + date aligned to planning cycle |
| Internal review before external | None | Ad hoc | Required and recorded |
| Sensitivity + residency honored | Customer names used | Codes mostly | Codes + redacted variants ready |
| Retention + revisit policy | None | Manual | Automated with revisit trigger |
| Cross-exercise links | None | One | Links to exercise-01 FS + exercise-03/04 planned |
| Governance link | None | Vague | Cites NIST AI RMF function |

## 5. Common mistakes

- **Writing a pattern from one FS record.** It is an
  anecdote. Wait for plurality or document it as a
  "single-record escalation" with that framing.
- **Prescribing the fix.** The writeup's job is to frame
  the problem; prescribing the fix locks product out of
  design. Candidate directions are illustrative, not
  recommendations.
- **Omitting non-goals.** Reviewers then expand scope; the
  pattern becomes a wishlist and dies in review.
- **Summary longer than four lines.** The summary is what
  the busy PM reads; if it does not fit, the pattern is not
  yet clear enough.
- **Claims without FS ids.** Any claim that cannot be
  traced to a record is either removed or marked
  "anecdotal."
- **Candidate directions with no tradeoffs.** Advocacy.
  Each direction needs both an upside and a downside.
- **One pilot named as if it were "customers."** Be
  honest about scope — "observed in one pilot" is fine if
  the severity justifies writing up.
- **No decision date.** Writeups without a date drift. If
  the cadence is quarterly, say so.
- **Customer-identifying narrative in internal variant.**
  Use codes; keep a separate redacted customer-facing
  variant.
- **No measurement of success.** The pattern lands, a
  change ships, and no one checks whether the metric
  moved. A quarterly revisit is mandatory.

## 6. References

- **NIST AI Risk Management Framework — Govern, Map, and
  Manage functions.** `GOVERN 5.*`, `MAP 5.*`, `MANAGE 4.*`
  anchor why pattern writeups are legitimate governance
  input (§2.1, §2.6).
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy
  tags for security-adjacent patterns (§2.2
  classification; §2.4 example cites `ML06`).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Technique-id vocabulary for adversarial
  patterns observed across pilots (§2.2).
  <https://atlas.mitre.org/>
- Companion exercises: exercise-01 (FS corpus consumed as
  evidence), exercise-03 (platform requests derived from
  platform-gap patterns), exercise-04 (patterns are the
  unit of the roadmap-influence meeting), exercise-05
  (accepted patterns index into the knowledge base).
- Companion modules: mod-107 (fixture families and metrics
  used to measure pattern success); mod-108 exercise-01
  (sensitivity classification); mod-108 exercise-04 (DPA
  review for external publication); mod-109 (canary and
  CI gates are the surfaces that react to accepted
  patterns); mod-110 exercise-01 (instrumentation
  vocabulary cited in patterns); mod-110 exercise-04 /
  exercise-05 (failure-mode taxonomy and postmortem
  evidence used in writeups).

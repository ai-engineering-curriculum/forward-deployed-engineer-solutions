# exercise-01 — Field Telemetry Capture with Bug / Feature / Platform-Gap Triage · Reference Solution

## 1. Solution overview

The deliverable is a **running field-telemetry capture and triage
pipeline** that converts every piece of signal the FDE sees in a
pilot — tickets, Slack threads, oncall pages, eval regressions,
design-review notes, hallway feedback — into a classified record in
one of three buckets: **Bug**, **Feature**, or **Platform-Gap**. The
record is deterministic (a template), traceable (ids back to the
originating evidence), and cheap enough that the FDE actually
writes it during the work instead of after it.

Three principles separate a defensible field-to-product loop from
"we file issues in Jira":

1. **The three buckets are not the same workflow.** A Bug is a
   broken promise against existing behavior; a Feature is new
   behavior a customer wants; a Platform-Gap is a missing
   capability only the Core (platform / infra) team can build.
   Mixing them hides Platform-Gaps inside feature backlogs, which
   is the failure mode this exercise prevents.
2. **Capture is lossy by default.** Most friction the FDE notices
   is never written down. The pipeline has to be low-cost (a
   30-second template) and defaulted to "write it," not "decide
   whether to write it."
3. **Classification is reversible, but routed.** The first
   classification is a hypothesis. The record lives in the right
   backlog within one business day; re-classification is a
   normal event, not a failure.

> This exercise builds the **capture layer** of the field-to-
> product loop. Exercise-02 (design-partner pattern writeups),
> exercise-03 (platform requests), exercise-04 (roadmap meeting),
> and exercise-05 (team knowledge base) all consume the records
> this layer produces. The classification taxonomy and record
> schema here are the contract; downstream exercises do not
> re-invent them.

Primary references (official):

- **NIST AI Risk Management Framework — Measure and Manage
  functions.** `MEASURE 3.*` (continuous monitoring, feedback
  from affected individuals and communities) and `MANAGE 4.*`
  (tracking identified risks, continuous improvement) anchor
  why the FDE captures field signal at all and how it feeds
  back into product/platform risk management.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Category labels
  used when a Bug or Platform-Gap record touches an AI security
  concern (e.g., `ML01` input manipulation, `ML02` data
  poisoning, `ML06` AI supply-chain).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Technique-id vocabulary used when a record
  describes an adversarial event the pilot has observed.
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) the customer's issue-tracker of record and its authentication model, (b) the Core (platform) team's intake surface (template, SLO, triage cadence), (c) whether product and platform share one backlog or have separate ones. The schema below assumes they are separate — adjust labels if combined. -->

## 2. Worked implementation

### 2.1 Pilot context and sources of field signal

The FDE sits in a pilot and sees signal from at least these
channels. The capture pipeline has to accept all of them:

| Source | Example | Default bucket hint |
|---|---|---|
| Customer ticket / support case | "summary quality dropped yesterday" | Bug |
| Pilot Slack / Teams channel | "can you also summarize the exhibits?" | Feature |
| Oncall page / incident | S4 burn, retrieval staleness | Bug |
| Eval regression (mod-107) | groundedness fell on fixture F-02 | Bug |
| Design review / workshop | "we need a per-tenant kill switch" | Platform-Gap |
| Hallway / 1:1 with sponsor | "our audit team will need an export" | Feature or Platform-Gap |
| Postmortem action items | "canary gate did not key on response model" | Platform-Gap |
| Competitive loss / win | "they picked us because of X; they almost didn't because of Y" | Feature |
| FDE's own friction | "I had to grep logs to find the retrieval payload" | Platform-Gap |

The hints are a starting point, not a rule. The classifier in
§2.3 makes the call.

### 2.2 The record schema

One YAML (or JSON) document per captured signal. The template is
checked into the pilot repo at
`docs/field-signal/_template.yaml` and populated with a script
that pre-fills ids and timestamps.

```yaml
# docs/field-signal/FS-YYYY-NNNN.yaml
id: FS-2026-0471
captured_at: 2026-12-02T14:11:00Z
captured_by: fde@team           # role, not person
pilot: U-02                     # pilot code, not customer name in the file
source:
  channel: customer-ticket | slack | oncall | eval | design-review | 1on1 | postmortem | competitive | fde-friction
  reference: TICK-9981          # id in the source system
  link: https://...             # optional, redaction-safe
observation: |
  One or two sentences, factual. What was seen, said, or measured.
  No speculation. No recommendation.
evidence:
  trace_ids: [a1b2..., c3d4...]   # mod-110 ex-01 ids when applicable
  postmortem_ids: [PM-2026-013]   # mod-110 ex-05 ids when applicable
  eval_fixtures: [F-02-...]       # mod-107 ids when applicable
  screenshots: [docs/field-signal/attachments/FS-2026-0471-01.png]
classification:                 # first-pass; may be re-classified
  bucket: bug | feature | platform-gap
  confidence: low | medium | high
  reason: |
    One line. Why this bucket and not the other two. Write
    this *before* the recommendation.
impact:
  users_or_tenants: [U-02, U-05]
  frequency: once | repeated | continuous
  severity: low | medium | high
  slo_or_metric_touched: [S4-groundedness]      # if any
  dollars_or_hours_lost: "~2h rework on 91 docs" # if quantifiable
tags:
  failure_mode: F-02                             # mod-110 ex-04 F-IDs
  owasp_ml: ML05                                 # if security-adjacent
  mitre_atlas: AML.T0043                         # if adversarial
  pii: none | present | present-redacted         # sensitivity
  customer_committed: yes | no                   # did we promise it?
routing:                        # filled by §2.4
  primary_backlog: product | platform | fde      # where it lives
  mirrored_in: []                                # where copies exist
  owner_role: PM | TPM-Platform | FDE-Lead | Core-ICE | SRE
  status: open | triaged | in-flight | done | wontfix | duplicate-of:FS-XXXX
  due_or_sla: 2026-12-04        # triage SLA, not completion
review:
  reviewed_by: []               # roles that signed off
  re_classified_from: null      # if changed later
signoff:
  needs_customer_signoff: yes | no
  dpa_impact: none | describe   # mod-108 ex-04 relevance
```

Five fields do most of the work:

- `observation` — forces separation between what happened and
  what the FDE thinks should happen.
- `evidence` — the record is cheap to audit because evidence
  lives inline.
- `classification.reason` — the one-line justification that
  makes the classifier (§2.3) legible.
- `impact` — the pivot for exercise-04 (roadmap influence).
- `routing` — the pivot for exercise-02 (patterns) and
  exercise-03 (platform requests).

### 2.3 The classifier — Bug vs Feature vs Platform-Gap

The classifier is three questions, in order. Stop at the first
"yes."

**Question 1 — Is this a broken promise?**
Compare observed behavior to one of: the product's documented
behavior, the pilot's acceptance criteria, an SLO (mod-110
exercise-03), an eval oracle (mod-107), or a published
guarantee. If a documented or committed behavior is being
violated, the record is a **Bug**. Severity is set by the SLO
or by the ticket's business impact.

**Question 2 — Is the behavior already possible with existing
primitives, just not exposed to this customer or wired up for
this workflow?**
If the capability exists at the platform layer but needs
product work (new UI, new config, new workflow step, new
export, new permission) to reach the customer, the record is a
**Feature**. Features live on the product backlog; FDE helps
scope but does not own.

**Question 3 — Does serving this need require a new
*capability* only the Core / Platform team can build?**
Examples: a new primitive (per-tenant kill switch, model-
gateway rate limiter, per-prompt provenance field), a new SLO
surface, a new data-plane (residency, break-glass audit), a
new eval harness feature. If yes, the record is a
**Platform-Gap**. Platform-Gaps are the ones that routinely
slip through: they look like features, they are routed to
product, product cannot build them alone, and nothing ships.
Exercise-03 is the full workflow for Platform-Gaps; this
exercise exists in part to catch them at capture.

If none of the three fits, the signal is noise; close the
record as `wontfix` with a reason. "I don't know" is a valid
reason to leave `confidence: low` and schedule a re-review
within 48 h.

Edge cases, in words:

- **Bug that only one tenant sees** stays a Bug, not a
  Feature. Routing may still go through product if the fix is
  a config, but the bucket is Bug.
- **Feature that masks a Platform-Gap.** The customer asks
  for an export; implementing it generically needs a new
  export primitive. Write two records: one Feature (the
  customer ask), one Platform-Gap (the missing primitive),
  linked via `mirrored_in`.
- **Platform-Gap discovered in a postmortem.** The action
  item exists in exercise-05's doc; the FS record is the
  canonical instance for the field-to-product loop and links
  back via `evidence.postmortem_ids`.
- **Security-adjacent observation** — tag `owasp_ml` and
  `mitre_atlas`, classify by Question 1/2/3 normally. The
  tags drive mod-108 escalation paths, not the bucket.

### 2.4 Capture mechanics — making it cheap

The pipeline fails if it is not **cheaper than not capturing**.

- **`fs new <source>`** — a small CLI (shell or Python) in the
  pilot repo that creates a new record from the template with
  an auto-incremented id and a UTC timestamp. The FDE fills in
  observation (two sentences), classification bucket +
  reason, and impact. Everything else has sane defaults.
- **Slack / Teams shortcut** — a message action that posts the
  thread link into a `/fs new slack` form. Two-click capture.
- **Postmortem link** — when exercise-05 produces an action
  item tagged "field-signal," a hook creates the FS record and
  fills `evidence.postmortem_ids`.
- **Eval regression link** — mod-107 CI opens an FS record on
  any new fixture failure that classifies as `bug` by default.
- **Oncall page link** — mod-110 exercise-04's page template
  includes "capture an FS record if this reveals a gap"; the
  runbook links to the CLI.
- **Weekly sweep** — at the Friday retro, FDE goes through
  Slack unread, open tickets, and 1:1 notes and writes any
  outstanding records. The sweep is 15 minutes; if it is
  longer, the daily capture discipline slipped.

### 2.5 Triage — the one-day SLO

Capture is permissive; triage is where routing happens.

- **Triage owner**: FDE lead (vendor side). Customer-side
  TPM is a named reviewer but does not own the queue.
- **SLO**: every new record is triaged within one business
  day of capture.
- **Triage actions**, in order:
  1. Confirm or change the `classification.bucket`. If
     changed, set `review.re_classified_from`.
  2. Fill `routing.primary_backlog` and `routing.owner_role`.
  3. Mirror the record into the right tracker:
     - Bug → customer's issue tracker (support/jira), with
       the FS id in the title or description.
     - Feature → product backlog (usually the vendor's
       product tracker); the FS record stays canonical.
     - Platform-Gap → exercise-03 workflow starts; the FS
       record is the kernel for the platform request.
  4. Set status to `triaged`.
  5. If `customer_committed: yes`, notify the customer-side
     stakeholder with the mirrored link within the DPA SLA.
- **Duplicates**: close as `duplicate-of:FS-XXXX`; do not
  merge content. Duplicate rate is a signal exercise-02
  consumes (a pattern wants two or more FS records).
- **Disagreements**: if TPM and FDE disagree on the bucket,
  the record stays `open` with both reasons documented, and
  the bucket is decided at the weekly field-to-product review
  (exercise-04). Disagreement is data about the taxonomy.

### 2.6 A worked example — three records from one week

Condensed, for realism.

```yaml
# FS-2026-0471 — bug
observation: |
  On U-02 contract summaries 2026-11-18 11:40–17:05 CET
  groundedness fell from ~0.94 to ~0.71 on the mod-107 sentinel.
evidence:
  trace_ids: [a1b2c3]
  postmortem_ids: [PM-2026-013]
classification:
  bucket: bug
  confidence: high
  reason: |
    S4-groundedness SLO breached in 28-day window; this is a
    violation of a committed SLO, so Bug.
impact:
  slo_or_metric_touched: [S4-groundedness]
  frequency: once
  severity: medium
tags: { failure_mode: F-02 }
routing: { primary_backlog: platform, owner_role: Core-ICE, status: triaged }
```

```yaml
# FS-2026-0472 — feature
observation: |
  U-02 legal asked for the ability to also summarize exhibits
  (pdf attachments) in the same workflow, scoped per tenant.
evidence: { }
classification:
  bucket: feature
  confidence: high
  reason: |
    Existing primitives (retrieval over pdfs, summary chain)
    could serve this with a new workflow step and a tenant flag.
    No new capability needed.
impact: { frequency: continuous, severity: medium }
routing: { primary_backlog: product, owner_role: PM, status: triaged }
```

```yaml
# FS-2026-0473 — platform-gap
observation: |
  During triage on 2026-11-18 oncall had to grep OTLP exports
  to find the retrieval payload for the failing summary; there
  is no first-class per-span attribute for the retrieval chunk
  ids returned, only token counts.
evidence:
  trace_ids: [a1b2c3]
  postmortem_ids: [PM-2026-013]
classification:
  bucket: platform-gap
  confidence: high
  reason: |
    No existing primitive exposes retrieval chunk ids as a
    first-class attribute. Adding it requires a change in
    the shared instrumentation layer (mod-110 ex-01), not a
    product-side wrapper.
impact: { frequency: continuous, severity: medium, slo_or_metric_touched: [MTTR] }
tags: { failure_mode: F-02 }
routing: { primary_backlog: platform, owner_role: TPM-Platform, status: triaged }
```

The three records together are the kernel of the next
exercise-02 pattern writeup (F-02 snapshot shift + retrieval
observability) and the exercise-03 platform request (first-
class retrieval-chunk attribute on the instrumentation
contract).

### 2.7 Sensitivity, residency, and retention

FS records sit at the boundary of product and customer data.

- **Default sensitivity**: `internal`, same classification as
  the pilot's working docs (mod-108 exercise-01).
- **PII-adjacent content**: observation sentences must not
  quote customer data verbatim. Link via `evidence` to the
  write-once bundle (mod-110 exercise-05) instead.
- **Residency**: the FS corpus itself may live in the vendor's
  region; bodies of linked evidence remain in the customer's
  region per mod-110 exercise-02.
- **Retention**: FS records retain for the life of the pilot
  plus one year, then an automated job reviews for retirement.
  Records that drove a platform request or a design-partner
  pattern writeup are retained for the life of the resulting
  feature.
- **DPA impact**: any record with `signoff.dpa_impact != none`
  triggers the customer legal check-in cadence (mod-108
  exercise-04).

### 2.8 Operating cadence

- **Daily capture** (continuous, by the FDE).
- **Daily triage** (FDE lead, one business day SLO).
- **Weekly field-to-product review** — exercise-04's meeting
  reads the week's FS corpus, groups into patterns, and
  elevates as needed.
- **Monthly rollup** — bucket mix (bugs vs features vs
  platform-gaps), re-classification rate, duplicate rate, and
  "closed as wontfix" rate. All four are proxies for taxonomy
  health.

### 2.9 Non-goals

The FS capture layer is explicitly **not**:

- A ticket tracker. Bugs mirror into the existing tracker;
  the FS record is a *triage artifact*, not a replacement.
- A roadmap. Exercise-04 produces the roadmap input; the FS
  corpus is the evidence base.
- A design doc. Exercise-02 and exercise-03 are the write-up
  layers; FS records are ≤ one page.
- A metrics system. Counts come from aggregating over the
  FS corpus; the system of record for metrics is mod-110.

## 3. Validation steps

Before the capture + triage pipeline is accepted:

1. **Template exists at `docs/field-signal/_template.yaml`.**
2. **`fs new` CLI (or equivalent) creates a record in under
   30 seconds**, with an id, timestamp, and all required
   fields pre-populated.
3. **At least one capture shortcut per channel in §2.1 is
   wired up.** Slack action, mod-107 regression hook, mod-110
   page hook, postmortem hook.
4. **One-day triage SLO has run for two consecutive weeks**
   without a record aging past the SLO.
5. **Every record has a `classification.reason` of at least
   one sentence**, and the reason references Q1/Q2/Q3 from
   §2.3.
6. **Mirroring is tested**: bugs appear in the customer
   tracker with the FS id in the title; features appear in
   the product tracker; platform-gaps land in the
   exercise-03 intake.
7. **Sensitivity rules enforced**: no record quotes customer
   data verbatim; all evidence links resolve via the
   write-once bundle.
8. **Monthly rollup produced** for at least one month; bucket
   mix, re-classification rate, duplicate rate, and
   `wontfix` rate are all reported.
9. **Taxonomy audit**: a sample of ten records is independently
   re-classified by a reviewer; agreement is ≥ 80 %.
10. **Exercise-02/03/04 consume the records**: at least one
    pattern writeup, one platform request, and one roadmap
    review in the last month cite FS ids.

## 4. Rubric / review checklist

Score 0–2 per dimension; 22/30 passes before the capture +
triage layer is treated as production.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Template schema complete and enforced | Freeform notes | Template exists, not enforced | YAML/JSON validated, CI checked |
| Three-bucket taxonomy applied | Everything is "feedback" | Buckets exist, misused | Q1/Q2/Q3 classifier used, reasons recorded |
| Capture cost | > 5 min per record | 2–5 min | ≤ 30 s via CLI/shortcut |
| Source coverage | Only tickets | Tickets + Slack | All nine channels in §2.1 wired |
| Evidence linkage | None | Links to tickets | trace_ids / postmortem_ids / fixtures inline |
| One-day triage SLO | Not met | Met sometimes | Met every day for two weeks |
| Mirroring into trackers | Manual, lossy | Mostly automatic | Automated with FS id in title |
| Platform-Gap discovery rate | Everything is a feature | Some caught at review | Caught at capture; routed to exercise-03 |
| Re-classification rate reported | Not measured | Measured, not acted on | Reviewed monthly, taxonomy adjusted |
| Sensitivity and residency honored | Bodies in vendor SaaS | Partial | Customer-region write-once + links |
| Retention clocks applied | None | Manual | Automated purge + evergreen-for-shipped |
| DPA impact flagged | Missed | Flagged ad hoc | Flagged on capture, routed to legal |
| Exercise-02 consumption | None | Occasional | Every pattern writeup cites ≥ 2 FS ids |
| Exercise-03 consumption | None | Occasional | Every platform request cites ≥ 2 FS ids |
| Exercise-04 consumption | None | Occasional | Weekly review reads the corpus as input |

## 5. Common mistakes

- **Classifying everything as Feature.** The tell: a long
  feature backlog and a short platform-gap list. Re-apply
  Q3 — "does serving this need a new capability?" — before
  routing.
- **Platform-Gap silently routed to product.** Product
  cannot build it; it sits for months; the customer concludes
  the vendor is unresponsive. The Q3 check is the fix.
- **Observation that is a recommendation.** "We should add
  an export feature." Rewrite: "U-02 legal asked for export
  by 2027-01." The recommendation goes in a linked design
  doc, not in the observation field.
- **Evidence by screenshot only.** Fine for context, not
  sufficient. `trace_ids`, `postmortem_ids`, or fixture ids
  make the record auditable.
- **Capture cost too high.** If the FDE skips records on
  busy days, the template is too long or the CLI is too
  slow. Cut fields or add defaults.
- **Duplicate records as "different problems."** Two records
  from two channels describing the same thing is a signal,
  not a problem. Close one as `duplicate-of` and *keep the
  count* — patterns need duplicates.
- **Classification without a reason.** The reason is the
  audit trail; without it, re-classification becomes a
  debate instead of a review.
- **Bodies quoted in observation.** Creates a secondary data
  incident if the record leaks. Link to the write-once
  bundle instead.
- **Oncall / postmortem action items that do not produce FS
  records.** The field-to-product loop never sees them.
  Mod-110 exercise-05 action items with `type: Prevent`
  that are platform-scoped are the most common miss.
- **Triage queue owned by product.** Product does not see
  the unfiltered field surface and cannot classify
  platform-gaps reliably. FDE owns triage; product is a
  reviewer.

## 6. References

- **NIST AI Risk Management Framework — Measure and Manage
  functions.** `MEASURE 3.*` and `MANAGE 4.*` anchor the
  capture-and-feedback loop used in §2.1 and §2.8.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy used
  in §2.2 `tags.owasp_ml` and §2.3 security-adjacent routing.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Technique-id vocabulary used in §2.2
  `tags.mitre_atlas` for adversarial events observed in the
  field.
  <https://atlas.mitre.org/>
- Companion exercises: exercise-02 (patterns consume FS
  corpus), exercise-03 (platform requests consume
  platform-gap records), exercise-04 (roadmap meeting reads
  the corpus), exercise-05 (knowledge base indexes
  recurring FS themes).
- Companion modules: mod-107 (eval regressions produce FS
  records); mod-108 exercise-01 (evidence packet sensitivity
  classification); mod-108 exercise-04 (DPA impact
  routing); mod-110 exercise-01 (trace_ids used as
  evidence); mod-110 exercise-04 (oncall produces FS
  records on triage); mod-110 exercise-05 (postmortem
  action items produce FS records).

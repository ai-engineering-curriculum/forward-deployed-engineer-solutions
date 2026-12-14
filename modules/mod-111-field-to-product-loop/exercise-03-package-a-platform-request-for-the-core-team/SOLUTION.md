# exercise-03 — Package a Platform Request for the Core Team · Reference Solution

## 1. Solution overview

The deliverable is a **packaged platform request (PR)** — a
single, complete, evidence-backed document the Core / Platform
team can take into their own planning process without a follow-up
meeting. It takes a `platform-gap` field-signal (FS) record, or a
`platform-gap` pattern writeup (FP) from exercise-02, and converts
it into the shape the platform team's intake expects: a problem
statement, a bounded ask, evidence, constraints, acceptance
criteria, a fallback, and a non-goals list.

Three principles separate a defensible platform request from a
feature ticket:

1. **A platform request names a *capability*, not a *fix*.** The
   FDE owns the problem; the platform team owns the primitive.
   If the request specifies an implementation, the platform team
   will — correctly — rewrite it; worse, it will be routed as a
   feature and die.
2. **Evidence is plural and traceable.** Platform work is
   expensive; the bar for prioritization is "multiple pilots,
   not one FDE's hunch." Every claim cites FS or FP ids, and
   platform-level artifacts (traces, fixtures, postmortems).
3. **The request ships with a fallback.** Pilots cannot wait
   indefinitely. The FDE names the current workaround and the
   conditions under which it stops being viable; that is the
   platform team's input to "when do we need this by."

> This exercise consumes platform-gap FS records (exercise-01)
> and platform-gap patterns (exercise-02). Its output feeds
> exercise-04 (platform requests are discussed in the roadmap-
> influence meeting) and exercise-05 (accepted requests become
> an entry in the team knowledge base). The request format
> here is the contract; downstream exercises cite PR ids and
> do not re-derive the content.

Primary references (official):

- **NIST AI Risk Management Framework — Govern and Manage
  functions.** `GOVERN 1.*` (policies and procedures),
  `GOVERN 2.*` (roles and responsibilities), `MANAGE 1.*`
  (prioritization of identified risks), `MANAGE 4.*`
  (continuous improvement) anchor why a platform request is a
  governance-grade artifact, not a Jira wish.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy for
  security-shaped capability gaps.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Technique-id vocabulary for adversarial
  gaps whose fix is a platform primitive (e.g., provenance,
  defense-in-depth).
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) the Core / Platform team's intake surface and its required fields (so this template subsets or extends theirs, not replaces), (b) the platform team's planning cadence and freeze windows, (c) the platform team's SLA on triage response, (d) the escalation path if a critical platform-gap is not accepted. -->

## 2. Worked implementation

### 2.1 When to package a platform request

A platform-gap signal is ready for packaging when **all** of the
following hold; otherwise it stays in the FS corpus or the
pattern draft.

- **Classification confirmed**: the FS record(s) are
  `bucket: platform-gap` with `confidence: medium` or higher,
  or the FP pattern writeup is `in product review` or later.
- **Plurality or severity**: the gap is observed in ≥ 2
  pilots or has produced an SLO breach / customer-committed
  obligation miss in one pilot.
- **Workaround characterized**: the FDE can describe the
  current workaround and its breaking conditions. "No
  workaround" is also a valid characterization — state it
  explicitly.
- **FDE agreement**: at least one other FDE lead has read
  the draft and agrees the gap is platform-shaped, not
  product-shaped. (See exercise-02 §2.3 Q3.)

### 2.2 Request schema and template

Requests live in-repo at `docs/platform-requests/PR-YYYY-NNN-<slug>.md`.
Target length: 3–5 pages rendered; longer is fine if the
evidence section grows. The template:

```markdown
# PR-2026-004 — <capability name, not fix name>

**Status**: draft | submitted | in triage | accepted | deferred | declined | superseded-by:PR-XXX
**Author**: fde@team · **Last updated**: 2026-12-05
**Platform intake owner**: TPM-Platform
**Related artifacts**: FP-2026-004, FS-2026-0471, FS-2026-0468,
FS-2026-0463, PM-2026-013

## Problem statement (≤ 6 lines)
<What is the capability that is missing? Phrase as the smallest
*job* the platform cannot do today. Not "we need to add X";
rather "today the platform cannot Y, which means Z."
No implementation detail.>

## Why platform, not product (≤ 4 lines)
<The one-paragraph argument for why the Core team owns this.
Reference the three-question classifier (exercise-01 §2.3)
and the pattern writeup (exercise-02) if applicable.>

## Evidence
### Field-signal records
| FS id | Tenant | Source | One-line observation |
|---|---|---|---|
| FS-2026-0471 | U-02 | oncall | ... |
| FS-2026-0468 | U-05 | eval  | ... |
| FS-2026-0463 | U-02 | 1on1  | ... |

### Pattern writeups
- FP-2026-004 (accepted in product review on 2026-11-28)

### Platform-level artifacts
- PM-2026-013 — F-02 postmortem, action item AI-2 ("canary
  gate keys on `gen_ai.response.model`") open.
- Mod-107 fixture family `F-02-*` currently green but with a
  manual re-qualification step on every provider snapshot.
- Mod-110 oncall dashboard panel "model snapshot drift" —
  does not exist; this request would add it.

## Current workaround and its limits
- **Workaround today**: operator detects via oncall → manual
  rollback of prompt / model pin.
- **Why it works for now**: two active pilots; low snapshot
  roll frequency.
- **Where it breaks**: when ≥ 3 pilots are active, mean time
  between rolls drops below MTTR of manual rollback;
  customer trust impact crosses DPA notification threshold.
- **Estimated breaking date**: 2027-Q1 at current pilot
  growth.

## Constraints the platform must honor
- Must preserve: existing `gen_ai.*` semantic conventions
  (mod-110 ex-01); no vendor lock.
- Must preserve: the "latest" tier pilots that opted in to
  auto-rolls.
- Must preserve: data residency (mod-110 ex-02), DPA
  retention (mod-108 ex-04).
- Must preserve: mod-109 canary-gate shape; the request
  augments, does not replace.
- Backwards compatibility: the capability must be
  opt-in per tenant; existing pilots unchanged until opted.

## Acceptance criteria (what "done" means)
1. **Capability**: the platform exposes a per-tenant policy
   for "qualified model snapshot" that the gateway, canary
   gate, and eval harness all read from a single source of
   truth.
2. **Observability**: `gen_ai.response.model` drift is
   emitted as a first-class signal (metric + log + alert
   hook) with ≤ 1-minute detection.
3. **Enforcement modes**: three — `alert-only`, `block`,
   `auto-rollback`. Default is `alert-only`; per-tenant
   overrides.
4. **Backwards compatibility**: a pilot that sets no policy
   gets `alert-only` by default; no existing pilot's
   behavior changes.
5. **Tests**: the capability has ≥ 1 mod-107 fixture family
   exercising each enforcement mode; mod-109 CI gates on
   the fixtures.
6. **Documentation**: the capability has an entry in the
   platform runbook (mod-110 ex-04) with a kill-switch
   recipe; postmortem taxonomy (mod-110 ex-05) adds the
   enforcement mode to the classification tags.

## Scope and non-goals
- **In scope**: the primitive plus its wiring into canary,
  gateway, and eval harness.
- **Out of scope**:
  - Provider-side APIs we do not control.
  - A general-purpose feature-flag system (other requests
    cover this).
  - Rewriting the prompt registry.

## Measuring success and regression
- **Success metric**: 60-day period with ≥ 1 provider
  snapshot roll observed and zero F-02 incidents across
  pilots that opted in to `block` or `auto-rollback`.
- **Regression metric**: any F-02 incident whose root
  cause names "snapshot drift" after the capability is
  shipped and enabled is reviewed as a regression.
- **Dashboards**: new panel "pinned-snapshot compliance %"
  on the exercise-02 oncall dashboard.

## Dependencies on other teams
- Mod-109 gating team: canary-gate hook change.
- Mod-110 oncall team: runbook and dashboard updates.
- Mod-108 compliance: review of enforcement modes against
  DPA language.
- Customer-side TPMs: tenant-level policy signoff.

## Fallback
If the request is deferred beyond 2027-Q1:
- FDE will continue manual rollback as workaround.
- Maximum pilots we can support without this: ~4.
- Beyond 4, new pilots are declined until the capability
  ships.
- This fallback is an explicit input to exercise-04
  (roadmap-influence) escalation.

## Risks of accepting vs deferring
- **Risk of deferring**: trust erosion in active pilots;
  reduced pilot capacity; DPA renegotiation risk.
- **Risk of accepting**: platform engineering cost;
  additional surface area to maintain; opt-in-by-default
  may reduce early adoption.
- **Estimate (FDE hand-wave, platform team re-estimates)**:
  "small-medium" platform effort; "large" organizational
  effort due to cross-team coordination.

## Reviewers
| Role | Name/role | Signoff date |
|---|---|---|
| FDE Lead (vendor) | fde-lead | pending |
| TPM-Platform | tpm-platform | pending |
| PM (product) | pm-product | pending |
| Security review | sec-lead | pending |
| Customer TPM (U-02) | customer-tpm | pending |

## Decision log
<Timestamped decisions during triage; populated by the
platform team.>
```

### 2.3 Where each section earns its place

Each section exists because its absence has caused a request
to fail in prior pilots. The section-by-section rationale:

- **Problem statement.** If the problem is not phrased
  independently of the fix, the platform team's first move
  is to reject the implementation; the problem disappears
  with it.
- **Why platform, not product.** Pre-empts the single
  most common mis-routing. Short — four lines or less.
- **Evidence.** Platform teams prioritize against multiple
  signals; a single-pilot request is harder to justify.
- **Current workaround and its limits.** Converts "we need
  this" into "we need this by *X* under *Y* conditions."
  Without it, the request has no priority.
- **Constraints the platform must honor.** Shows the FDE
  understands the blast radius. Platform teams accept
  requests faster from FDEs who have done this work.
- **Acceptance criteria.** The contract the platform team
  signs up to. Without it, "done" becomes a negotiation
  after the fact.
- **Scope and non-goals.** The scope-creep guard. Platform
  teams add work during design if non-goals are missing.
- **Measuring success and regression.** The write-back
  into the FS corpus; also what exercise-04 reports on
  quarterly.
- **Dependencies on other teams.** Platform teams will not
  accept a request that is implicitly cross-team work;
  naming it lets them coordinate.
- **Fallback.** The only input the platform team has about
  urgency that is not "the FDE is worried." It also makes
  escalation tractable.
- **Risks of accepting vs deferring.** Forces the FDE to
  argue both sides. Reviewers will trust the request
  more if the FDE has already written the "no" argument.
- **Reviewers and decision log.** Audit trail. Especially
  important for security- or compliance-adjacent
  capabilities (mod-108).

### 2.4 Routing and intake mechanics

- **File location**: the platform team's intake tracker
  owns the canonical ticket; the markdown in
  `docs/platform-requests/` is the FDE-side evergreen
  version. Both reference each other by id.
- **Submission**: the FDE submits via the platform
  team's intake form or API; include the PR markdown
  URL as the primary description.
- **Mirror**: a copy in the pilot's VCS makes the
  request searchable across the FDE team; the canonical
  state of the request is the platform tracker.
- **Triage SLA**: by default, the platform team's
  own SLA. If no SLA exists, the FDE lead and
  TPM-Platform agree on a target during the pilot
  signoff.
- **Escalation**: if triage misses SLA, the FDE
  escalates via the TPM-Platform and raises the
  request at the next exercise-04 roadmap-review
  meeting. Escalation is not confrontational — it is
  the documented path.
- **Status syncing**: a weekly bot (or a manual
  Friday pass) syncs status from the platform
  tracker back into the FDE-side markdown. Stale
  status is a review-grade defect.

### 2.5 Sensitivity and residency

Platform requests often cross customer boundaries and must
respect the same rules as patterns (exercise-02 §2.6).

- Evidence references pilots by code (U-02), not by
  customer name, in the canonical artifact.
- A customer-facing variant (if needed for a jointly-
  governed platform decision) is produced separately,
  containing only that customer's evidence rows.
- Security-sensitive capabilities (prompt-injection
  defence, access logging, data-plane primitives) are
  flagged for the mod-108 reviewer; the request is then
  classified according to mod-108 exercise-01 rules
  before any wider distribution.
- Retention: PR documents retain for the life of the
  resulting capability plus one year; `declined` /
  `deferred` requests retain for one year with a
  revisit trigger.

### 2.6 Operating cadence

- **Per platform-gap pattern**: one PR drafted within
  one biweekly cycle of pattern acceptance (exercise-02).
- **Weekly**: FDE lead reviews open PR statuses and
  blockers.
- **Biweekly**: TPM-Platform + FDE lead triage sync; no
  new meeting — piggyback on the roadmap-review
  (exercise-04).
- **Monthly**: PR health rollup — submitted,
  accepted-rate, mean time to triage, mean time to
  acceptance. Rate < 50 % acceptance across a quarter
  is a signal that the request format or the
  prioritization process needs a review.

### 2.7 Non-goals of this exercise

The platform request is explicitly **not**:

- A design document. The platform team writes the design
  doc as part of its planning.
- A roadmap entry. Exercise-04 decides the roadmap
  conversation; the PR is input.
- A support ticket. Bugs route through the customer's
  issue tracker, not here.
- A customer artifact. The PR is an internal vendor
  artifact; customer-facing variants are redacted.
- A vehicle for FDE advocacy. If the FDE cannot write
  the "risks of accepting" section honestly, the
  request is not ready.

## 3. Validation steps

Before a platform request is submitted:

1. **Template populated**: every section present; no
   `TBD` other than the platform team's own fields
   (status, decision log).
2. **Problem statement independent of fix**: reviewer can
   name the capability without reading any implementation
   text.
3. **Evidence plurality**: ≥ 2 FS records across sources
   or pilots, or one high-severity record with a DPA
   obligation at stake.
4. **Workaround + breaking condition** explicit.
5. **Acceptance criteria machine-readable where
   possible**: metrics named, fixture ids referenced.
6. **Constraints & non-goals** both filled.
7. **Dependencies named**: at least mod-107, mod-109,
   mod-110 teams if the gap is instrumentation-adjacent.
8. **Fallback plan** is concrete and dated.
9. **Second-FDE review**: at least one FDE other than
   the author has read and agreed the gap is platform-
   shaped.
10. **Submitted via the platform team's intake**, not
    DM'd to an engineer; audit trail exists.
11. **Mirrored in-repo** with status sync in place.
12. **Sensitivity respected**: pilot codes only; security
    reviewer looped in if applicable.

## 4. Rubric / review checklist

Score 0–2 per dimension; 24/34 passes before submission.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Problem statement independent of fix | Prescribes the fix | Mixed | Capability named, implementation absent |
| Why-platform argument present | None | Vague | Specific, cites classifier |
| Evidence plurality + traceable | 0–1 | 2 FS ids | 3+ or single-high-severity + obligation |
| Platform-level artifacts linked | None | One | Postmortem + fixture + telemetry |
| Workaround characterized | None | Named | Named + breaking conditions + date |
| Constraints explicit | None | SLOs only | SLOs + workflows + guardrails + residency |
| Acceptance criteria machine-readable | Narrative only | Partial | Metrics + fixture ids + modes |
| Non-goals named | None | One | Multiple and specific |
| Scope bounded | Unbounded | Partial | Clear bounds with rationale |
| Dependencies on other teams named | None | Partial | All downstream teams named |
| Fallback plan concrete | None | Vague | Named + breaking date + capacity note |
| Risks of accepting + deferring | One side | Both vague | Both specific, honest |
| Reviewers listed and timed | None | Partial | All roles present with signoff plan |
| Submission via intake | DM / Slack | Form only | Form + mirrored artifact |
| Status sync | None | Manual | Automated or weekly reviewed |
| Second-FDE review | None | Informal | Required + recorded |
| Sensitivity + residency honored | Customer names | Codes mostly | Codes + redacted variants prepared |

## 5. Common mistakes

- **Prescribing the implementation.** "Add a flag to the
  gateway that ..." The platform team will push back on
  scope, implementation, or both. Stay at the capability
  level.
- **Single-pilot evidence without severity.** Platform
  teams prioritize on cross-pilot risk; a single-pilot
  request needs either a DPA / SLO stake or explicit
  acknowledgement that the request is pilot-specific and
  may be deferred.
- **No workaround section.** Platform teams read this as
  "no urgency." Fill it, even if the workaround is
  "none exists."
- **Acceptance criteria that read as a feature spec.**
  The platform team should not feel locked into a
  specific design. Criteria are about outcomes and
  instrumentation, not UI or endpoints.
- **Missing non-goals.** Reviewers then add scope; the
  request becomes a quarter-long effort for what should
  have been a sprint.
- **No dependencies section.** If the request requires
  mod-109 CI changes and mod-110 runbook changes, the
  platform team will reject the request as "cross-team
  coordination the FDE should have done first."
- **Fallback plan that is "escalate."** Escalation is a
  process, not a plan. The fallback should describe
  what the FDE will do in the field while the platform
  team works.
- **Advocacy framing.** If the "risks of accepting"
  section is empty or thin, the reviewer reads the
  whole doc as advocacy. Write both sides.
- **No measurement of success.** The platform team
  ships the capability, the FDE never confirms the
  original problem is gone. Six months later the same
  pattern re-emerges. Quarterly revisit per exercise-04.
- **Shipped to a DM or Slack thread.** No audit trail;
  the request cannot be prioritized against others.
  Always via intake.
- **Customer-identifying narrative in the internal
  artifact.** Use codes; keep the redacted variant
  separate and link it.

## 6. References

- **NIST AI Risk Management Framework — Govern and
  Manage functions.** `GOVERN 1.*`, `GOVERN 2.*`,
  `MANAGE 1.*`, `MANAGE 4.*` anchor §2.1 (classification),
  §2.2 (reviewers), and §2.6 (cadence and prioritization).
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy
  used for security-shaped capability gaps (§2.2
  classification tags; §2.5 sensitivity routing).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Technique-id vocabulary for
  adversarial gaps requiring platform primitives (e.g.,
  provenance, defense-in-depth).
  <https://atlas.mitre.org/>
- Companion exercises: exercise-01 (platform-gap FS
  records are the seed); exercise-02 (patterns feed
  this request); exercise-04 (the roadmap-influence
  meeting is where PR status is discussed); exercise-05
  (accepted PRs index into the knowledge base).
- Companion modules: mod-107 (fixture families named in
  acceptance criteria); mod-108 exercise-01
  (sensitivity classification); mod-108 exercise-04
  (DPA review for enforcement-mode changes); mod-109
  (canary gates that read the new capability); mod-110
  exercise-01 (instrumentation vocabulary referenced in
  requests); mod-110 exercise-04 (runbook updated by
  acceptance criteria); mod-110 exercise-05 (postmortem
  action items often seed requests).

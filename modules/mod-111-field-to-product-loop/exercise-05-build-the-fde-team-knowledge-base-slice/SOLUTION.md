# exercise-05 — Build the FDE Team Knowledge Base Slice · Reference Solution

## 1. Solution overview

The deliverable is a **structured, searchable knowledge-base (KB)
slice** owned by the FDE team that indexes the recurring, re-usable
outputs of the field-to-product loop: patterns (FP), platform
requests (PR), postmortem action items, playbooks, "how we handled
X" writeups, and roadmap-note outcomes. The slice is the artifact
a new FDE joining the pod reads to avoid re-learning the pilot,
and the artifact a sponsor or reviewer reads to understand the
team's institutional memory.

Three principles separate a defensible KB slice from a wiki
graveyard:

1. **The KB is for *reuse*, not completeness.** Only artifacts
   that another FDE will consult in a future pilot belong here.
   One-off notes stay in the pilot repo.
2. **Each entry has an owner and a freshness contract.** An
   entry without an owner is a liability; an entry without a
   review date becomes misinformation the moment the world
   changes. Both are mandatory.
3. **Linking beats copying.** The KB links to canonical
   artifacts (FS/FP/PR/PM ids, mod-107 fixtures, mod-110
   dashboards). Copies drift; links decay predictably and can
   be audited.

> This exercise consumes exercise-01 (FS records), exercise-02
> (patterns), exercise-03 (platform requests), and exercise-04
> (roadmap notes). Its output is a persistent slice of the
> organization's knowledge graph that future pilots, future
> FDEs, and the Core / Platform team all read. The schema here
> is the contract; follow-on modules (mod-112 consulting craft)
> consume these entries for storytelling.

Primary references (official):

- **NIST AI Risk Management Framework — Govern function.**
  `GOVERN 1.*` (policies and procedures documented),
  `GOVERN 2.*` (roles and accountability), `GOVERN 6.*`
  (lifecycle of AI risks across the organization) anchor
  why a durable knowledge base is a governance obligation,
  not a convenience.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy tags
  for security-adjacent KB entries (incident playbooks,
  threat-model writeups).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Technique-id vocabulary for KB entries
  that document adversarial handling.
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) which KB platform the organization already uses (Notion, Confluence, in-repo markdown, custom), (b) what sensitivity classifications the KB platform supports, (c) whether customer-specific content can live in the shared KB or must be siloed per pilot, (d) retention / disposition policies for KB entries. -->

## 2. Worked implementation

### 2.1 What belongs in the KB — and what does not

**In scope** — entries another FDE will consult on a future
pilot, or an auditor on a future review:

- **Pattern writeups (FP) accepted or wontfix with a
  non-trivial reason** from exercise-02.
- **Platform requests (PR) accepted or declined** from
  exercise-03, with their decision log.
- **Playbooks** — "how to triage F-02," "how to run the
  biweekly roadmap meeting," "how to redact a pattern for
  customer sharing."
- **"How we handled X" writeups** — the condensed story of
  a hard incident or a hard design call. Links out to
  postmortems and patterns; does not duplicate them.
- **Templates** — the FS, FP, PR, and roadmap-note
  templates, with versioning.
- **Taxonomy** — the failure-mode (F-ID) and classification
  tag lists, with the version pinned at the time of each
  pilot.
- **Decision records** — ADR-style writeups for decisions
  the team made about the field-to-product loop itself
  (e.g., "why we moved to biweekly roadmap meetings").
- **Contact and ownership map** — which role (not person)
  owns which domain, which product/platform area the FDE
  pod currently covers.

**Out of scope** — belongs elsewhere:

- Pilot-specific config, credentials, customer PII
  (pilot repos; mod-108 ex-01 handling).
- In-flight FS records before triage (FS corpus; too noisy
  to index).
- Postmortems themselves (mod-110 ex-05); the KB links to
  them but does not duplicate the body.
- Marketing case studies (the customer-facing variants
  from exercise-02; KB links to them for internal use
  only when permission allows).
- Anything the FDE would not re-read in six months.

### 2.2 KB structure — the slice layout

The slice lives in a single section of the organization's KB
platform with a flat-ish hierarchy (deep trees are a wiki
smell).

```
/fde/
├── index.md                      # auto-generated index of entries
├── patterns/                     # accepted and wontfix FPs
│   ├── FP-2026-004-snapshot-drift.md
│   └── ...
├── platform-requests/            # accepted and declined PRs
│   ├── PR-2026-004-snapshot-pinning.md
│   └── ...
├── playbooks/                    # how-to-do-X entries
│   ├── pb-triage-F02.md
│   ├── pb-run-roadmap-meeting.md
│   └── pb-redact-for-customer.md
├── how-we-handled/               # case stories
│   ├── hw-2026-U02-snapshot-shift.md
│   └── ...
├── templates/                    # canonical templates
│   ├── fs-template.yaml
│   ├── fp-template.md
│   ├── pr-template.md
│   └── roadmap-note-template.md
├── taxonomy/                     # pinned tag lists
│   ├── failure-modes.md
│   ├── owasp-ml-pin.md
│   └── atlas-pin.md
├── decisions/                    # ADR-style decision records
│   ├── adr-001-biweekly-roadmap.md
│   └── ...
└── ownership/
    ├── pods.md                   # pod → pilot map (roles only)
    └── roles.md                  # role definitions
```

A single `index.md` is auto-generated from the frontmatter of
every entry; no human maintains the index. (If the KB
platform supports structured search, the index is replaced
by a saved query.)

### 2.3 Entry schema (frontmatter)

Every KB entry carries YAML frontmatter that drives the
index, search, and freshness audits.

```yaml
---
id: FP-2026-004                 # canonical id of the artifact
kind: pattern | platform-request | playbook | how-we-handled | template | taxonomy | adr | ownership
title: Silent provider snapshot shifts erode trust in committed groundedness
owner: fde-lead                 # role, not person
reviewers: [tpm-platform, pm-product]
status: accepted | wontfix | declined | draft | superseded-by:XXX
created: 2026-12-04
last_reviewed: 2026-12-04
next_review: 2027-03-04         # evergreen-contract; mandatory
tags:
  failure_mode: F-02
  owasp_ml: ML06
  mitre_atlas: n/a
  modules_touched: [mod-109, mod-110, mod-111]
  pilots_informed_by: [U-02, U-05]   # codes only
  sensitivity: internal | internal-redacted | public
related:
  fs: [FS-2026-0471, FS-2026-0468, FS-2026-0463]
  fp: []
  pr: [PR-2026-004]
  pm: [PM-2026-013]
  dashboards: [grafana://pinned-snapshot-compliance]
---
```

Rules:

- **`owner` is a role, not a person.** Roles rotate; the
  entry does not.
- **`next_review` is mandatory.** Default: 90 days from
  `last_reviewed` for patterns and PRs; 180 days for
  playbooks; 30 days for taxonomy. Entries past
  `next_review` surface in the audit (§2.6) and either get
  re-reviewed, superseded, or retired with a reason.
- **`related`** is the KB's primary navigation surface.
  Entries without `related` are usually a sign of a
  one-off note that should not be in the KB.

### 2.4 Entry body patterns (short worked examples)

Not every kind has the same body shape. Three worked
patterns.

#### 2.4.1 A `pattern` entry (slim mirror of the FP document)

The KB entry is not a copy of the FP writeup; it is a slim
pointer plus the parts an FDE will actually re-read.

```markdown
# FP-2026-004 — Silent provider snapshot shifts

**Status**: accepted (roadmap note RN-2026-12-04)
**Shipped as**: PR-2026-004 (target 2027-Q1)

## TL;DR
Provider silently rolled `gpt-4o-mini`. Canary gate did not
key on `gen_ai.response.model`. S4-groundedness breached on
U-02. Platform decided: expose per-tenant snapshot-pin policy
(`alert-only`/`block`/`auto-rollback`). Measured by new
"pinned-snapshot compliance %" panel.

## When to re-read this
- You see F-02 or hear "model changed under us" in a pilot.
- You are designing a new tenant policy around model routing.
- A new pilot is onboarded and needs a snapshot policy.

## Links
- Full pattern writeup: `docs/field-patterns/FP-2026-004.md`
- Platform request: `docs/platform-requests/PR-2026-004.md`
- Driving postmortem: `docs/postmortems/PM-2026-013.md`
- Dashboard: `grafana://pinned-snapshot-compliance`
- Mod-107 fixture family: `F-02-snapshot-shift-2026Q4`

## What changed
- Policy now opt-in per tenant.
- Default is `alert-only`; U-02 opted into `block`.
- Mod-109 canary gate updated 2027-01-15.
```

#### 2.4.2 A `playbook` entry (operational)

Playbooks are short and prescriptive — step-by-step for a
recurring job.

```markdown
# PB — Triage F-02 (model-vendor regression) in the field

## When to use
- Mod-110 oncall identified a response-model drift.
- Groundedness fixture flipped red.
- Customer sponsor used the words "model changed."

## Steps
1. Open the oncall runbook step F-02 (mod-110 ex-04).
2. Capture `gen_ai.response.model` from the affected trace;
   compare with `gen_ai.request.model` policy on the tenant.
3. If pinning is `block` or `auto-rollback`, confirm the
   gate fired; if `alert-only`, invoke manual rollback.
4. Open an FS record (`fs new oncall`) if one is not already
   open; classify as bug if SLO breached, platform-gap if
   the gate failed to key on response-model.
5. Trigger mod-107 F-02 fixture family re-run on the
   previous snapshot; confirm green.
6. If pilot is on `alert-only` and sponsor is
   concerned, offer a 24-h switch to `block` with a
   rollback plan.
7. Postmortem: if SLO burned > 25 %, exercise-05 (mod-110)
   applies.

## Do not
- Change tenant policy without TPM-customer signoff.
- Rewrite prompt mid-incident.
- Patch the canary gate inline; file FS and route to
  mod-109 team.

## Supersedes
- PB-2026-002 (pre-PR-2026-004 era).
```

#### 2.4.3 A `how-we-handled` entry (narrative, case-form)

One per notable field event; a story another FDE can read
for intuition.

```markdown
# HW-2026-U02-snapshot-shift

## One-paragraph recap
On 2026-11-18, two days before U-02's quarterly
review, the provider silently rolled `gpt-4o-mini`
and groundedness fell from ~0.94 to ~0.71 on the
mod-107 sentinel. We detected via SLO burn (S4),
pinned the prior snapshot manually, and ran a
blameless postmortem (PM-2026-013) that produced
the FP-2026-004 pattern and PR-2026-004 request.

## What we did well
- Captured an FS record during triage, not after.
- Facilitator ≠ IC in the postmortem.
- Scribe produced a decision log in the roadmap
  meeting; FP-2026-004 was accepted in one cycle.

## What was hard
- No first-class signal for response-model drift
  (now PR-2026-004).
- Customer sponsor framing "model changed" was
  fair and sharp; we had to be honest that the
  defense was manual.

## Lessons for next time
- Default new pilots to `alert-only` snapshot
  policy from day one.
- Propose `block` mode at the first sponsor
  trust-conversation, not after a breach.

## Links
- PM-2026-013 (postmortem)
- FP-2026-004 (pattern)
- PR-2026-004 (platform request)
- RN-2026-12-04 (roadmap note)
```

### 2.5 Capture, write, and update workflow

- **Capture triggers** (auto or ~2-min manual step):
  - Pattern writeup transitions to `accepted` or `wontfix`
    (exercise-02) → KB entry drafted.
  - Platform request transitions to `accepted` or
    `declined` (exercise-03) → KB entry drafted.
  - Postmortem closes with a recurring pattern (mod-110
    exercise-05) → `how-we-handled` entry seeded.
  - Taxonomy pin changes in a pilot → taxonomy entry
    updated.
  - Decision about the field-to-product loop itself
    (exercise-04) → ADR entry.
- **Write cadence**: the FDE drafting the artifact owns
  the KB entry. KB entry is written within one business
  week of the trigger; otherwise the artifact goes
  stale fast.
- **Review**: at least one non-author reviewer signs off
  before `status: accepted` lands. Reviewer is named in
  the frontmatter.
- **Update**: entries are updated — not rewritten — when
  the underlying artifact changes. Each update bumps
  `last_reviewed` and resets `next_review`.
- **Supersede**: a replaced entry's `status` becomes
  `superseded-by:<new id>`; it is not deleted.

### 2.6 Freshness audit (the mechanism that keeps the KB alive)

A scheduled audit (weekly or biweekly) reads every entry's
frontmatter and produces a report:

- **Overdue**: entries whose `next_review` has passed.
- **Orphaned**: entries whose `related` artifacts no
  longer exist or have been superseded.
- **Unowned**: entries whose `owner` role no longer
  exists in the pod map.
- **Untagged**: entries with missing or malformed tags
  (schema validation).
- **Supersede chains**: entries that superseded others
  but kept the old `related` links.

Three outcomes for every overdue entry:

1. **Re-review** — confirm still accurate, update
   `last_reviewed`, extend `next_review`.
2. **Supersede** — write a new entry, mark the old one
   `superseded-by`.
3. **Retire** — move to `/fde/_retired/` with a
   one-line reason; frontmatter kept for audit.

A "KB health" report circulates to the FDE pod monthly;
> 20 % overdue is a smell that the audit is not being
acted on.

### 2.7 Sensitivity, residency, and sharing

- **Default classification**: `internal`.
- **Internal-redacted**: entries where cross-pilot
  patterns are generalized without naming other pilots'
  codes. Customer-facing shared variants are always
  internal-redacted first; the customer-facing copy is
  derived from the redacted entry.
- **Public**: never by default. Any KB entry promoted to
  public requires MSA / DPA review and the customer's
  written acknowledgement when customer context is
  referenced (mod-108 exercise-04).
- **Residency**: KB content is not customer data; the
  vendor-residency KB platform is acceptable *if* no
  customer-identifying bodies land inside the entry.
  Links out to customer-region artifacts are fine.
- **Retention**:
  - Patterns / PRs / ADRs: life of the capability + 1 y.
  - Playbooks: life of the practice; retired entries
    kept for 1 y after retirement.
  - How-we-handled: 3 y (informal institutional memory).
  - Retired entries: 1 y before deletion; deletion
    logged in an audit entry.

### 2.8 Discoverability

- **Index** — auto-generated from frontmatter; filterable
  by tag, owner, status, and age.
- **Saved queries** — "all overdue patterns," "all
  F-02 entries," "all accepted PRs in the last year."
- **Onboarding read-list** — a curated subset (playbooks,
  top-5 patterns, and top-3 how-we-handled) marked
  `onboarding: true` in frontmatter. A new FDE reads
  this on day one.
- **Cross-reference check** — a small CI step validates
  that `related` ids resolve and that artifact statuses
  match (e.g., no entry claims `shipped` while its PR
  is still `in triage`).

### 2.9 Operating cadence

- **Weekly** — KB captures land for any pattern / PR /
  postmortem that closed in the week.
- **Monthly** — KB health report (overdue %, orphaned %,
  unowned %). Triaged in the roadmap-influence meeting
  (exercise-04) under escalations if any category > 20 %.
- **Quarterly** — taxonomy pin reviewed; onboarding
  read-list refreshed; retired entries past retention
  deleted with an audit entry.

### 2.10 Non-goals

The KB slice is explicitly **not**:

- A wiki dump of every pilot artifact. Only reusable
  content belongs.
- A substitute for the canonical artifacts (postmortems,
  FS/FP/PR docs). It links; it does not replace.
- A marketing surface. Case studies derive from the KB
  but are separate.
- A code repository. Fixture definitions live in
  mod-107's harness; runbooks live in mod-110; the KB
  links to them.
- A single FDE's notes. Entries are role-owned and
  reviewed.

## 3. Validation steps

Before the KB slice is treated as established:

1. **Structure (§2.2) exists** in the organization's KB
   platform with the eight folders populated or empty-but-
   ready.
2. **Frontmatter schema validated** by CI or a periodic
   script; invalid entries fail the health report.
3. **At least ten entries land** in the first 60 days:
   two patterns, two platform requests, two playbooks,
   two how-we-handled, two templates.
4. **Owner + next_review set on every entry**; audit
   script reports zero unowned entries after the first
   month.
5. **Freshness audit runs** on a schedule; overdue
   list circulates monthly.
6. **Onboarding read-list** marked and tested on a
   new FDE joining the pod.
7. **Supersede chains** tested: a replaced entry's
   status points at the new one, links resolve.
8. **Sensitivity respected**: no entry contains
   customer bodies; redactions exist for anything
   shared with customers.
9. **Retention policy applied**: retired entries live
   in `_retired/` with a reason; deletion logged.
10. **Cross-references validated** by CI: broken ids
    fail the build.

## 4. Rubric / review checklist

Score 0–2 per dimension; 24/34 passes before the KB slice
is treated as production.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Structure in place | Freeform | Partial | §2.2 layout + index auto-generated |
| Frontmatter schema enforced | Freeform | Drift | CI-validated |
| Owner (role) on every entry | Missing | Mixed | 100 % role-owned |
| `next_review` on every entry | Missing | Mixed | 100 % set with cadence per kind |
| Freshness audit running | None | Manual | Scheduled with monthly report |
| Overdue % reviewed and acted on | Ignored | Reviewed, not acted | ≤ 20 % and shrinking |
| Supersede policy | Entries deleted | Mixed | Role-superseded chain preserved |
| Onboarding read-list | None | Informal | Curated and tested on new FDE |
| `related` links populated | None | Partial | Each entry links FS/FP/PR/PM |
| Cross-reference validation | None | Manual | CI-validated |
| Sensitivity + residency honored | Customer names | Codes mostly | Codes + redactions ready |
| Retention policy applied | None | Manual | Automated retire + delete log |
| Capture cadence (weekly) | Rarely | Intermittent | Weekly, with triggers |
| KB health report (monthly) | None | Ad hoc | Regular + escalates in roadmap meeting |
| Taxonomy pin fresh | Stale | Stale beyond 180 d | Reviewed quarterly |
| Playbooks exercised | Never | Occasionally | During drills (mod-110 ex-04) |
| Governance link cited | None | Vague | Cites NIST AI RMF `GOVERN 1.*`/`2.*`/`6.*` |

## 5. Common mistakes

- **Treating the KB as a wiki dump.** The KB accumulates
  stale content; the signal-to-noise ratio drops;
  nobody reads it. Rule: if it is not reusable, it
  does not belong.
- **Entries without an owner role.** When the person
  leaves, the entry becomes unmaintainable.
- **No `next_review`.** Entries age into misinformation
  silently. Mandatory frontmatter, enforced by CI.
- **Copying the postmortem body into the KB.** Links
  decay predictably; copies rot invisibly. Link.
- **Overdue list ignored.** The audit must be acted on,
  not just circulated. Escalation path via
  exercise-04 is the lever.
- **Supersede by deletion.** Replaced entries carry
  institutional memory; delete only after retention.
- **Onboarding read-list not curated.** Means new FDEs
  read either everything (and remember nothing) or
  nothing (and re-learn the pilot).
- **Customer names in the entry body.** Even with
  classification, it is a redaction accident waiting to
  happen. Use codes; produce a separate redacted copy
  for customer sharing.
- **No cross-reference validation.** Broken `related`
  links hollow out the KB; CI catches them.
- **KB on a different system than the FDE's daily
  tools.** Context-switch cost kills adoption. Keep
  the KB where the FDE already works.
- **Pattern entries that duplicate the FP writeup.**
  Two sources of truth → one goes stale → the one
  linked from the roadmap note is wrong. KB entry is
  the slim pointer, not the body.

## 6. References

- **NIST AI Risk Management Framework — Govern
  function.** `GOVERN 1.*`, `GOVERN 2.*`, `GOVERN 6.*`
  anchor §2.1 (what belongs), §2.3 (ownership
  frontmatter), and §2.7 (sharing / retention).
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy
  used for security-adjacent KB entries (§2.3 tags,
  §2.4.2 playbook example).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Technique-id vocabulary for KB
  entries documenting adversarial handling.
  <https://atlas.mitre.org/>
- Companion exercises: exercise-01 (FS records seed
  "how-we-handled" entries); exercise-02 (patterns are
  the backbone of the KB); exercise-03 (platform
  requests become KB entries on accept / decline);
  exercise-04 (roadmap notes drive ADR entries and
  escalate KB health issues).
- Companion modules: mod-107 (fixture families
  referenced by playbooks and patterns); mod-108
  exercise-01 (KB sensitivity classification); mod-108
  exercise-04 (external sharing requires DPA review);
  mod-109 (canary and CI gate behavior documented in
  playbooks); mod-110 exercise-01 (instrumentation
  vocabulary indexed in the taxonomy); mod-110
  exercise-04 and exercise-05 (playbooks and
  "how-we-handled" entries are the field-side mirrors
  of the oncall and postmortem artifacts); mod-112
  (consulting craft consumes KB entries for
  storytelling).

# exercise-04 — Run a Roadmap-Influence Meeting with Data · Reference Solution

## 1. Solution overview

The deliverable is a **recurring, data-driven roadmap-influence
meeting** between FDE and the product + platform leadership that
consumes the field-signal (FS) corpus from exercise-01, the
pattern writeups (FP) from exercise-02, and the platform
requests (PR) from exercise-03 — and converts them into prioritized,
dated decisions on the vendor's roadmap. It is the forum where
"the field is telling us X" meets "here is what we will ship, and
when."

Three principles separate a defensible roadmap-influence meeting
from a status update:

1. **The meeting runs on evidence, not opinion.** Every agenda
   item references FS / FP / PR ids and rollup metrics. If an
   FDE walks into the meeting with a claim that has no id, the
   claim gets deferred to the next meeting after capture.
2. **The output is decisions with owners and dates.** The meeting
   is not "we discussed." Status transitions — accept, defer,
   decline, escalate — are recorded live. Items without a status
   transition at end of meeting are not "pending"; they are
   rolled back to their last state with a reason.
3. **Shared venue, divided responsibilities.** Product owns
   prioritization; FDE owns field evidence; platform owns
   feasibility; customer-side TPM (when invited) owns
   acceptability. Divided responsibilities produce a legible
   decision; shared responsibility produces consensus theater.

> This exercise consumes exercise-01 (FS), exercise-02 (FP), and
> exercise-03 (PR). Its outputs are status transitions on those
> artifacts and a committed roadmap note each cycle. Exercise-05
> indexes the resulting decisions in the FDE team knowledge
> base.

Primary references (official):

- **NIST AI Risk Management Framework — Govern and Manage
  functions.** `GOVERN 2.*` (accountability), `GOVERN 3.*`
  (workforce diversity, roles in oversight), `GOVERN 5.*`
  (feedback from affected parties), `MANAGE 1.*` (risk
  prioritization) anchor why the roadmap meeting is a
  governance-grade forum, not an internal syncup.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy
  used when prioritization touches security-adjacent
  patterns.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Vocabulary for adversarial-pattern
  escalation.
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) the product leadership cadence we align to (weekly, biweekly, monthly), (b) the customer-side TPM's expected attendance frequency, (c) the vendor's policy on customer presence in internal roadmap conversations, (d) the escalation path if the meeting cannot be held in a given cycle. -->

## 2. Worked implementation

### 2.1 Cadence, attendees, and roles

- **Cadence**: biweekly, 45 minutes, fixed day/time. Monthly
  is too slow once more than two pilots are active;
  weekly is more meeting than content.
- **Attendees** (named by role, not person):
  - **FDE lead** — presenter of field evidence; owns agenda.
  - **PM (product)** — prioritization decision maker for
    product-shaped items.
  - **TPM-Platform** — prioritization decision maker for
    platform-shaped items; usually from Core / infra.
  - **FDE pod** (1–2) — supporting evidence on specific FS /
    FP / PR items.
  - **Eng manager / platform TL** (rotating) — feasibility
    input on acceptance criteria.
  - **Security / compliance reviewer** — on demand, when the
    agenda has a mod-108-adjacent item.
  - **Customer TPM** — on invitation when a patterns writeup
    or PR directly affects their pilot; opt-in, not default.
- **Facilitator**: FDE lead (or a rotating facilitator on
  the FDE team). The PM is **not** the facilitator — role
  separation.
- **Scribe**: a second FDE records live decisions; no one
  else is reliable enough to do it under agenda pressure.

### 2.2 Standing agenda (45 minutes)

Timeboxed; every slot has a default time, a decision shape,
and a fallback.

| # | Section | Time | Default decision shape | Fallback if contested |
|---|---|---|---|---|
| 0 | Last meeting's action items | 3 min | Done / in-flight / slipped (with new date) | Slipped items escalate (§2.4) |
| 1 | FS corpus state | 3 min | Rollup read-only | — |
| 2 | Top 3 FP patterns (exercise-02) | 15 min | Accept / defer / decline, with date | Deferred to async decision in 48 h |
| 3 | Top 3 PRs (exercise-03) | 12 min | Accept / defer / decline, with date | Deferred to next cycle with reason |
| 4 | Escalations and risks | 5 min | Named escalation path | Routed to the sponsor meeting |
| 5 | Close — roadmap note | 7 min | Written and sent live | — |

The scribe fills in the "Decision" field for sections 2–4 in
real time, visible on the shared screen. If the decision is
not written down before moving to the next item, the facilitator
loops back.

### 2.3 Rollup metrics to bring every meeting

The FDE lead produces a **rollup packet** 48 h before the
meeting. The packet is one page of numbers; everyone reads it
before the meeting so the meeting is for decisions, not
briefing.

```markdown
# Roadmap-influence rollup — <date>

## FS corpus (last 14 days)
- Captured: 47
- Triaged within 1 business day: 46 (98 %)
- Bucket mix: 32 bug / 10 feature / 5 platform-gap
- Duplicate rate: 18 %
- Wontfix rate: 9 %

## FP patterns
- Open drafts: 4
- Accepted in last cycle: 2 (FP-2026-003, FP-2026-004)
- Wontfix in last cycle: 1 (FP-2026-002 — superseded by
  PR-2026-001 acceptance)
- Mean time to decision (last 60 days): 11 days

## PRs
- Submitted in last cycle: 2 (PR-2026-004, PR-2026-005)
- In triage: 3
- Accepted in last cycle: 1 (PR-2026-003)
- Deferred: 1 (PR-2026-002 — next cycle)
- Mean time to triage (last 60 days): 9 days

## SLO and oncall signal
- F-02 incidents this cycle: 1 (PM-2026-013)
- SLO budget burns > 25 %: S4-groundedness
- Oncall pages (>Sev3): 2

## Field signal top-3 themes
1. F-02 snapshot drift (FP-2026-004, PR-2026-004)
2. Cross-tenant retrieval staleness (FP-2026-003)
3. Exports / audit-trail request (FP-2026-002)

## Blockers and risks
- FP-2026-001 accepted 60 days ago; metric not yet
  measurable (quarterly revisit trigger fired).
- PR-2026-002 deferred second cycle in a row (escalation
  candidate).
```

The packet is produced from the FS/FP/PR corpora with a
small script; manually editing numbers is forbidden.

### 2.4 Decision shapes and status transitions

Every agenda item ends in one of these outcomes; the scribe
records it in the artifact's status field.

- **Accept** — product or platform commits to work. Must
  carry an owner (role), a target cadence (sprint,
  quarter), and the acceptance criteria from the PR or FP.
- **Defer** — decision postponed to a named future meeting
  (a date, not "later"), with a reason. A second-cycle
  defer requires a written reason from the owner; a
  third-cycle defer triggers escalation.
- **Decline** — decision not to do the work. Required: a
  reason, and a note on how the field-side will handle the
  gap (see fallback on each PR; see non-goals on each FP).
- **Escalate** — the meeting cannot resolve. Named
  escalation path: PM-director + FDE-director; either
  sponsor meeting or a short written pre-read sent to both
  within 48 h. Escalation is never confrontational; it is
  the documented path and must be used before the FDE
  team's trust in the forum frays.
- **Supersede** — item replaced by another item (new FP or
  PR id). Status points at the new id; evidence links
  propagate.

### 2.5 The live decision log

In-meeting, decisions land in a single doc visible on
screen. One row per decision:

```markdown
| time | artifact | decision | owner | due | rationale |
|---|---|---|---|---|---|
| 09:12 | FP-2026-004 | accept | TPM-Platform | 2027-Q1 | 2 pilots affected; DPA stake |
| 09:18 | FP-2026-003 | defer → next cycle | PM | 2026-12-18 | dependency on FP-2026-004 clarification |
| 09:21 | PR-2026-004 | accept | TPM-Platform | 2027-Q1 | follows FP-2026-004 acceptance |
| 09:33 | PR-2026-002 | defer (2nd) | TPM-Platform | 2027-Q2 | staffing; escalation candidate flagged |
```

Closing the meeting means saving this doc and pushing the
status updates back into FS/FP/PR artifacts (manual today;
script-assisted when the tracker exposes an API). The scribe
owns this close-out.

### 2.6 The roadmap note (output artifact)

Each meeting produces exactly one short note that:

- Lists each accepted FP and PR with owner, cadence, and
  acceptance criteria link.
- Lists each deferred item with reason and next meeting.
- Lists escalations with named path and 48-h commitment.
- Names the measurement plan: which SLOs / fixtures /
  dashboards will tell us the accepted work is landing and
  working.

Template:

```markdown
# Roadmap note — <date>

## Accepted this cycle
- FP-2026-004 (snapshot-drift pattern) → owner TPM-Platform,
  target 2027-Q1. Acceptance criteria: PR-2026-004.
- PR-2026-004 (snapshot-pin capability) → owner
  TPM-Platform, target 2027-Q1. Measurement: F-02 fixture
  family + new "pinned-snapshot compliance %" dashboard.

## Deferred this cycle
- FP-2026-003 → next meeting (2026-12-18). Reason: waits
  on FP-2026-004 clarification.
- PR-2026-002 → 2027-Q2 (2nd defer). Reason: platform
  staffing. Escalation flagged; see below.

## Declined this cycle
- (none)

## Escalations
- PR-2026-002 has been deferred two cycles. Escalation to
  PM-director + FDE-director within 48 h with a one-page
  pre-read; expected response by 2026-12-11.

## Measurement plan for last cycle's accepted items
- FP-2026-003 was accepted 60 days ago; its "cross-tenant
  retrieval staleness" fixture is green on 5/6 pilots.
  Quarterly-revisit confirms metric moved.
```

The note is circulated to all attendees and mirrored into the
pilot's VCS at `docs/roadmap-notes/RN-YYYY-MM-DD.md`. It is
the single artifact the sponsor, customer, and senior
leadership read.

### 2.7 Customer presence — when and how

Having the customer-side TPM in the room is powerful but risky.

- **Default**: no customer. The meeting is an internal
  vendor forum; customer artifacts are redacted-variant
  pattern writeups and roadmap notes (see §2.8).
- **Invite the customer TPM when**:
  - A pattern writeup or PR materially affects their
    pilot and acceptance will need their signoff.
  - A customer-committed obligation (DPA, SLO) is at stake
    in a decision.
  - The customer has asked, and both PM and FDE lead
    agree it is appropriate for the item at hand.
- **Never invite the customer when**:
  - The agenda includes cross-customer patterns naming
    other pilots by code (confidentiality).
  - A decline decision is likely and the FDE has not yet
    discussed it with the customer sponsor.
  - The item involves security / incident content not yet
    cleared for sharing.
- **If the customer attends**, they attend only the
  relevant item, not the whole meeting. The facilitator
  pauses before the item and before the next item.
- **Alternative to presence**: a redacted pre-read + a
  15-minute dedicated customer-roadmap sync (separate
  meeting) with the same evidence packet.

### 2.8 Sensitivity, residency, and sharing

- Rollup packets reference pilots by code; a redacted
  variant exists if a specific customer is briefed.
- Decision logs and roadmap notes classified as
  `internal` by default (mod-108 exercise-01).
- Security- or compliance-adjacent decisions (model
  snapshot policy, data residency, access controls,
  audit trail) require the security reviewer's signoff
  live; the signoff is recorded in the log row.
- External communication (e.g., a customer sponsor asks
  "what did you decide about X?") is answered from the
  redacted roadmap note, not the decision log.
- Retention: roadmap notes retain for the life of the
  pilot plus one year; decision logs retain for three
  years for governance evidence.

### 2.9 What success looks like at 90 days

A healthy roadmap-influence forum shows all of the
following within a quarter:

- **Decision throughput**: ≥ 75 % of agenda items end
  with a status transition (accept/defer/decline).
  A low number means the forum is informational, not
  deciding.
- **Mean time to decision** on FP patterns drops below
  21 days; on PRs below 30 days.
- **Zero items deferred three times** without an
  escalation on record.
- **Measurement follow-through**: ≥ 80 % of accepted
  items have a measured outcome at 90 days (SLO moved,
  fixture family maintained green, dashboard panel
  live).
- **Customer visible signal**: at least one customer-
  facing roadmap note per quarter.

### 2.10 Non-goals

The roadmap-influence meeting is explicitly **not**:

- A triage meeting. Exercise-01 triage SLO handles
  that; the roadmap meeting consumes its output.
- A design-review forum. Design happens after a PR or FP
  is accepted; the meeting does not re-open design
  decisions.
- A status update. The rollup packet is the status
  update; the meeting is for decisions on top of it.
- A substitute for incident review. Mod-110 exercise-04
  and exercise-05 handle incident channels; roadmap
  meeting consumes postmortems as inputs.
- A performance review for anyone in the room.

## 3. Validation steps

Before the roadmap-influence meeting is treated as
established:

1. **Cadence set** (biweekly default) with recurring
   calendar invite and named attendee roles.
2. **Rollup packet script exists** and is run from the
   FS/FP/PR corpora, not hand-edited.
3. **Agenda template (§2.2) in use** for ≥ 3 consecutive
   meetings.
4. **Live decision log** is captured and saved each
   meeting; roadmap note mirrored to the repo.
5. **Status transitions propagated** to FS/FP/PR
   artifacts within one business day of meeting end.
6. **Second-cycle defers trigger a written reason**;
   third-cycle defers trigger escalation on record.
7. **Measurement follow-through** reviewed quarterly:
   ≥ 80 % of accepted items have an evidence-backed
   outcome check.
8. **Customer presence policy (§2.7) is written and
   followed** — attendance recorded per item.
9. **Sensitivity respected**: pilot codes only in
   internal artifacts; redacted variants exist for
   customer sharing.
10. **Facilitator ≠ PM** for ≥ 3 consecutive meetings.

## 4. Rubric / review checklist

Score 0–2 per dimension; 24/34 passes before the forum is
treated as "producing roadmap outcomes."

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Fixed cadence + attendees by role | Ad hoc | Fixed cadence, drift in attendees | Fixed cadence + role-locked |
| Rollup packet from data | Hand-edited | Mostly scripted | Fully scripted, no manual numbers |
| Agenda timeboxed | None | Loose | Timeboxed with per-section decision shape |
| Decisions ≥ 75 % of items | < 50 % | 50–74 % | ≥ 75 % |
| Status transitions written live | After meeting | Partial | In-meeting, visible to all |
| Status synced to artifacts | > 1 week later | 2–5 days | ≤ 1 business day |
| Defer / escalate policy applied | Unlimited defers | 2nd defer flagged | 3rd defer always escalates |
| Escalation path named + used | Confrontational / absent | Named, rarely used | Named + routine, no drama |
| Measurement follow-through | None | Occasional | Quarterly, ≥ 80 % of items |
| Customer presence policy | None | Ad hoc | Written, followed per item |
| Facilitator distinct from PM | Same person | Mixed | Role-separated |
| Scribe present | None | Sometimes | Every meeting + own close-out |
| Rollup metrics faithful | Numbers invented | Partial | Script-derived, auditable |
| Roadmap note produced | None | Sometimes | Every meeting, mirrored to repo |
| Sensitivity + residency | Customer names | Codes mostly | Codes + redacted variants ready |
| Security / compliance review | Skipped | Sometimes | On demand, signoff recorded |
| Linked to exercise-01/02/03 | Weak | Partial | Every item cites ids |

## 5. Common mistakes

- **Informational meeting instead of a decision
  meeting.** The tell: < 50 % of items end in a
  status transition. Fix: shorten the status
  rollup (§2.3) and lengthen the decision slots
  (§2.2 sections 2 and 3).
- **PM is also the facilitator.** Role conflict;
  prioritization decisions blur with meeting
  management. Separate the roles.
- **Scribe missing.** Decisions not written down are
  lost. A dedicated scribe is non-negotiable.
- **Hand-edited rollup numbers.** The moment the
  packet is "massaged," trust in the forum erodes.
  Run a script.
- **Unlimited defers.** Deferring forever is the
  worst outcome — a `declined` with a reason is
  better than a `deferred` with none. Enforce the
  second-cycle written-reason rule.
- **Escalation treated as conflict.** Escalation is
  the documented path. Use it routinely for
  twice-deferred items. Not using it builds
  shadow-processes.
- **No measurement follow-through.** Accepted items
  ship, and no one confirms the metric moved.
  Quarterly revisit is mandatory.
- **Customer in the room for cross-customer
  content.** Breaks confidentiality. Enforce
  per-item attendance.
- **Decision log in a separate doc "to be
  reconciled later."** It never is. Live doc on
  screen, saved at close.
- **Agenda inflation.** 45 minutes is tight on
  purpose; adding items means dropping items or
  deferring to async decisions, not running long.
- **No roadmap note.** The sponsor and customer
  read the note, not the log. No note = no
  external signal that the forum exists.

## 6. References

- **NIST AI Risk Management Framework — Govern and
  Manage functions.** `GOVERN 2.*`, `GOVERN 3.*`,
  `GOVERN 5.*`, `MANAGE 1.*` anchor §2.1
  (accountability by role), §2.4 (decision shapes),
  §2.7 (customer participation as feedback).
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.**
  Taxonomy used when prioritization touches
  security-shaped patterns (§2.3 top-themes;
  §2.8 security review).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Vocabulary for escalated
  adversarial-pattern items on the agenda.
  <https://atlas.mitre.org/>
- Companion exercises: exercise-01 (FS corpus
  rolled up in §2.3); exercise-02 (patterns
  reviewed in §2.2 section 2); exercise-03
  (platform requests reviewed in §2.2 section 3);
  exercise-05 (decisions and roadmap notes
  indexed into the knowledge base).
- Companion modules: mod-107 (fixture families
  named in acceptance criteria); mod-108
  exercise-01 (sensitivity classification of
  decision logs); mod-108 exercise-04 (DPA-grade
  decisions reviewed with compliance); mod-109
  (canary gates whose policy the forum changes);
  mod-110 exercise-03 (SLOs the forum is
  accountable for); mod-110 exercise-05
  (postmortem action items are standing agenda
  input).

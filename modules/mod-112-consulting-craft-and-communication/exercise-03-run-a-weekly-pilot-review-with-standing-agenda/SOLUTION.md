# exercise-03 — Run a Weekly Pilot Review with Standing Agenda · Reference Solution

## 1. Solution overview

The deliverable is a **standing weekly pilot review** between
the FDE pod, the customer-side pilot team, and the vendor
product/platform liaison. The meeting runs on a fixed agenda,
produces named decisions with owners and dates, and is the
single operating forum for the pilot. It is not the executive
standup (exercise-02) and it is not the roadmap-influence
meeting (mod-111 exercise-04); it is the working meeting where
the pilot is actually run.

Three principles separate a defensible weekly pilot review
from a status call:

1. **The agenda is a contract.** The same seven agenda items
   run every week, in the same order, with the same owners.
   The pilot that changes its agenda every week has no stable
   operating surface and drifts.
2. **Decisions beat updates.** Every agenda item ends with
   either a decision (recorded in the exercise-05 log) or an
   explicit "no decision this week, next review on `<date>`."
   "We discussed" is not an outcome.
3. **The review is the escalation path for the pilot.** Per
   **NIST AI RMF `GOVERN 2.*` (roles and accountabilities) and
   `MANAGE 1.*` (prioritize risks)**, the review is the forum
   where risk items get owners and dates, incidents get
   accepted or rejected, and the pilot's gating decisions get
   made with the customer in the room.

> This exercise consumes the exercise-02 brief (as pre-read),
> the exercise-05 decision log (open items), and the
> mod-111 ex-01 field-signal corpus (the week's incidents and
> signals). It feeds exercise-04 (resistance handling happens
> here when it happens), exercise-05 (new decisions), and
> mod-111 ex-04 (roadmap items escalated from here).

Primary references (official):

- **NIST AI Risk Management Framework.** `GOVERN 2.*`
  (accountability), `GOVERN 3.*` (roles and oversight),
  `MANAGE 1.*` (risk prioritization), `MANAGE 4.*`
  (continuous communication) anchor the weekly review as
  governance operating cadence.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Used in the
  Risk-and-Issues walk when agenda items touch AI security.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Vocabulary for adversarial events raised
  in the review.
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) the weekly review's day/time, timezone, and meeting system (customer-tenant or vendor-tenant), (b) customer attendees (TPM, legal, security) and attendance expectations, (c) how notes are shared (customer tenant SharePoint/Drive, vendor tenant, or both), (d) the rotation for facilitation, (e) how the review interacts with the customer's own program-management cadence. -->

## 2. Worked implementation

### 2.1 Cadence, duration, attendees, roles

- **Cadence**: weekly, 60 minutes, fixed day/time. 45 minutes
  of agenda + 15 minutes reserved for the one deep-dive
  rotated per week.
- **Timezone**: fixed to the customer's working hours, not
  the vendor's.
- **Attendees** (by role, not person):
  - **Customer-side TPM / pilot owner** — co-facilitator;
    owns the customer's commitments.
  - **FDE lead** — facilitator; owns the agenda and notes.
  - **FDE pod** (1–2) — supporting evidence on specific items.
  - **Customer practitioner(s)** — the users of the system
    (e.g., reviewer-role in the exercise-01 scenario).
  - **Vendor PM / platform liaison** (rotating) — present
    for items that touch roadmap or platform scope.
  - **Security / compliance reviewer** — on demand, for
    mod-108-adjacent items.
  - **Executive sponsor** — **not** present by default. The
    exec standup (exercise-02) is their surface; their
    presence here changes the dynamics of working-level
    disagreement.
- **Facilitation** rotates between FDE lead and customer TPM
  on alternating weeks. Shared facilitation protects against
  vendor-driven agenda capture.
- **Notes**: a running shared doc, structured per §2.3. One
  writer per meeting (rotated); not the facilitator.

### 2.2 The standing agenda

Seven items, fixed order, timeboxed. Any item can be "nothing
this week" and takes zero time; nothing is skipped.

| # | Item | Time | Owner |
|---|---|---|---|
| 1 | Last week's commitments — status | 5 min | Facilitator |
| 2 | Metrics vs gates + incidents | 10 min | FDE lead |
| 3 | Open decisions — advance or defer | 10 min | Facilitator |
| 4 | Field signal → patterns, platform-gaps | 10 min | FDE lead |
| 5 | Scope changes — new, approved, rejected | 5 min | Customer TPM |
| 6 | Risks & issues walk | 5 min | Security reviewer or FDE lead |
| 7 | Next week — commitments with dates | 5 min | Customer TPM |
| 8 | Deep-dive (rotated) | 15 min | Rotating topic owner |

The deep-dive slot is a rotation: evaluation methodology
(mod-107), incident review (mod-110 ex-05), roadmap preview
(mod-111 ex-04), knowledge transfer (exercise-06), DPA /
compliance (mod-108 ex-04). Four- to six-week rotation keeps
all of them fresh without dominating any single week.

### 2.3 The running meeting doc

One doc, append-only, one section per meeting. The doc is in
the customer-side tenant by default (sensitive content stays
in the customer's residency per mod-108 ex-03).

```
# Pilot U-02 — Weekly Review Notes
## 2026-11-28  Fri 10:00 CET  (facilitator: customer TPM, writer: FDE pod)

Attendees: <roles present>
Pre-read: exercise-02 brief for week ending 2026-11-28

1. Last week's commitments — status
   - C-20: Reviewer-queue UX refresh. Owner: FDE pod.
     Status: shipped. Evidence: PR-vendor-1455.
   - C-21: DPA export amendment draft. Owner: customer counsel.
     Status: slipped. New ETA: 2026-12-05. Impact: feature-02
     blocked. Decision taken: accept slip, keep feature-02 in
     flight behind the gate.
   - C-22: Fixture F-11 ready. Owner: FDE pod. Status: shipped.

2. Metrics vs gates + incidents
   - Groundedness 0.91 (gate ≥ 0.85) — OK.
   - Reviewer TAT 4.1 h (gate ≤ 5 h) — OK.
   - SLO breaches 1 in 28 d (gate 0) — WATCH. See PM-2026-013.
   - Incident PM-2026-013 (retrieval index v4 rebuild) — closed,
     action items in flight, next deep-dive 2026-12-05.

3. Open decisions — advance or defer
   - D-2026-0015 (per-tenant kill-switch block on go/no-go).
     Status: advanced to exec; recommendation (a). Decided by
     sponsor: 2026-12-02.
   - D-2026-0016 (expand to U-05 tenant). Status: deferred to
     2026-12-12 pending U-02 go/no-go.

4. Field signal → patterns, platform-gaps
   - FS-2026-0471/0472/0473 cluster → FP-2026-004 pattern
     writeup in flight; PR-2026-0007 (retrieval-chunk-id
     attribute) still open.

5. Scope changes — new, approved, rejected
   - New: customer legal asks for per-export watermark.
     Classification pending (mod-111 ex-01). FDE to triage
     by 2026-12-02.
   - Approved: reviewer-queue UX refresh scope (D-2026-0013).
   - Rejected: "add summary to email on send" (out of pilot
     scope per D-2026-0008; counsel aligned).

6. Risks & issues walk
   - F-02 snapshot shift (mod-110 ex-04). Status: mitigated,
     watching.
   - OWASP ML01 prompt-injection via cover letters. Status:
     mitigated by input isolation; sec reviewer re-validating
     2026-12-08.
   - DPA amendment pending (mod-108 ex-04). Status: with
     counsel; blocking export.

7. Next week — commitments with dates
   - C-23: Exec demo rehearsal.  Owner: FDE lead. Date: 2026-12-02.
   - C-24: FP-2026-004 published. Owner: FDE pod. Date: 2026-12-05.
   - C-25: Watermark feasibility note. Owner: FDE pod + platform.
     Date: 2026-12-05.

8. Deep-dive — evaluation methodology refresh
   - Covered: rubric R-01 inter-rater variance, decision to
     add a second rater to n ≥ 3 for rubric lines with σ ≥ 0.4.
     Decision logged as D-2026-0017.
```

Rules for the doc:

- **One doc per pilot, append-only.** Separate docs per week
  fragment memory; the running doc is a compound asset.
- **Commitments are numbered** (C-NNNN) and tracked across
  weeks, not reset. Last-week-status reads them back.
- **Every item ends in a state**: shipped / slipped / deferred
  / rejected / advanced / in-flight.
- **Writer is not facilitator.** Different hands reduce the
  bias of the facilitator shaping the record.

### 2.4 Last week's commitments — mechanics

The meeting opens with a read of prior commitments. Three
states only:

- **Shipped**: artifact id attached (PR, writeup, decision).
- **Slipped**: new date + reason + impact. Slips produce a
  new commitment (or an explicit decision to drop).
- **Deferred**: an explicit, dated deferral with a reason.

Rules:
- **Zero adjectives.** "Great work on C-20" is noise; the id
  and the shipped state are the record.
- **No commitment survives three slips without a decision.**
  A thrice-slipped commitment either changes owner, changes
  scope, or gets dropped, recorded in the exercise-05 log.
- **Commitments are owned by roles.** A commitment with no
  owner is not accepted.

### 2.5 Metrics vs gates — mechanics

Uses the exercise-02 brief's metrics table as pre-read. The
review spends 10 minutes on:

- **WATCH or BREACH rows only.** OK rows take zero words.
- **Incident recap**: anything new since last review; link
  to the postmortem (mod-110 ex-05).
- **Cross-metric dependencies**: when two gates are
  co-moving (e.g., groundedness up, reviewer TAT down), name
  the hypothesis and schedule the deep-dive.

Rules:
- **No live dashboard scrolling.** Pre-read is the contract.
- **Breaches log a decision**: accept, reject, mitigate. A
  breach without a decision is the most common failure.

### 2.6 Open decisions — advance or defer

A rolling list of decision-log items that are not yet
resolved. The review's job is to either:

- **Advance**: move to a committed decision, logged in
  exercise-05.
- **Defer**: assign a new review date; a decision cannot
  defer more than twice before it must be either made or
  escalated to the exec standup (exercise-02).
- **Rescope**: reshape the decision when the question has
  changed; log as new decision id.
- **Escalate**: route to exec review or roadmap (mod-111
  exercise-04).

Rules:
- **Every decision has a "decider role."** Not "we'll see" —
  the role (TPM, PM, counsel, sponsor) is named.
- **Each decision carries evidence links** to the field-signal
  corpus (mod-111 ex-01) and the metrics series.

### 2.7 Field signal → patterns, platform-gaps

Reviews new field-signal records (mod-111 ex-01) from the
past week:

- Clusters them into candidate patterns (mod-111 ex-02).
- Promotes any unambiguous **Platform-Gaps** to the mod-111
  ex-03 workflow and tags the gap's PR id in the notes.
- Resolves bucket disagreements left open from the week's
  triage (mod-111 ex-01 §2.5): disagreements get a single
  decision here, logged.

Rules:
- **Capture cost stays low.** The review does not
  re-document the record; it links. The record is the
  canonical artifact.
- **Platform-gaps are the biggest miss.** If three weeks
  pass without naming one, the pilot either has no gaps
  (rare) or is mis-classifying — revisit mod-111 ex-01 §2.3.

### 2.8 Scope changes

New-scope requests, approved scope deltas, and rejected
scope asks from the past week. Scope is owned by the
customer TPM at this cadence.

Each scope item carries:
- Source (who asked, which exercise-05 decision).
- Classification (in-scope, out-of-scope, future).
- Owner (role) + next-step date.
- Link to exercise-05 decision-log entry.

Rules:
- **Default to out-of-scope**; in-scope has to be argued
  against the pilot's original scope sheet.
- **Rejected scope is logged too.** Rejections not written
  down resurface; the exercise-05 log is the receipt.
- **No "while you're at it" items.** Every scope change is a
  logged decision.

### 2.9 Risks & issues walk

Reads the exercise-02 brief's Section 5 risks live and asks
one question per risk:

> "Mitigation holding this week? Owner still named?
> Taxonomy tag unchanged? Next review?"

Rules:
- **Risks are taxonomy-keyed** (OWASP ML / MITRE ATLAS /
  mod-110 ex-04 failure-mode ids).
- **A new risk is admitted when noticed**, not at the
  end of the quarter. Add it to the list in-meeting.
- **Closed risks are archived** with a date and reason, not
  deleted.

### 2.10 Next week — commitments with dates

Closing five minutes. Three to five new commitments, each
with:

- A commitment id (C-NNNN, continuing numbering).
- A verb and a specific artifact.
- A role as owner.
- A date (not "next week").

Rules:
- **Fewer, dated.** Five committed items beats twenty
  implied ones. Un-dated items are not commitments.
- **Customer-side commitments count.** The TPM also makes
  commitments; vendor-only weekly commits are a symptom of
  pilot imbalance.

### 2.11 Deep-dive — rotation

One 15-minute topic per week, rotating. The schedule is set
a quarter ahead; the rotation is the standing contract.

Typical rotation (adjust to pilot's rhythm):

| Week | Deep-dive topic | Companion module |
|---|---|---|
| W1 | Eval methodology / rubric drift | mod-107 |
| W2 | Incident review / postmortem walk | mod-110 ex-05 |
| W3 | Roadmap preview / platform-gaps | mod-111 ex-03/04 |
| W4 | Compliance / DPA posture | mod-108 ex-04 |
| W5 | Knowledge transfer / self-serve | exercise-06 |
| W6 | Scope health / decision-log audit | exercise-05 |

Rules:
- **Deep-dive runs regardless of agenda overrun.** If items
  1–7 ran long, the facilitator truncates the slowest item,
  not the deep-dive. The deep-dive is why the meeting isn't
  a status call.
- **Deep-dive produces a decision or an action.** "We
  looked at it" is not an outcome.

### 2.12 Operating disciplines

- **Start on time, end on time.** Starting late trains
  tardiness; ending late trains skipping.
- **No surprises rule.** Any item that requires a decision
  from the customer is in the exercise-02 brief that week
  before the review; customers do not decide major items
  live for the first time.
- **Confidentiality boundary.** Vendor-only items (model
  rollout internals, vendor team dynamics) are not on the
  agenda; they belong in the vendor-internal pod sync.
- **No sales content.** Account-growth conversations
  belong in a separate meeting; the weekly review is
  operational.
- **Running doc is the system of record.** Email threads
  and Slack messages do not change commitments; only the
  running doc does.

### 2.13 Sensitivity, residency, retention

- **Residency**: the running doc lives in the customer's
  tenant by default when the pilot handles customer data;
  linked evidence remains in-region per mod-108 ex-03.
- **Sensitivity**: notes inherit the pilot's working-doc
  class (mod-108 ex-01). Avoid quoting customer data; link
  to the write-once bundle (mod-110 ex-05).
- **Retention**: notes are retained for the life of the
  pilot plus one year; anything cited in a mod-111 ex-02
  pattern writeup is retained for the life of the resulting
  feature.
- **DPA**: notes citing a new data flow trigger a mod-108
  ex-04 check within one business day.

### 2.14 Non-goals

- A status call. Status lives in the exercise-02 brief.
- A roadmap meeting. Roadmap-influence lives in mod-111
  exercise-04.
- A customer success call. Account health lives separately.
- A design review. Design decisions happen in exercise-05;
  pattern writeups land in mod-111 ex-02.

## 3. Validation steps

Before the weekly pilot review is treated as production:

1. **Fixed day/time** scheduled for at least a quarter, in
   customer time zone.
2. **Running doc exists** in agreed tenant with append-only
   sections (§2.3).
3. **Standing agenda** published in the pilot charter and
   used verbatim for four consecutive weeks.
4. **Commitments numbered and tracked** across weeks; prior
   week's statuses closed before new ones are accepted.
5. **Metrics-vs-gates** from the exercise-02 brief are the
   pre-read; no dashboard scrolling during the meeting.
6. **Scope ownership** sits with customer TPM; every scope
   change results in an exercise-05 decision-log entry.
7. **Facilitation rotates** between FDE lead and customer TPM.
8. **Deep-dive rotation** is pre-scheduled and runs even
   when the agenda overruns.
9. **No-surprise rule** validated: four consecutive weeks of
   no new blocker decisions raised live.
10. **Sensitivity and residency** checks signed off by
    mod-108 reviewer on the notes template.

## 4. Rubric / review checklist

Score 0–2 per dimension; 24/34 passes before the review
is treated as production.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Fixed cadence | Ad hoc | Weekly, variable day | Fixed day/time for a quarter |
| Attendee discipline | Variable | Roles present most weeks | Roles present every week; exec absent |
| Facilitation rotation | Vendor-only | Occasional rotation | Rotates FDE lead ↔ customer TPM |
| Standing agenda | None | Partial | All seven items every week, same order |
| Pre-read used | None | Sometimes | Exercise-02 brief read before the meeting |
| Commitments tracked | Reset weekly | Carried, unnumbered | Numbered, carried, three-slip rule applied |
| Decision discipline | Discussion only | Some decisions | Every item ends in a state |
| Metrics discipline | Live scrolling | Summary spoken | WATCH/BREACH only, each produces a decision |
| Field signal link | None | Occasional | Clustered to patterns, platform-gaps named |
| Scope ownership | Vendor-owned | Shared | Customer TPM owns scope, logged |
| Risk taxonomy | Freeform | Named | OWASP ML / ATLAS keyed |
| Deep-dive rotation | None | Ad hoc | Pre-scheduled quarter ahead, runs regardless |
| No-surprises rule | Frequent surprises | Occasional | Four weeks clean |
| Running doc hygiene | Email / scattered | Doc, uneven | Append-only in customer tenant; writer rotates |
| Sensitivity & residency | Vendor SaaS inline | Partial | Customer tenant, linked evidence in-region |
| On-time discipline | Often over | Occasionally over | Start/end on time, deep-dive protected |
| Governance posture | Reads as sales call | Mixed | Reads as NIST AI RMF operating cadence |

## 5. Common mistakes

- **Treating the review as a status call.** Status lives in
  the exercise-02 brief; the review is for decisions. Replace
  reports with decisions one agenda item at a time.
- **No commitment numbering.** Un-numbered commitments reset
  each week and the pilot forgets what it owes. Number from
  C-0001 and carry.
- **Letting the facilitator also write.** Same hand shapes
  both the meeting and the record; bias accumulates. Split
  roles.
- **Exec sponsor attending by default.** Working-level
  disagreement collapses in the sponsor's presence. Sponsors
  belong in exercise-02.
- **Skipping the deep-dive when busy.** The deep-dive is
  what distinguishes the review from a standup. Protect it.
- **Live dashboard scrolling.** Trains the room to show up
  unprepared. Pre-read is the contract.
- **Running the review in the vendor tenant** when the
  pilot handles customer data. Residency breaks silently.
- **Decisions without a decider role.** "We agreed" with no
  role attached is not a decision. The exercise-05 log
  format forces this.
- **Three-slip tolerance.** A commitment that has slipped
  three times is a scope issue, not a delivery issue. Make
  the scope decision.
- **No platform-gap called out for weeks.** The pilot is
  either unusually smooth or misclassifying. Re-apply
  mod-111 ex-01 Q3.
- **Starting late / ending late.** The cadence is the
  product; broken cadence is broken pilot.
- **Mixing sales into the review.** Customers notice; it
  taxes trust.

## 6. References

- **NIST AI Risk Management Framework.** `GOVERN 2.*`,
  `GOVERN 3.*`, `MANAGE 1.*`, `MANAGE 4.*` anchor the
  review's role as recurring governance cadence.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy for
  the risks-and-issues walk in §2.9.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Vocabulary for adversarial items
  surfaced in the review.
  <https://atlas.mitre.org/>
- Companion exercises: exercise-01 (demos previewed here
  before exec delivery), exercise-02 (brief used as
  pre-read), exercise-04 (resistance handling happens here
  when it happens), exercise-05 (decision log is the
  system of record), exercise-06 (knowledge transfer deep-
  dives rotate through).
- Companion modules: mod-107 (eval methodology deep-dive),
  mod-108 ex-01/ex-03/ex-04 (sensitivity, residency, DPA),
  mod-109 (rollout gate decisions reviewed), mod-110 ex-04
  (failure-mode taxonomy), mod-110 ex-05 (postmortems in
  deep-dive), mod-111 ex-01 (field signal input), mod-111
  ex-02 (patterns consume cluster output), mod-111 ex-03
  (platform-gaps escalated here), mod-111 ex-04 (items
  route to roadmap from here).

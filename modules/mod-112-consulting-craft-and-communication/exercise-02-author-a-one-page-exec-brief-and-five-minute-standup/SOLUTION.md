# exercise-02 — Author a One-Page Exec Brief and Five-Minute Standup · Reference Solution

## 1. Solution overview

The deliverable is a **paired artifact**: (a) a one-page
executive brief that an executive can read in under 90 seconds
and (b) a five-minute spoken standup that uses the brief as its
script and visual aid. Together they are the FDE's weekly
contract with the pilot sponsor — the smallest surface area
that keeps an executive informed enough to defend budget,
unblock decisions, and spot drift.

Three principles separate a defensible brief/standup from a
status-update slack post:

1. **The brief is pre-decision, not post-activity.** It names
   what the FDE needs from the sponsor this week, not only
   what the FDE did last week. Weekly briefs without an ask
   drift into reporting and lose their audience.
2. **The five-minute standup matches the brief exactly.** Same
   headings, same order, same metrics. If the spoken version
   adds material the brief lacks, the brief is wrong; fix the
   brief. If the brief includes material the spoken version
   skips, the brief is too long.
3. **The brief is governance evidence.** Per **NIST AI RMF
   `GOVERN 4.*` (documentation) and `MANAGE 4.*` (continuous
   improvement and communication)**, the weekly brief is a
   recurring record of how the pilot's risk posture is being
   tracked and shared with accountable leadership.

> This exercise consumes the exercise-01 demo scenarios (when
> run), the exercise-05 decision log (open decisions), and the
> field-signal corpus from mod-111 exercise-01 (incidents and
> patterns). It feeds the exercise-03 weekly pilot review and
> the exercise-04 resistance-handling conversations.

Primary references (official):

- **NIST AI Risk Management Framework.** `GOVERN 4.*` and
  `MANAGE 4.*` anchor the weekly-brief cadence as part of the
  AI system's governance documentation.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Used in the
  Risk-and-Issues section when a weekly event touches an AI
  security category.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Vocabulary for adversarial events reported
  in the week.
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) the exec sponsor's preferred cadence (weekly default; biweekly may be acceptable mid-pilot), (b) delivery channel (email, Slack DM, shared doc), (c) retention policy for weekly briefs under mod-108 ex-04 DPA guidance, (d) whether the brief is shareable with the sponsor's leadership chain. -->

## 2. Worked implementation

### 2.1 The one-page brief — layout

One page. Fixed sections, fixed order, every week. The
consistency is the point: executives scan the known layout for
what changed, and a variable layout forces them to re-read
every time.

```
╔═══════════════════════════════════════════════════════════╗
║  PILOT WEEKLY BRIEF — U-02 / contract-exhibit-summ         ║
║  Week of 2026-11-24 → 2026-11-28   ·   FDE lead: <role>    ║
╠═══════════════════════════════════════════════════════════╣
║  1. HEADLINE (1 sentence)                                  ║
║  2. THIS WEEK'S DECISION (owner, date, what's needed)      ║
║  3. METRICS vs GATES (3–5 lines, trend arrows)             ║
║  4. WHAT SHIPPED / WHAT DIDN'T (≤5 bullets)                ║
║  5. RISKS & ISSUES (≤3 items, keyed to taxonomy)           ║
║  6. NEXT WEEK (≤3 bullets, dated)                          ║
║  7. ASK (named, specific, dated)                           ║
╚═══════════════════════════════════════════════════════════╝
```

Hard constraints:

- **Fits on one page** at the sponsor's default email zoom.
  (A4 or Letter, 11pt body, single column.)
- **No embedded images** that lose fidelity on mobile. Tables
  and ASCII charts only.
- **Every number has a source id** — a field-signal id, a
  decision-log id, or an exercise-07 metrics id from mod-110.
- **Every risk keyed** to `OWASP ML*` / `MITRE ATLAS` id when
  applicable.
- **Pre-decision**: Section 2 names a decision the FDE needs
  from the sponsor this week. Section 7 names an ask with
  an owner and a date.

### 2.2 Section-by-section rules

#### 1. Headline (one sentence)

Template:

> "Pilot is `<on-track | at-risk | blocked | ahead>` for
> `<next milestone>`; this week's decision is `<decision
> frame from §2>`; the biggest risk is `<risk item>`."

Rules:
- **No adjectives** ("amazing progress," "tremendous value").
  Executives discount adjectives automatically.
- **State one color** (`on-track | at-risk | blocked |
  ahead`). If you cannot pick one, say "at-risk — reason."
- **One sentence.** Two sentences signal a headline you have
  not finished thinking through.

#### 2. This week's decision

Template:

> **Decision needed by `<date>` from `<role>`:** `<verb>`
> `<specific thing>` so that `<downstream gate>` can proceed.
> Options: `<option A>`, `<option B>`, `<option C>`.
> FDE recommendation: `<A>` because `<one reason>`.

Rules:
- **Default to recommending an option.** "No recommendation"
  is a valid answer only when evidence is genuinely balanced,
  and rare.
- **State the gate.** The decision unlocks something; name it
  (mod-109 rollout gate, mod-107 eval gate, mod-108 compliance
  gate).
- **Links to the exercise-05 decision-log entry** so the
  sponsor can sign in-place.

#### 3. Metrics vs gates

Three to five lines. Each line: metric, this week, trend,
gate value, status.

```
Metric                 Now      Trend     Gate      Status
---------------------  -------  --------  --------  -------
Groundedness (R-01)    0.91     ↑ 0.03    ≥0.85     OK
Reviewer sign-off TAT  4.1 h    ↓ 0.6     ≤5 h      OK
Retrieval staleness    2.1 h    = 0.0     ≤4 h      OK
Weekly cost            <value>  <trend>   <gate>    <status>
SLO breaches (28-day)  1        ↑ 1       0         WATCH
```

Rules:
- **Only metrics with a gate.** Metrics without a gate are
  dashboards, not decisions. Put them in the exercise-03
  review.
- **Trend relative to prior week.** No "since inception"
  trends — they hide recent regressions.
- **Status is one of**: `OK / WATCH / BREACH / N/A`. `WATCH`
  is the honest in-between.
- **No colorized status** in the body (accessibility, email
  rendering). Words only.

#### 4. What shipped / what didn't

Up to five bullets. Each bullet: a verb, an artifact id, and
a link.

```
- Shipped canary gate on model-route v5 (mod-109 ex-03) → RUN-2026-0471
- Shipped eval fixture F-11 for exhibit edge cases (mod-107) → EV-2026-0155
- Did not ship: per-tenant kill switch (platform-gap, mod-111 ex-03 PR-2026-0007)
- Rolled back: retrieval index v4 nightly rebuild (incident PM-2026-013)
- In flight: reviewer-queue UX refresh, lands next week
```

Rules:
- **Include what did not ship.** Hidden slips become
  Thursday-night surprises. Naming them weekly keeps the
  sponsor calibrated.
- **Artifact ids, not activity descriptions.** The sponsor
  clicks through if they want detail; the brief stays short.

#### 5. Risks & issues

Up to three items. Each: name, severity, mitigation, owner.

```
- F-02 snapshot shift on retrieval under corpus churn
  (mod-110 ex-04). Severity: medium. Mitigation: daily rebuild
  gate active. Owner: FDE pod.
- Prompt-injection vector via exhibit cover letters (OWASP ML01).
  Severity: medium. Mitigation: input isolation, output
  validator. Owner: sec reviewer.
- DPA amendment pending for export feature (mod-108 ex-04).
  Severity: blocking for feature-02. Mitigation: legal is
  reviewing; ETA 2026-12-05. Owner: customer counsel.
```

Rules:
- **≤ 3 risks.** More than three dilutes attention. If there
  are more than three, surface the top three and link to the
  rest.
- **Taxonomy keys where applicable** (`OWASP ML*`, `MITRE
  ATLAS AML.T*`).
- **Named owner role, not person.** Persons rotate; roles do
  not.
- **Mitigation present or "no mitigation yet, needs
  exec input."** Silent risks are the most common mistake.

#### 6. Next week

Up to three bullets, dated.

```
- 2026-12-02  Run exec demo rehearsal for sponsor review (exercise-01).
- 2026-12-03  Ship reviewer-queue UX refresh.
- 2026-12-05  Pattern writeup FP-2026-004 published (mod-111 ex-02).
```

Rules:
- **Dates, not "this week."** Dates let the sponsor spot
  conflicts (board meetings, auditor visits).
- **Three items max.** If next week has twenty, they
  belong in the exercise-03 review, not the brief.

#### 7. Ask

One ask. Rarely two. Never more.

```
Ask: by 2026-12-02, approve DPA amendment for export feature
(mod-108 ex-04). Approver: customer counsel. Blocking: feature
rollout to U-02 tenant.
```

Rules:
- **One sentence.** If the ask takes a paragraph, it is a
  decision brief, not a weekly ask; separate it.
- **Blocking what?** Name the gate the ask unlocks.
- **Default to "no ask this week"** when genuine — a brief
  without an ask every week trains the sponsor to ignore
  "ask" when it matters.

### 2.3 The five-minute standup — script

The spoken version is five minutes, no more. It mirrors the
brief one section at a time. Sponsors who open the brief
follow along; sponsors who don't absorb the standup as
summary.

Beats, with time budget:

| Beat | Time | Content |
|---|---|---|
| 1. Headline | 20 s | Section 1, read aloud. |
| 2. Decision | 60 s | Section 2 + the recommendation and one line of evidence. |
| 3. Metrics vs gates | 60 s | Section 3. Call out WATCH or BREACH items by name. |
| 4. Ship / not ship | 45 s | Section 4. One line for the biggest "didn't ship." |
| 5. Risks | 60 s | Section 5. One sentence per risk. Say the mitigation out loud. |
| 6. Next week | 30 s | Section 6, verbatim. |
| 7. Ask | 25 s | Section 7, verbatim. Then stop talking. |

Hard rules:

- **No "to your point…"** Mirror the brief; discuss in the
  weekly review (exercise-03).
- **Stop at five minutes even mid-sentence.** Executives
  trust teams that respect their calendar; teams that run
  over train sponsors to decline the recurrence.
- **Hand it back cleanly.** End with "that's the brief; the
  ask is `<X>`; questions?" — not "anyway, so yeah…"

### 2.4 The writing cadence

The brief is written on a cadence, not in the hour before
delivery.

- **Monday — gather.** FDE pod reads the week's field-signal
  corpus (mod-111 ex-01), the exercise-05 decision log, and
  the exercise-03 notes from last week.
- **Wednesday — draft.** FDE lead drafts sections 1–7. The
  draft is reviewed by the FDE pod on a 30-minute call.
- **Thursday AM — second pass.** Edited draft circulated to
  the customer-side TPM for factual accuracy on their side.
  TPM has 24 h to object; otherwise it is accepted.
- **Thursday EOD — frozen.** No edits after 17:00 local on
  Thursday except for factual corrections. Frozen briefs
  make the Friday standup actually five minutes.
- **Friday — deliver + standup.** Brief goes out 30 minutes
  before the standup so the sponsor can read if they want.

Missed cadence is a signal, not an exception. If the brief
skips two weeks in a row, the exercise-03 review opens a
discussion about pilot health.

### 2.5 A worked example

Realistic (illustrative; metrics are placeholders tied to the
exercise-01 demo scenario).

```
PILOT WEEKLY BRIEF — U-02 / contract-exhibit-summarization
Week of 2026-11-24 → 2026-11-28
FDE lead: <role>       Prepared: 2026-11-28  17:00 local

1. Headline
Pilot is at-risk for the 2026-12-15 go/no-go; this week's
decision is whether to accept the per-tenant kill-switch as a
blocking prerequisite; biggest risk is retrieval snapshot
shift under corpus churn (F-02).

2. This week's decision
Decision needed by 2026-12-02 from sponsor (<name of role>):
accept or reject the per-tenant kill switch as a blocker on
go/no-go. Options: (a) block go/no-go until shipped,
(b) accept with manual kill procedure documented,
(c) defer to post-pilot. FDE recommendation: (a) because the
mod-109 rollout gate requires a tested kill surface before
tenant expansion.

3. Metrics vs gates
Metric                 Now      Trend     Gate      Status
Groundedness (R-01)    0.91     ↑ 0.03    ≥0.85     OK
Reviewer sign-off TAT  4.1 h    ↓ 0.6     ≤5 h      OK
Retrieval staleness    2.1 h    =         ≤4 h      OK
SLO breaches (28-day)  1        ↑ 1       0         WATCH
Weekly cost            <value>  <value>   <value>   <value>

4. What shipped / what didn't
- Shipped canary gate on model-route v5 (mod-109 ex-03) → RUN-2026-0471
- Shipped eval fixture F-11 for exhibit edge cases → EV-2026-0155
- Did not ship: per-tenant kill switch (PR-2026-0007)
- Rolled back: retrieval index v4 nightly rebuild (PM-2026-013)
- In flight: reviewer-queue UX refresh

5. Risks & issues
- F-02 snapshot shift on retrieval under corpus churn
  (mod-110 ex-04). Severity: medium. Mitigation: daily rebuild
  gate active. Owner: FDE pod.
- Prompt-injection vector via exhibit cover letters
  (OWASP ML01). Severity: medium. Mitigation: input isolation,
  output validator. Owner: sec reviewer.
- DPA amendment pending for export feature (mod-108 ex-04).
  Severity: blocking for export. Mitigation: counsel reviewing,
  ETA 2026-12-05. Owner: customer counsel.

6. Next week
- 2026-12-02  Exec demo rehearsal for sponsor review (ex-01).
- 2026-12-03  Ship reviewer-queue UX refresh.
- 2026-12-05  Pattern writeup FP-2026-004 published.

7. Ask
Ask: by 2026-12-02, approve DPA amendment for export feature.
Approver: customer counsel. Blocking: feature rollout to U-02.
```

### 2.6 Sensitivity, residency, retention

- **Sensitivity**: the brief inherits the pilot's working-doc
  sensitivity (mod-108 ex-01). Do not include customer data
  verbatim. Use ids.
- **Residency**: the brief is retained in the vendor's
  region; linked evidence remains in the customer's region.
- **Retention**: briefs retain for the life of the pilot plus
  one year, per the pilot's retention schedule.
- **Distribution**: email + one shared-doc location only.
  Avoid Slack channels for the body text if the pilot is
  under NDA for the brief content; link instead.
- **DPA impact**: briefs that cite personal data or new data
  flows trigger a mod-108 ex-04 check before distribution.

### 2.7 Non-goals

- A dashboard. Dashboards live in mod-110 ex-07.
- A roadmap. Roadmap decisions happen in the exercise-03
  review (and at the board level).
- A sales piece. The brief is governance, not marketing.
- A technical deep-dive. Design docs live elsewhere;
  pattern writeups live in mod-111 ex-02.

## 3. Validation steps

Before the brief/standup pair is accepted as production:

1. **One-page constraint holds** at 11pt on A4/Letter.
2. **All seven sections present**, in order, every week.
3. **Headline is one sentence** with one of the four color
   words (`on-track | at-risk | blocked | ahead`).
4. **Metrics table has a gate column** on every row, and a
   status word (`OK | WATCH | BREACH | N/A`).
5. **At least one ask-per-brief** reviewed for whether it is
   genuinely a decision or just activity; "no ask" is
   deliberate, not default.
6. **Risk items taxonomy-keyed** where applicable (`OWASP
   ML*`, `MITRE ATLAS`).
7. **Cadence is kept** for four consecutive weeks: Monday
   gather, Wednesday draft, Thursday freeze, Friday deliver.
8. **Standup lands in five minutes** across three
   consecutive weeks (stopwatch).
9. **Sponsor acknowledges receipt** (an email reply, a
   thumbs-up, or a next-action) within one business day of
   delivery for three consecutive weeks.
10. **Sensitivity and DPA checks** signed off on the brief
    template by mod-108 reviewer.

## 4. Rubric / review checklist

Score 0–2 per dimension; 22/30 passes before the
brief/standup is treated as production.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| One-page constraint | Multi-page | One page at expanded view | One page at default zoom |
| Seven-section layout | Freeform | Most sections present | All seven, in order, every week |
| Headline discipline | Multi-sentence or adjective-heavy | One sentence, generic | One sentence, color-coded, specific |
| Decision framing | Reports activity only | Names a decision | Names decision + options + recommendation |
| Metrics vs gates | Metrics only | Metrics + some gates | Every row has metric, trend, gate, status |
| Shipped / didn't ship symmetry | Only "shipped" | "Didn't ship" present, vague | Didn't ship explicit with reason/owner |
| Risks taxonomy | Freeform | Named failure modes | Keyed to OWASP ML / ATLAS |
| Named ask | None | Generic | Specific, dated, owned, blocking-what |
| Standup timing | Over 7 min | 5–7 min | ≤ 5 min across three weeks |
| Brief/standup parity | Standup diverges | Mostly aligned | Identical scope and order |
| Cadence discipline | Delivered ad hoc | Delivered weekly, variable day | Fixed day/time, four weeks running |
| Sensitivity hygiene | Customer data inline | Partial redaction | No verbatim data; evidence by id |
| Sponsor engagement | No acknowledgment | Occasional | Acknowledged weekly for three weeks |
| Linkage to other artifacts | None | Some ids | Decision-log, field-signal, metrics ids throughout |
| Governance tone | Marketing | Mixed | Reads as NIST AI RMF governance evidence |

## 5. Common mistakes

- **Activity-report instead of decision-pre-brief.** The brief
  describes what was done; the sponsor has no decision to
  make. Rewrite Section 2 as a decision and Section 7 as an
  ask.
- **Headline with adjectives.** "Great progress!" tells the
  sponsor nothing. Pick a color word.
- **Metrics without gates.** A dashboard-style metrics list
  trains the sponsor to skim. Add a gate column; items
  without a gate go elsewhere.
- **Hidden slips.** "Didn't ship" items absent from the
  brief become Thursday-night surprises. Keep them.
- **Three-paragraph ask.** Asks that take a paragraph are
  not asks; they are design docs. Extract the ask; attach
  the detail.
- **Standup that runs long.** Sponsors silently retract
  attention, then the meeting, then budget. Five minutes,
  then stop.
- **Brief/standup drift.** The spoken version adds material
  that is not in the brief; the sponsor cannot refer back.
  Edit the brief, not the script.
- **Variable layout.** Different sections in a different
  order every week forces re-reading. Consistency is the
  product.
- **Verbatim customer data.** The brief becomes a secondary
  data incident risk. Use ids.
- **No DPA check.** Briefs that leak personal data breach the
  mod-108 ex-04 posture. A standing template check prevents
  this.
- **Dropping the cadence under pressure.** The weeks when
  the brief is hardest to write are the weeks the sponsor
  most needs it.

## 6. References

- **NIST AI Risk Management Framework.** `GOVERN 4.*`
  (documentation across the AI lifecycle) and `MANAGE 4.*`
  (continuous improvement and communication) anchor the
  weekly cadence in §2.4.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy for
  Section 5 risk keys.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Technique-id vocabulary for adversarial
  events referenced in Section 5.
  <https://atlas.mitre.org/>
- Companion exercises: exercise-01 (demo this brief frames
  the decision for), exercise-03 (weekly review this brief
  feeds), exercise-04 (resistance handling consumes the
  risk framing), exercise-05 (decision-log ids referenced
  throughout).
- Companion modules: mod-107 (eval metrics in Section 3),
  mod-108 ex-01/ex-03/ex-04 (sensitivity, residency, DPA),
  mod-109 (rollout gates for Section 2 decisions), mod-110
  (SLOs and incidents for Sections 3 and 5), mod-111 ex-01
  (field-signal ids cited throughout), mod-111 ex-02/ex-03
  (pattern writeup / platform request ids in Sections 4 and 5).

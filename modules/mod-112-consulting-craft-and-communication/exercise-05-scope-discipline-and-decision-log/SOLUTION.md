# exercise-05 — Scope Discipline and Decision Log · Reference Solution

## 1. Solution overview

The deliverable is a **working decision log** paired with a
**scope-discipline operating practice**. The decision log is
the pilot's system of record for every decision that changes
scope, commits resources, accepts residual risk, or sets a
gate. Scope discipline is the practice around the log: a
pre-declared scope sheet, a classification protocol for
scope asks, and a cadence that routes every change through
the log rather than the hallway.

Three principles separate a defensible decision log from a
"we have a Confluence page":

1. **A decision is a record with a decider, a date, and a
   reversibility statement.** "We talked about it" is not a
   decision. Per **NIST AI RMF `GOVERN 1.*` (policies,
   documentation, accountability) and `MAP 1.*` (context
   established and documented)**, decisions about the AI
   system's context and scope are documentation artifacts,
   not conversational memories.
2. **Scope lives in one place.** The decision log is the
   single source of truth for what the pilot is and is not
   doing. Charters, slides, and chat threads cite the log;
   the log does not cite them.
3. **Reversibility is scoped at write time.** Every decision
   records whether it is reversible, how, by whom, and at
   what cost. Decisions whose reversibility is not stated get
   defaulted to "revisit at next milestone," which usually
   means "irreversible by neglect."

> This exercise feeds every other exercise in mod-112 and
> most of mod-111: exercise-01 pre-registers demo scenarios
> here, exercise-02 cites decisions in the weekly brief,
> exercise-03 advances/defers items from this log, exercise-04
> logs decisions after resistance conversations, exercise-06
> uses the log as the handoff manifest, and mod-111 ex-04
> consumes the decision metadata when escalating to roadmap.

Primary references (official):

- **NIST AI Risk Management Framework.** `GOVERN 1.*`
  (policies and accountability), `GOVERN 4.*`
  (documentation across the AI lifecycle), `MAP 1.*`
  (context established), `MANAGE 1.*` (prioritize risks)
  anchor the log as governance documentation.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy
  invoked when a decision touches an AI security category.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Vocabulary for adversarial-risk
  decisions (e.g., accepting a known attack surface for
  the pilot window).
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) the single location of record for the decision log (customer tenant or vendor tenant — default customer when the log cites customer data flows), (b) the retention policy under mod-108 ex-04 DPA, (c) the escalation ladder for decisions above the FDE / TPM authority, (d) whether external auditors will consume the log as evidence. -->

## 2. Worked implementation

### 2.1 The scope sheet — pre-declared, one page

Before any decisions can be logged, the pilot has a scope
sheet. One page. The scope sheet names what is in, what is
out, and the explicit "future, not now" bucket that keeps
decoyed asks from becoming scope creep.

```
# Pilot U-02 — Scope Sheet · v1.3 (last changed D-2026-0012)

IN SCOPE
- Workflow: contract-exhibit-summarization
- Users: U-02 legal review team (role: reviewer)
- Inputs: exhibits attached to contract packages in U-02's
  document tenant; metadata from the contract tenant
- Outputs: draft summary memo + flagged clauses, reviewed
  and signed by reviewer role
- Environments: U-02 pilot tenancy; data residency EU-west
- Interfaces: web UI + API for sign-off workflow
- Gates: mod-107 rubric R-01; mod-110 SLOs S1–S5; mod-109
  rollout stages

OUT OF SCOPE
- Email generation, send actions, or any write action to
  external systems
- Multi-tenant cross-organization retrieval
- Autonomous agent chains or tool-use beyond retrieval
- Non-English exhibits (English only in pilot)
- Any workflow other than contract-exhibit-summarization

FUTURE / NOT NOW
- Watermarked exports (gated on D-2026-0017)
- Second-rater workflow expansion (gated on D-2026-0017)
- U-05 tenant expansion (gated on go/no-go D-2026-0015)
```

Rules:

- **"Future / not now"** is a required bucket. Asks that are
  not in-scope but are plausibly in-scope-later live here,
  not in the FDE's head.
- **Each in-scope and out-of-scope item is a sentence.** No
  paragraphs; the scope sheet is scannable or it is not a
  scope sheet.
- **Versioned to a decision.** The scope sheet never changes
  without a decision-log entry; the entry's id appears in
  the sheet's header.

### 2.2 The decision-record schema

One YAML document per decision in `decisions/` in the
pilot's working repo (or equivalent customer-tenant doc
store). The id is monotonic and immutable.

```yaml
# decisions/D-2026-0017.yaml
id: D-2026-0017
title: "Add second rater to rubric R-01 lines with σ ≥ 0.4"
state: decided        # proposed | decided | superseded | reversed
decided_on: 2026-11-28
decided_by: customer-TPM         # role, not person
proposed_on: 2026-11-21
proposed_by: FDE-lead
scope_impact:
  in_scope_delta: |
    Adds reviewer-role workflow step: a second rater
    reviews R-01 lines whose inter-rater variance exceeded
    0.4 in the prior 28-day window.
  out_of_scope_delta: none
  scope_sheet_version_after: v1.3
evidence:
  field_signal_ids: [FS-2026-0471, FS-2026-0472]
  eval_fixture_ids: [R-01-σ-analysis-2026-11]
  incident_ids: []
  pattern_writeups: []
options_considered:
  - option: "Accept current variance (no change)"
    reason_rejected: "Groundedness WATCH risk persists"
  - option: "Switch to single stricter rubric"
    reason_rejected: "Would require re-labeling n = 340 fixtures"
  - option: "Add second rater on high-variance lines"
    reason_accepted: "Lowest cost; targeted; reversible"
reversibility:
  class: reversible
  how: "Remove step at next cycle if variance recedes"
  by_role: customer-TPM
  cost_to_reverse: "one weekly cycle of workflow adjustment"
  revisit_at: 2027-01-16         # 28-day window after decision
risk_posture:
  residual_risks:
    - name: rubric fatigue on reviewers
      severity: low
      mitigation: "Second rater activates only on σ ≥ 0.4 lines"
  taxonomy_keys:
    owasp_ml: []
    mitre_atlas: []
    failure_modes: [F-02]
accountability:
  owner_role: FDE-lead
  approvers_present: [customer-TPM, FDE-lead]
  approvers_async: [sec-reviewer]      # asynchronous sign-off
  notified: [sponsor]
communication:
  brief_week: 2026-11-28              # exercise-02 ref
  review_meeting: 2026-11-28          # exercise-03 ref
  sponsor_notice: 2026-11-28
dpa_check: 2026-11-28 — no new data flow (mod-108 ex-04)
supersedes: null
superseded_by: null
```

Five fields do most of the work:

- `scope_impact` — the in/out/future delta, keyed to the
  scope sheet version. No decision without one.
- `evidence` — the record the decision stands on. No
  decision without a link to at least one FS id, metric, or
  prior decision.
- `options_considered` — at least two, with reasons
  rejected. "There was only one option" is a sign the
  framing is wrong.
- `reversibility` — the field that most decisions skip.
  `class` is one of: `reversible | one-way | partial`. The
  log rejects a decision without a reversibility class.
- `accountability` — role names, not people. People rotate;
  roles do not.

### 2.3 Classification of scope asks

Every scope ask passes through a three-question classifier,
then lands in one of four buckets:

**Question 1 — Is this explicitly in the scope sheet (in-scope)?**
If yes, the "ask" is a planning item, not a scope change;
it belongs in the exercise-03 commitment list.

**Question 2 — Is it explicitly out-of-scope?**
If yes, log a short decision citing the rejection and the
"future / not now" bucket if applicable. Rejected scope is
still logged.

**Question 3 — Is it in the "future / not now" bucket?**
If yes, decide whether this cycle is the moment to promote
it to in-scope. The log entry names the gate (metric,
milestone, external event) that justifies the promotion
now rather than later.

Buckets after classification:

- **Admit** (promote to in-scope, log a decision with gate
  justification).
- **Reject** (log a short decision citing the scope sheet).
- **Future-not-now** (add to the bucket on the sheet with
  a proposed revisit date).
- **Needs-rescope** (the ask indicates the scope sheet
  itself is wrong; schedule a scope-sheet revision in the
  next review).

Rules:

- **Default to reject or future-not-now.** "In-scope" is the
  exception, not the default.
- **Every scope conversation ends in a bucket.** No
  "we'll see."
- **The customer TPM owns the final call.** The FDE
  recommends and documents.

### 2.4 Reversibility — the field that makes the log honest

Every decision carries a reversibility class. Three classes:

- **Reversible** — the decision can be undone within one
  normal operating cycle (one week in pilots), with a
  named role flipping a known surface (feature flag,
  config, workflow step). Cost ≤ one cycle of work.
- **One-way** — the decision commits data, access, or
  trust in a way that cannot be undone without external
  action (customer legal, platform migration, data
  deletion). Examples: ingesting a new corpus for
  retrieval, granting a new access role, publishing a
  pattern writeup externally.
- **Partial** — the decision has a reversible surface and
  a one-way surface. The log entry states both. Example:
  a feature flag can be flipped (reversible) but the
  training data derived during the window cannot be
  un-collected (one-way).

Rules:

- **One-way decisions require async sign-off** from at
  least one additional role (security reviewer, legal, or
  platform TL) beyond the primary decider. Async sign-off
  is written into the log, not assumed.
- **Reversible decisions revisit on a date** that is
  written in the log. Unrevisted reversible decisions
  silently become one-way.
- **Partial decisions make the one-way surface explicit.**
  The most common disaster is a team treating a partial
  decision as reversible.

### 2.5 Operating cadence

- **Capture (continuous).** Any FDE or customer attendee
  can propose a decision by creating a `D-NNNN.yaml`
  entry with state `proposed`. Proposing is one-click
  (templated form) and takes under 5 minutes.
- **Triage (daily).** FDE lead reviews proposed entries,
  confirms the schema, and schedules them for the next
  weekly review or escalates if urgent.
- **Decide (weekly, exercise-03).** The weekly review
  advances, rejects, or defers each proposed entry
  (§2.7 exercise-03 mechanics).
- **Communicate (weekly).** The exercise-02 brief cites
  decisions decided this week in Section 2 (decision
  needed) or Section 4 (what shipped).
- **Revisit (per decision).** Reversible decisions revisit
  on their `revisit_at`. A missed revisit becomes an
  escalation item in the next review.
- **Audit (monthly).** FDE lead runs a monthly log audit
  that checks: coverage (every scope change has a
  decision), reversibility accounting (how many
  one-way / reversible / partial), missed revisits, and
  taxonomy keys present where applicable.

### 2.6 Writing a good decision — a worked example

A real-feeling walk-through of D-2026-0015 from above.

**Context.** The pilot has a per-tenant kill switch on the
platform backlog (mod-111 ex-03 PR-2026-0007). Customer
infosec has asked whether the go/no-go for U-02 should be
blocked on the kill switch landing. FDE lead proposes a
decision.

**Draft (one hour).** FDE writes the `proposed` entry,
spending the most time on `options_considered` and
`reversibility`. Three options emerge: block go/no-go,
accept go/no-go with a manual kill procedure, defer to
post-pilot. Reversibility is partial — the kill switch
launch is reversible, but a "no" that pushes go/no-go
past the budget cycle is one-way.

**Pre-review circulation.** The proposed entry is attached
to the exercise-02 brief for the following week as
Section 2 (this week's decision). The sponsor can see the
options and the FDE recommendation ahead of the review.

**Weekly review.** Advance or defer. Customer TPM listens
to the FDE recommendation, consults with infosec in the
room, and either decides or defers. Defer = new date.
Decision = sign-off recorded in the entry.

**Communicate.** The next brief cites D-2026-0015 with
state `decided`, decider, and link.

**Revisit.** At the 28-day revisit window, the FDE
re-checks whether the decision still holds (the kill
switch has shipped, so the "block" no longer binds).

### 2.7 The three decisions that almost always get skipped

Teams tend to skip logging:

- **Rejection decisions.** "We decided not to do X" feels
  unimportant; it is critical. Rejections not logged
  resurface quarterly.
- **Residual-risk acceptances.** "We accept this risk for
  the pilot window" needs a log entry with the taxonomy
  key and the revisit date; otherwise the acceptance
  becomes permanent and invisible.
- **Scope-sheet revisions.** The scope sheet quietly
  updates; no decision is logged; the pilot's
  institutional memory of "why" is gone. A scope-sheet
  revision is itself a decision and needs a `D-NNNN`
  entry.

### 2.8 Interaction with other systems

- **Field signal (mod-111 ex-01).** Every decision links
  to the FS ids that motivated it. Decisions with no FS
  link for scope changes are red-flagged in audit.
- **Pattern writeups (mod-111 ex-02).** Pattern writeups
  cite decisions as evidence. Decisions get back-linked
  when a pattern cites them.
- **Platform requests (mod-111 ex-03).** PRs cite decisions
  that justified the need; decisions can escalate into PRs
  when the platform-gap classifier fires.
- **Roadmap (mod-111 ex-04).** Roadmap decisions consume
  the log; specifically, the risk posture, reversibility,
  and residual-risk sections inform prioritization.
- **Compliance (mod-108 ex-04).** DPA-relevant decisions
  flag for the DPA check. The log entry's `dpa_check`
  field is required for decisions touching data flows.
- **Executive brief (exercise-02).** The log is the source
  for Sections 2 (decision needed) and 7 (ask).
- **Weekly review (exercise-03).** The agenda item 3 is
  literally "open decisions — advance or defer" against
  the log.

### 2.9 Sensitivity, residency, retention

- **Residency**: when the log cites customer data flows,
  it lives in the customer tenant. The schema itself has
  no customer data; evidence links point to the write-once
  bundle (mod-110 ex-05).
- **Sensitivity**: decision records inherit the pilot's
  working-doc class (mod-108 ex-01).
- **Retention**: decisions retain for the life of the
  pilot plus one year by default; decisions that drove a
  shipped feature retain for the life of that feature.
- **Access**: readable by the pilot team; writable by FDE
  pod and customer TPM. Supersedes lock prior entries
  rather than editing them.
- **Immutability**: decision entries are append-only;
  editing requires a `superseded_by` new entry. Edit
  history is preserved via version control.

### 2.10 Non-goals

- A ticket tracker. Tasks live in commitments (exercise-03)
  and trackers (Jira, etc.); the log is for *decisions*.
- A roadmap. Roadmap lives in mod-111 ex-04; the log
  informs roadmap but is not itself a roadmap.
- A risk register. Risk register (mod-108) is its own
  artifact; the log cites risks when relevant.
- A charter. Charter is a static document; the log is
  living record.

## 3. Validation steps

Before the decision-log + scope-discipline practice is
treated as production:

1. **Scope sheet exists** on one page with in / out /
   future-not-now buckets, versioned to the latest
   decision.
2. **Decision schema enforced** (template checked into
   repo; CI validates required fields on PR).
3. **At least one decision logged per week** for four
   consecutive weeks (silence is itself a smell).
4. **Three-question classifier** applied in the last five
   scope conversations (debriefs cite Q1/Q2/Q3).
5. **Reversibility class present on 100% of decisions**
   over the last 30 days.
6. **Options considered field** contains ≥ 2 options with
   reasons rejected on ≥ 90% of decisions.
7. **Revisit dates honored** for the last cycle; missed
   revisits escalated in the weekly review.
8. **One-way decisions have async sign-off** from a
   second role (security / legal / platform).
9. **Scope changes update the scope sheet** and cite the
   decision id in the header.
10. **Monthly log audit** produced for at least one month
    with coverage, reversibility accounting, missed
    revisits, and taxonomy audit.

## 4. Rubric / review checklist

Score 0–2 per dimension; 22/30 passes.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Scope sheet | Absent | One-column (no "future-not-now") | In / Out / Future-not-now present, versioned |
| Schema completeness | Freeform | Partial template | All required fields present, CI-validated |
| Decider recorded as role | Named person | Mixed | Role (TPM, FDE-lead, counsel, etc.) |
| Reversibility class | Absent | Occasional | 100% of decisions |
| Options considered | Single option | 2 options | ≥ 2 options with reasons rejected |
| Evidence links | None | Occasional | Every decision links FS / metric / incident |
| Classifier applied | Scope asks improv'd | Occasional Q1/Q2/Q3 | Every scope ask classified |
| Rejection decisions logged | Not logged | Sometimes | Always, with scope-sheet reference |
| One-way async sign-off | Not required | Sometimes | Required by schema, enforced in audit |
| Revisit dates honored | Missed | Occasionally honored | Audit confirms honored, misses escalated |
| Scope sheet versioning | Drifts | Occasional sync | Header cites latest decision id |
| Taxonomy keys | Freeform | Partial | `OWASP ML*` / `MITRE ATLAS` / F-IDs present |
| Supersede discipline | Edits in place | Partial | Append-only; superseded_by links intact |
| Audit cadence | None | Ad hoc | Monthly audit produced |
| Interop with other artifacts | Isolated | Some links | Brief, review, patterns, roadmap all cite log |

## 5. Common mistakes

- **Edits in place.** Decisions edited silently erase the
  pilot's memory of why. Always append a `superseded_by`
  entry.
- **Missing reversibility class.** Without the class, teams
  accidentally commit to one-way choices. Make the field
  required at write time.
- **Decider is a person, not a role.** When they rotate,
  authority is unclear. Use roles.
- **Only one option in `options_considered`.** A
  single-option decision is a plan, not a decision.
  Re-frame.
- **Rejections unlogged.** Rejections come back; the log
  is the receipt.
- **Scope sheet drifts without a decision.** A change
  without an entry is invisible and fragile.
- **One-way decision without async sign-off.** The
  pilot's most expensive failures almost always include
  a one-way decision made by one person.
- **Revisit date in the past.** Revisits that pass become
  silent irreversibility. Audit monthly.
- **Log in the vendor tenant** when it cites customer data
  flows. Residency breaks silently.
- **Treating "future-not-now" as a rejection.** The bucket
  is for ideas that may be in-scope later; killing them
  in silence drains the customer's willingness to raise
  the next one.
- **No taxonomy keys on security-adjacent decisions.**
  The mod-108 / mod-111 ex-03 workflows cannot ingest
  them cleanly.
- **Log as freeform doc.** Freeform logs cannot be audited
  and cannot be cited; the schema is the point.

## 6. References

- **NIST AI Risk Management Framework.** `GOVERN 1.*`,
  `GOVERN 4.*`, `MAP 1.*`, `MANAGE 1.*` anchor the log as
  governance documentation.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy
  for `risk_posture.taxonomy_keys.owasp_ml` field.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Vocabulary for
  `risk_posture.taxonomy_keys.mitre_atlas` field.
  <https://atlas.mitre.org/>
- Companion exercises: exercise-01 (demos pre-register
  scenarios here), exercise-02 (brief cites decisions),
  exercise-03 (review advances/defers decisions),
  exercise-04 (resistance conversations produce
  decisions), exercise-06 (log is the handoff manifest).
- Companion modules: mod-107 (eval gates cited in
  decisions), mod-108 ex-01/ex-03/ex-04 (sensitivity,
  residency, DPA), mod-109 (rollout gates cited in
  decisions), mod-110 ex-04/ex-05 (failure modes and
  postmortem evidence), mod-111 ex-01 (field signal
  evidence), mod-111 ex-02 (patterns cite decisions),
  mod-111 ex-03 (platform requests escalate from
  decisions), mod-111 ex-04 (roadmap consumes the log).

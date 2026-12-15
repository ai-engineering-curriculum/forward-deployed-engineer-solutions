# exercise-04 — Customer-Side Resistance Handling Role-Play · Reference Solution

## 1. Solution overview

The deliverable is a **rehearsed role-play kit** the FDE uses
to prepare for — and then conduct — the hard conversations that
decide whether a pilot survives contact with a resistant
customer-side stakeholder. The kit contains a stakeholder map,
an objections catalog with scripted responses, a decision tree
for escalation, a two-week rehearsal cadence, and a debrief
template. It is a design exercise with implementable artifacts;
the point is to make these conversations repeatable rather than
dependent on one FDE's personality.

Three principles separate a defensible resistance-handling
practice from "we'll wing it":

1. **Resistance is signal, not noise.** A resistant stakeholder
   is usually protecting a legitimate concern (job scope, data
   risk, audit exposure, prior-vendor burn). The FDE's job is
   to surface the concern, not to defeat it. Per **NIST AI RMF
   `GOVERN 3.*` (workforce diversity, equity, inclusion, and
   accessibility) and `GOVERN 5.*` (processes for incorporating
   feedback from relevant AI actors)**, resistance from affected
   workers is a required input to governance.
2. **Scripts exist so improvisation can be principled.** The
   catalog is not a sales script; it is a baseline of honest
   responses that the FDE adapts in the moment. Without a
   baseline, improvisation drifts toward either defensiveness
   or over-promising.
3. **Role-play is weekly, not annual.** The hard conversations
   happen on short notice. Pods that rehearse weekly handle
   them cleanly; pods that rehearse once a quarter do not.

> This exercise consumes stakeholder maps from mod-102 and the
> decision log from exercise-05; it feeds the exercise-02 brief
> (risks surfaced in role-play get taxonomied), the exercise-03
> review (the real conversation often happens there), and
> mod-111 ex-01 (resistance patterns captured as field signal).

Primary references (official):

- **NIST AI Risk Management Framework.** `GOVERN 3.*`,
  `GOVERN 5.*`, `MAP 1.*` (characterize contexts),
  `MAP 3.*` (AI benefits and costs, including to workers),
  `MANAGE 4.*` (continuous communication) anchor why
  resistance handling is a governance capability rather than
  a soft skill.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy
  invoked when a resistance objection names an AI security
  concern (e.g., `ML01`, `ML09`).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Vocabulary for adversarial-risk objections
  (e.g., "what if someone attacks the model?").
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) the customer's labor relations posture (unionized groups, works-council requirements, EWC consultation), (b) escalation paths that exist in the customer's org (ombuds, HR, chief of staff), (c) customer policies on recording, note-taking, and representation in these conversations, (d) whether any stakeholders are entitled to a representative present. -->

## 2. Worked implementation

### 2.1 Stakeholder map — who, why, and what they protect

Before scripting responses, build or refresh a map of the
customer-side stakeholders whose resistance could move the
pilot. Each row names a role, the concern that role protects,
the evidence that would change their mind, and the current
disposition.

```
| Role                     | Protects              | Evidence that moves them | Disposition |
|--------------------------|-----------------------|--------------------------|-------------|
| Practitioner (reviewer)  | Craft, job scope      | Show their own rubric    | Watchful    |
| Line manager             | Throughput, quality   | Weekly metric vs gate    | Neutral     |
| Information security     | Data boundary, audit  | mod-108 ex-01/ex-03 doc  | Skeptical   |
| Legal / privacy          | DPA, consent, logs    | mod-108 ex-04 DPA        | Skeptical   |
| Enterprise architect     | Platform fit, TCO     | Architecture doc + cost  | Curious     |
| Works council / union    | Member welfare        | Consultation record      | Watchful    |
| Head of function (buyer) | ROI, political capital | Before/after pair        | Supportive  |
| Executive sponsor        | Strategy, timeline    | Milestone cadence        | Supportive  |
```

Rules:

- **"Protects" is written in the stakeholder's words.** If
  you cannot name what they protect in their vocabulary, the
  mapping is premature; do a 20-minute 1:1 first.
- **"Disposition" is honest.** "Supportive" when actually
  "quietly skeptical" leads to a mid-pilot ambush.
- **Role, not person.** People rotate; the role continues to
  protect the same thing.
- **Refresh monthly** and whenever a stakeholder changes.

### 2.2 The objections catalog — nine recurring objections

Catalog of the objections FDEs actually see, with a scripted
honest response for each. The script is a *baseline*; actual
replies adapt to the stakeholder, the context, and the
evidence on the table.

For each: the concern it encodes, the worst response, the
baseline response, and what the FDE commits to next.

**O-1. "This will replace my team."**

- Concern encoded: job security, loss of craft, loss of
  institutional respect.
- Worst response: "No, it's just a tool; don't worry." This
  is dismissive, patronizing, and often false.
- Baseline response:
  > "That's a fair concern to raise now, not after rollout.
  > In this pilot the reviewer sign-off step stays in place —
  > the system drafts, your team edits and signs. If we got
  > to the point where the role changed, that would be a
  > decision your leadership and HR make, not one that
  > happens by accident. I can walk you through exactly
  > which steps are automated and which stay with your
  > team if that would help."
- Commit: walk through the architecture (exercise-01 Beat 3)
  with the stakeholder directly within one week.

**O-2. "We tried this before and it failed."**

- Concern encoded: prior-vendor burn; sunk-cost pain; loss
  of credibility with their leadership for re-trying.
- Worst response: "We're different." Every vendor says this.
- Baseline response:
  > "I'd like to hear what failed. The specifics usually
  > matter — if it was quality, data access, change
  > management, or integration, we handle each very
  > differently. Can we take 20 minutes so I can learn the
  > history before I claim anything?"
- Commit: 1:1 meeting, schedule within three business days,
  write up the learnings in the exercise-05 decision log.

**O-3. "Our data cannot leave this environment."**

- Concern encoded: residency, regulatory posture, IP
  sensitivity, sometimes a recent audit finding.
- Worst response: "We support SOC 2." Compliance badges do
  not answer residency.
- Baseline response:
  > "Agreed. The architecture for this pilot runs inference
  > and retrieval in-tenant; the only data that leaves is
  > whatever evidence your team chooses to attach to a
  > ticket. Here is the data-flow diagram and the
  > residency statement from the mod-108 package. If there
  > is a specific flow you want to see, point to it on the
  > diagram."
- Commit: walk the mod-108 ex-03 data-flow and residency
  doc in a joint session with infosec and legal.

**O-4. "What if the model is wrong?"**

- Concern encoded: reliability, legal exposure, loss of
  trust with their own stakeholders.
- Worst response: "Our accuracy is 98%." Single-number
  accuracies are usually marketing.
- Baseline response:
  > "Being wrong is a design input, not a surprise. The
  > pilot has four defenses. One: a rubric your team owns
  > that scores every output. Two: a reviewer sign-off
  > step you cannot bypass. Three: automatic flags when
  > groundedness or staleness fall below a gate. Four: a
  > kill switch your TPM can flip. The metrics are in the
  > weekly brief; we would catch a regression within one
  > cycle."
- Commit: show the mod-107 rubric + mod-110 SLO page on
  the sponsor's own tenant.

**O-5. "This is a solution looking for a problem."**

- Concern encoded: perceived vendor push; the stakeholder
  does not see the business case; sometimes they are right.
- Worst response: pitch harder.
- Baseline response:
  > "Possibly. Let me check — in your words, what is the
  > hardest hour of your team's week? If what we are
  > scoping does not touch it, we should rescope or stop.
  > The pilot's acceptance criteria are owned by your TPM
  > exactly so we can reset them if we are off."
- Commit: rescope conversation with TPM within one week;
  log in exercise-05.

**O-6. "This is going to get me sued / audited / fined."**

- Concern encoded: regulatory specificity, often
  well-informed. Jurisdictional requirements, sectoral
  rules, DPA specifics.
- Worst response: "We'll handle it." The stakeholder knows
  the vendor will not be the one in front of the regulator.
- Baseline response:
  > "You will be in that room, not me. Let me show the
  > mod-108 ex-04 DPA posture and the residual risks we have
  > named. Where are the specific regulatory requirements
  > you are measuring against? I would rather align the
  > evidence to your audit framework than guess."
- Commit: joint session with customer counsel and
  compliance; produce a crosswalk between the pilot's
  evidence and the stakeholder's audit framework.

**O-7. "Your team doesn't understand our domain."**

- Concern encoded: craft respect; often a reasonable
  objection; sometimes a test of humility.
- Worst response: list credentials.
- Baseline response:
  > "Likely true in places. The pilot's acceptance criteria
  > are owned by your practitioners precisely because you
  > know things we don't. Walk me through one case where
  > the system is wrong in a way that matters — I'll bring
  > that back to the eval set this week."
- Commit: ingest one named example into the mod-107 eval
  harness within the current cycle.

**O-8. "Why can't you just build X?"**

- Concern encoded: scope creep; a real unmet need; a
  practitioner who has already designed a feature in their
  head.
- Worst response: "Great idea, we'll add it." (Scope
  violation.) Or, "that's out of scope." (Shuts the door.)
- Baseline response:
  > "Hold the idea; it sounds real. Let me capture it as a
  > field-signal record so it gets triaged with the rest.
  > If it is in scope for this pilot, it lands in the
  > decision log and we date it. If it is for a later
  > phase, it joins the roadmap discussion. Either way
  > it will not be forgotten."
- Commit: write an FS record (mod-111 ex-01) with the
  stakeholder's name in the source; triage within one
  business day.

**O-9. "You're not listening."**

- Concern encoded: real; the FDE has not actually heard the
  stakeholder's point, or has reframed it to be answerable.
- Worst response: defend the reframing.
- Baseline response:
  > "You're right, I jumped ahead. Say it again — I want to
  > get the words right."
  >
  > `<pause; take notes in the stakeholder's words>`
  >
  > "So the concern is `<replay their framing, not yours>`.
  > Is that fair?"
- Commit: send the stakeholder the written version of
  their concern within 24 hours and ask them to correct it.

### 2.3 The decision tree — when to answer, when to defer, when to escalate

```
Objection raised
      │
      ▼
Is it a factual claim about the system?
   yes ──► Answer with evidence. If evidence is not at hand,
   │         commit to bringing it within one business day
   │         and do it. Never guess.
   no
      │
      ▼
Is it a concern about scope, data, or role boundaries?
   yes ──► Route to exercise-05 decision log; propose a
   │         decision at the next weekly review (exercise-03).
   no
      │
      ▼
Is it an emotional / relational concern (respect, trust,
prior burn)?
   yes ──► Acknowledge, pause, mirror (O-9 baseline). Do
   │         not try to solve it live with evidence; schedule
   │         a 1:1 to hear it out.
   no
      │
      ▼
Is it a regulatory / audit / legal concern?
   yes ──► Route to customer counsel + mod-108 ex-04 DPA
   │         check. Do not reassure live; commit to a joint
   │         session with counsel.
   no
      │
      ▼
Is this a stop-work concern (safety, data boundary breach,
imminent harm)?
   yes ──► Pause the pilot activity in question immediately.
   │         Escalate to exec sponsor + security reviewer in
   │         the same business day. Resume after decision log.
   no
      │
      ▼
Default: write down the concern in the stakeholder's words;
schedule a 1:1 within three business days.
```

Rules:

- **Stop-work escalations are not rare events to be
  debated.** The right posture is "pause first, decide
  second."
- **Decisions get logged** no matter how informal the
  conversation felt.
- **Emotional concerns get a scheduled 1:1**, not a live
  rebuttal. A stakeholder who feels heard will usually
  argue less in the next meeting.

### 2.4 Rehearsal cadence — two tracks

**Weekly rehearsal (30 minutes).** Internal to the FDE pod.

- **Setup**: FDE lead picks two objections from the catalog
  that are most likely this week based on the stakeholder
  map (§2.1) and the week's activity.
- **Format**: one pod member plays the stakeholder (reads
  the objection as scripted + adds their own improvisation);
  one plays the FDE; one observes with a scoring rubric
  (§4).
- **Timebox**: 10 minutes per objection, 5 minutes debrief
  per objection, 5 minutes meta-debrief at the end.
- **Rotation**: every pod member plays the stakeholder at
  least once per month. People learn resistance by
  defending it.

**Monthly dress rehearsal (60 minutes).** With a cross-pod
observer.

- A whole, specific meeting rehearsed end-to-end: either the
  weekly review (exercise-03) or an exec moment
  (exercise-01).
- Hostile stakeholder is played by someone outside the pod —
  another FDE pod, an account manager, or a sales engineer
  with ties to the customer.
- The observer scores against the rubric and writes a
  one-page debrief.

### 2.5 Debrief template — after a real conversation

Any real resistance conversation produces a short debrief
within 24 hours. Append-only, lives in the exercise-05
decision log or the mod-111 ex-01 field-signal corpus
depending on content.

```yaml
# debriefs/DB-2026-0014.yaml
id: DB-2026-0014
conversation_at: 2026-11-25T15:00Z
participants:
  fde: [role]
  customer: [role, role]
stakeholder_role: information-security-lead
objection_raised: |
  O-3 variant: "we cannot allow retrieval over our policy corpus
  unless it's in-tenant with named access controls"
context: |
  Raised during exercise-03 review, item 6 (risks walk).
  No prior signal; new stakeholder in their first weekly review.
response_given: |
  Baseline O-3 + offer to walk mod-108 ex-03 doc jointly.
commit_made: |
  Joint session with customer infosec, 2026-11-27 10:00 CET.
outcome: |
  Deferred to joint session. Stakeholder disposition updated
  to "watchful" (was "skeptical").
decisions_logged:
  - D-2026-0018 (accept in-tenant retrieval requirement)
followups:
  - action: Walk data-flow doc
    owner: FDE pod
    date: 2026-11-27
  - action: Add residency clause to charter
    owner: customer counsel
    date: 2026-12-02
tags:
  mod108: ex-03
  owasp_ml: ML05
lessons:
  for_pod: |
    "We cannot allow X unless Y" is nearly always rescopeable
    rather than a hard "no" — the Y is the design input.
```

Rules:

- **Debriefs are role-agnostic.** No names. Role + date +
  evidence.
- **Lessons are generalizable.** "For pod" lessons go into
  the field knowledge base (mod-111 ex-05 / exercise-06).
- **Patterns escalate.** If the same objection shows up
  three times across pilots, it becomes a pattern writeup
  in mod-111 ex-02 and a prompt entry in the catalog here.

### 2.6 Boundaries the FDE does not cross

Some responses are always wrong, independent of context:

- **Never promise capabilities that require roadmap work
  you cannot guarantee.** Route via mod-111 ex-03 / ex-04.
- **Never minimize a data-boundary concern** ("we're
  basically SOC 2"). Route via mod-108 ex-03 / ex-04.
- **Never agree to be sole decision-maker on scope** in a
  conversation with a customer stakeholder. Scope lives in
  the exercise-05 decision log, with customer TPM.
- **Never debate labor-relations topics live** (unions,
  role scope, pay). Route to the stakeholder's own HR or
  works-council process.
- **Never record a resistance conversation** without
  explicit consent from the stakeholder; even then,
  default to notes.
- **Never respond to a hostile stakeholder in writing
  within the hour.** Sleep on written replies; live replies
  that follow the catalog are fine.

### 2.7 When resistance means "stop"

Not all resistance is to be worked through. Three signals
that resistance is a stop sign:

- **Legal / regulatory veto** with named authority. Stop the
  activity in question until counsel clears it.
- **Works council / union consultation required** that has
  not happened. Stop ingestion / rollout until the required
  consultation is complete.
- **Fundamental scope mismatch** where the pilot cannot
  deliver what the customer needs within scope. The right
  move is a joint "wind down" conversation, documented in
  exercise-05, not a rework at 2 a.m.

Stopping is not failure. Pilots that stop cleanly on
principle are more fundable than pilots that limp.

### 2.8 Non-goals

- Sales objection handling. The vendor's sales team handles
  procurement objections; the FDE handles pilot-level
  concerns.
- Executive persuasion. Executives have their own channel
  (exercise-02).
- Media training. The FDE does not speak to press.
- Union negotiation. The customer's HR / works-council
  process owns that.

## 3. Validation steps

Before the resistance-handling kit is accepted as production:

1. **Stakeholder map present and refreshed within the
   last 30 days.**
2. **Objections catalog** contains at least §2.2's nine
   entries, with the pilot's own additions where relevant.
3. **Decision tree** is posted in the FDE pod's working
   space and cited in debriefs.
4. **Weekly rehearsal cadence** has run for four
   consecutive weeks; every pod member has played the
   stakeholder at least once.
5. **One monthly dress rehearsal** has run with a cross-pod
   observer.
6. **Debrief template** used for every real resistance
   conversation in the past 30 days (≥ 1).
7. **Recurring objection patterns** (same objection ≥ 3
   times across pilots) have been escalated to mod-111
   ex-02 pattern writeups.
8. **Boundaries list** (§2.6) acknowledged by every pod
   member in writing.
9. **No stop-work concern left live** past end-of-business
   day without a decision.
10. **Catalog crosswalk** to `OWASP ML*` / `MITRE ATLAS`
    / `mod-108` / `NIST AI RMF` done for each objection.

## 4. Rubric / review checklist

Score 0–2 per dimension; 22/30 passes.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Stakeholder map | None | Partial, outdated | Up-to-date within 30 days |
| Catalog coverage | <5 objections | 5–8 objections | ≥ 9 objections, pilot-specific additions present |
| Baseline response quality | Dismissive or sales-y | Technical but tin-eared | Named concern + evidence + commit |
| Decision tree used | Not referenced | Cited sometimes | Applied in every real debrief |
| Rehearsal cadence | None | Monthly only | Weekly + monthly dress rehearsal |
| Role rotation | Vendor-only | Some rotation | Every pod member played stakeholder in 30 days |
| Debrief template | Freeform notes | Template exists, inconsistent use | Every real conversation debriefed within 24 h |
| Boundary adherence (§2.6) | Promises made | Occasional slips | Zero violations |
| Stop-work recognition | Missed or debated live | Recognized sometimes | Pause-first, decide-second applied |
| Taxonomy crosswalk | None | Partial | Every catalog entry keyed to standards |
| Pattern escalation | None | Occasional | Recurring objections become ex-02 patterns |
| Emotional response handling | Rebut live | Acknowledge | Mirror + schedule 1:1 |
| Data / legal objection handling | Minimize | Partial | Route to mod-108 ex-04 + joint session |
| Written-reply discipline | Hot replies | Mixed | No written reply within an hour |
| Mentor review | None | Ad hoc | Quarterly review by outside pod lead |

## 5. Common mistakes

- **Treating resistance as sales objection.** The FDE is
  deploying, not selling; the response is honesty, not
  persuasion. Sales techniques (feel/felt/found, assumptive
  close) backfire with sophisticated customer stakeholders.
- **Promising capabilities to end the moment.** The
  commitment comes due; the pilot's credibility collapses.
  Route to mod-111 ex-03/ex-04 instead.
- **Minimizing data-boundary concerns.** A compliance
  stakeholder who feels dismissed becomes the pilot's
  loudest opposition. O-3 and O-6 are not "objections to
  handle"; they are design inputs.
- **Live rebuttal of an emotional concern.** "You're right
  to feel concerned, but…" is a rebuttal dressed as
  acknowledgment. Mirror and schedule.
- **Debating labor-relations live.** Not the FDE's
  jurisdiction. Say so, and route.
- **No debrief after a hard conversation.** The second
  conversation goes worse because nobody wrote down what
  the first one actually said.
- **Rehearsing once a year.** The muscle memory is gone
  when it is needed.
- **Stakeholder map with "disposition: supportive"
  everywhere.** Over-optimism now becomes ambush later.
- **Treating "we tried this before and it failed" as a
  sales objection.** It is a history lesson; take it
  seriously.
- **Stop-work concerns worked through live.** The pause is
  cheap; the harm from not pausing is not.
- **Running resistance conversations without notes.** The
  stakeholder's words in writing make the next
  conversation materially easier.
- **FDE as sole arbiter of scope.** Scope lives in
  exercise-05 with the TPM, not in a hallway with one
  FDE.

## 6. References

- **NIST AI Risk Management Framework.** `GOVERN 3.*`,
  `GOVERN 5.*`, `MAP 1.*`, `MAP 3.*`, `MANAGE 4.*` anchor
  resistance handling as governance input.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy for
  security-adjacent objections (§2.2 O-3, O-4, O-6, O-8).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Vocabulary for adversarial-risk
  objections.
  <https://atlas.mitre.org/>
- Companion exercises: exercise-01 (demo rehearsal uses
  hostile stakeholder), exercise-02 (weekly brief routes
  risks surfaced in resistance), exercise-03 (weekly review
  is the venue for most working-level resistance),
  exercise-05 (decision log receives logged decisions),
  exercise-06 (knowledge transfer surfaces post-pilot
  resistance about operational handoff).
- Companion modules: mod-102 (stakeholder map foundation),
  mod-107 (rubric used in O-4 / O-7), mod-108 ex-01/ex-03/
  ex-04 (data boundary / residency / DPA for O-3 / O-6),
  mod-111 ex-01 (field-signal capture for O-8 ideas),
  mod-111 ex-02 (pattern escalation for recurring
  objections), mod-111 ex-03 (platform-gap routing for
  capability objections).

# exercise-01 — Engineer an Executive Demo with Before/After Narrative · Reference Solution

## 1. Solution overview

The deliverable is a **runnable, reproducible executive demo** of
the pilot workflow paired with a **before/after narrative** that an
executive sponsor can retell in their own words within 60 seconds
of watching it. "Engineering" the demo is the whole point: the
scenario, the inputs, the toggles, the time budget, the failure
modes shown, and the rollback are all decided deliberately before
the meeting — never live.

Three principles separate a defensible executive demo from a sales
screenshare:

1. **The demo is a comparison, not a tour.** Executives decide on
   deltas. "Before" and "after" must be side-by-side artifacts the
   sponsor can forward: same task, same inputs, two workflows,
   measured.
2. **Nothing in the demo is live-generated for the first time.**
   Every path shown has been rehearsed with the exact inputs,
   models, prompts, and seeds that run on stage. Live generation
   only happens for the one moment where variability is the point
   — and that moment has a safety net (§2.6).
3. **The demo is a governance artifact.** It names what the
   system is and is not, surfaces residual risks, and shows the
   kill switch. Per **NIST AI RMF `GOVERN 1.*` / `MAP 5.*` /
   `MEASURE 2.*`**, executives need enough context to accept the
   residual risk they are endorsing — a glossy tour hides it.

> This exercise builds the **demo artifact and script**.
> Exercise-02 produces the executive brief that pairs with it,
> exercise-03 runs the weekly review it feeds, exercise-05 holds
> the scope decisions it must respect, and exercise-06 is the
> knowledge transfer that eventually replaces it.

Primary references (official):

- **NIST AI Risk Management Framework.** `MAP 5.*` (expected
  benefits and costs mapped), `MEASURE 2.*` (evaluate AI
  performance against identified metrics), and `GOVERN 1.*`
  (policies for transparent communication about AI capabilities
  and limitations) anchor why the before/after narrative is a
  governance artifact rather than marketing.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Used to name the
  residual-risk categories the demo must disclose if applicable
  (e.g., `ML01` input manipulation, `ML02` data poisoning,
  `ML09` output integrity).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Vocabulary for adversarial failure modes
  that the demo's "what can go wrong" slide may reference by
  technique id.
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) the executive sponsor and the specific decision the demo will support (go/no-go, budget renewal, expansion), (b) the sponsor's time budget and attention budget, (c) what the sponsor's organization already uses as the "before" workflow baseline, (d) whether the demo may show real customer data at all (mod-108 ex-01 sensitivity class), (e) which room / tenancy the demo runs in. -->

## 2. Worked implementation

### 2.1 Decide the decision first

An executive demo exists to move a specific decision from
"maybe" to "yes" or "no." Write the decision down in one
sentence before building anything:

> By end of this meeting, `<sponsor role>` decides whether to
> `<approve, extend, expand, defer, or stop>` the pilot on
> `<workflow>`, with budget `<amount>` and horizon `<n weeks>`.

If you cannot write the sentence, stop. A demo that supports no
decision is a status update dressed as a demo and drains
executive attention for the next one.

The decision determines three things downstream:
- Which "before" baseline to compare against (today's workflow,
  a competitor, no workflow at all).
- Which metrics belong on the "after" side (throughput, quality,
  cycle time, cost, risk).
- Which residual risks must be named (the ones that could
  reverse the decision later).

### 2.2 Structure — the six-beat demo

The demo is **ten minutes live, no more**. Executives time out
after 12. Six beats, strictly ordered:

| Beat | Time | Purpose |
|---|---|---|
| 1. Decision frame | 60 s | State the decision in plain English and the one metric that moves it. |
| 2. Before artifact | 90 s | Show the baseline workflow end-to-end with the *exact* input used in Beat 4. |
| 3. What we changed | 60 s | One architecture slide. What the AI system does, what it does not, where humans stay. |
| 4. After artifact | 180 s | Same input, new workflow. Side-by-side output with the Before. |
| 5. What can go wrong | 90 s | Three named failure modes, the guardrail for each, and the kill switch. |
| 6. Ask | 60 s | Repeat the decision frame. State what you need from the sponsor. |

The remaining three minutes are reserved for questions.

Deviation rules:
- **Never extend Beat 2 past 90 s.** The "before" bores the
  sponsor who lives in it every day; your job is to show you
  understand it, not relive it.
- **Never shorten Beat 5.** The failure-modes beat is the
  governance beat. Cutting it signals you are selling, not
  deploying.
- **Never run Beat 4 before Beat 3.** Executives who see the
  output before the boundary conditions anchor on magic instead
  of on scope.

### 2.3 The before/after artifact pair

The core deliverable is a **pair of side-by-side artifacts** the
sponsor can forward in email after the meeting. The artifact
pair is the demo even if the live software never runs.

Each artifact is one page. Same task, same input, same
evaluator (a role, not a person).

```
┌────────────────────────── BEFORE ─────────────────────────┐
Task:            Summarize contract exhibit set for review.
Workflow:        Analyst reads 32 pdfs, extracts clauses,
                 writes a one-page memo.
Input used:      Fixture C-11 (32 pdfs, 412 pages).
Time:            ~4.5 h end-to-end (analyst log).
Quality:         Rubric score 3.7/5 on pilot rubric R-01.
Cost:            ~$<rate>·4.5h.    [source: pilot tracking]
Residual risk:   Variance in rubric score across analysts
                 (observed range 3.2–4.1 on R-01).
└───────────────────────────────────────────────────────────┘
```

```
┌────────────────────────── AFTER ──────────────────────────┐
Task:            Same.
Workflow:        AI drafts; analyst reviews, edits, signs off.
Input used:      Fixture C-11 (same pdfs).
Time:            <value from pilot measurement, with CI>.
Quality:         Rubric score X/5 on R-01, +/- CI, n = ?.
Cost:            <inference + analyst-review time>.
Residual risk:   F-02 snapshot-shift on retrieval under
                 corpus churn (see mod-110 ex-04). Analyst
                 sign-off remains mandatory.
└───────────────────────────────────────────────────────────┘
```

Rules for the artifact pair:

1. **Same input fixture.** If Before used fixture C-11, After
   runs on fixture C-11. Different inputs invalidate the
   comparison and executives smell it.
2. **Same rubric or metric.** The rubric used in Before is the
   rubric used in After, with the same evaluator role. Switching
   rubrics mid-demo is the single most common credibility leak.
3. **Honest confidence intervals.** If n is small or variance
   is high, say so inline. "Rubric 4.3/5 on n=8, CI ±0.4" reads
   as grounded; "Rubric 4.3/5" without an n reads as marketing.
4. **No cherry-picked inputs.** The input is pre-declared in
   the exercise-05 decision log and selected by the pilot
   evaluation plan from mod-107.
5. **Residual risk present on both sides.** Baseline has
   residual risk too (analyst variance, fatigue, PTO coverage).
   Showing it on the Before side neutralizes the "AI is risky
   but today is safe" false dichotomy.

### 2.4 The scenario — one task, pre-registered

Pick one task. One. Executives remember one; attempting two
produces a tour (§2.1 principle 1).

The scenario is pre-registered in the exercise-05 decision log
48 hours before the demo:

```yaml
# decisions/D-2026-0014.yaml
decision: pre-register exec demo scenario for sponsor review
date: 2026-11-28
scenario:
  pilot: U-02
  task: contract-exhibit-summarization
  input_fixture: C-11
  rubric: R-01
  evaluator_role: pilot-legal-reviewer
  n: 8
  models_used: [<model-id>, retrieval-index v4]
  seed: 7
  expected_output_variance: "see §2.6 safety net"
dry_runs:
  - 2026-11-29T14:00Z  by FDE-pod
  - 2026-11-30T15:00Z  by FDE-pod + customer-TPM observer
```

The pre-registration serves three purposes:
- It prevents the sponsor's lieutenants from asking "why this
  input?" live. The answer is in writing.
- It keeps the FDE honest about variance (§2.6).
- It makes the demo repeatable at the next cycle for trend
  reporting.

### 2.5 The architecture slide

One slide, four boxes, one page of speaker notes. The boxes
match the mod-104 architecture pattern used in the pilot. The
slide names:

- **What the system does** (verb, scoped).
- **What it does not do** (verb, out-of-scope list from the
  exercise-05 decision log).
- **Where humans remain required** (named sign-off step, cites
  mod-109's rollout gate).
- **Where the data lives** (tenancy + residency per
  mod-108 ex-03, one sentence).

Residual risks named here, keyed to taxonomies when applicable:
- `OWASP ML01` — prompt / input manipulation.
- `OWASP ML02` — data poisoning (relevant if retrieval ingests
  new material in-flight).
- `OWASP ML09` — output integrity.
- `MITRE ATLAS AML.T0043` or similar — adversarial technique
  categorization when the pilot has seen one.

Only name what applies. A demo that claims to mitigate every
category reads as fabricated. A demo that names three real
categories reads as a team that has done the work.

### 2.6 The one live moment — and its safety net

Live generation is reserved for **one** moment in Beat 4, to
show the system is not a video. The rest of the demo uses
pre-captured artifacts.

Safety net for the live moment:

- **Deterministic seeds** where the stack supports them.
- **Prompt and model frozen** (named commit sha / model id;
  no "let me tweak this" in the room).
- **Timeout + fallback**: a 10-second wall clock per request,
  after which the pre-captured artifact appears. The sponsor
  never watches a spinner.
- **Network isolation plan**: the demo tenancy is reachable
  from the venue's network; rehearsal from the venue happens
  at least once.
- **Local fallback deck**: full After artifact slides are in
  the deck. If the system is down, the demo still runs; the
  live moment becomes "and this is where you would normally
  see the draft come back in ~3 seconds — here is one from
  yesterday's rehearsal."

Live moments to avoid:
- Live retrieval over an index that may have changed since
  rehearsal (snapshot-shift in mod-110 exercise-04 terms).
- Live model routing when a model is in staged rollout
  (mod-109); you may land on a different variant on stage than
  in rehearsal.
- Live tool calls that touch write paths. Read-only or sandbox
  only.

### 2.7 The narrative — rehearsing the before/after sentence

The sponsor must be able to repeat the demo to their boss in
one sentence. Write that sentence first, then rehearse into it.

Template:

> "Today, `<role>` spends `<X hours>` on `<task>` with
> `<quality signal>`. With the pilot, the same work takes
> `<Y>` with `<quality signal after>`, and the `<named human
> step>` stays in place. The residual risk is
> `<named failure mode>`, with `<guardrail>`."

Example (illustrative, uses placeholder metrics):

> "Today, our contract reviewers spend ~4.5 hours per exhibit
> set with rubric score ~3.7/5. With the pilot, the same work
> takes <measured> with rubric <measured>, and the lead
> attorney sign-off stays in place. The residual risk is
> retrieval snapshot drift on corpus churn, with a daily
> rebuild gate."

Three rehearsals, minimum:
- **Solo** — FDE speaks the sentence out loud, timed.
- **Pod** — FDE pod listens and edits for jargon.
- **Hostile** — one pod member plays the skeptical lieutenant
  from the sponsor's team (exercise-04 is the full role-play).

### 2.8 Failure modes shown on purpose

Pick three failure modes to show. Hiding failure modes is the
fastest way to lose a sophisticated executive.

Candidates (by category):

| Category | Shown as | Guardrail shown |
|---|---|---|
| Retrieval staleness (mod-110 F-02) | A query that would return a stale doc; the system flags "last-rebuilt 2h ago" | Daily rebuild gate + staleness surface |
| Hallucination / groundedness (mod-107) | A low-groundedness response + the automatic "needs human review" banner | Groundedness oracle + reviewer queue |
| Prompt injection (`OWASP ML01`) | A crafted exhibit excerpt that tries to override the summary instruction | Input isolation layer + output validator |
| Model variance (mod-109) | Two runs on the same input showing different phrasing | Pre-registered rubric + reviewer sign-off |
| Data boundary (mod-108 ex-03) | The tenancy / residency banner in the UI | Named access control + audit log |

Pick the three that are **most likely to come up from the
sponsor's room** — their security officer, their counsel,
their COO. If you don't know who will be in the room, ask
before the demo; the exercise-04 role-play surfaces the
questions.

### 2.9 The ask — closing Beat 6

The last 60 seconds restates the decision frame and names:

- **What you need** from the sponsor by **when** (signature,
  budget line, named reviewer time).
- **The gate** the ask unlocks (next milestone from the
  mod-109 rollout plan).
- **The rollback** if the decision later needs to reverse (the
  kill switch surface, who flips it).

Say the ask last. Executives who hear the ask first anchor
cost, not value; executives who hear the ask after the
comparison and the risks anchor "informed decision."

### 2.10 Logistics checklist

- **Room / remote**: confirm display, aspect ratio, laptop
  input, backup laptop.
- **Network**: run the demo from the venue network at least
  once; measure first-token latency and the 90th-percentile.
- **Access**: sponsor already has read access to the
  after-meeting bundle in the agreed location (not a vendor
  SaaS unless mod-108 ex-01 allows).
- **Recording**: default **off**. Recording of an AI output is
  a retention event. If the sponsor asks to record, consult
  mod-108 ex-04 DPA guidance first.
- **Attribution**: the exhibit text is redacted or synthetic
  per mod-108 ex-01 sensitivity class.
- **Printed one-pager**: the exercise-02 brief is on the
  table. Executives who tune out of the demo read the brief.

### 2.11 After the meeting — within 24 hours

Three artifacts land in the sponsor's inbox:

1. The before/after one-pager (§2.3).
2. The exercise-02 one-page brief restating the decision and
   the ask.
3. The exercise-05 decision-log entry recording the
   pre-registered scenario and the measured outcome.

The decision itself (go / defer / stop) is captured as its own
decision-log entry (exercise-05), with the sponsor's name
quoted and the rollback path referenced.

## 3. Validation steps

Before the demo is cleared to run:

1. **Decision sentence written** per §2.1 and reviewed by the
   FDE lead and the account lead.
2. **Scenario pre-registered** in the exercise-05 decision log
   48 h before the demo, with fixture id, rubric, n, seed, and
   model id.
3. **Before/after artifact pair** produced on the pre-registered
   fixture, with honest CIs, and reviewed by the customer-side
   TPM for factual accuracy.
4. **Two dry runs** completed, one on the actual stage network,
   one with a hostile observer in the room.
5. **Architecture slide** reviewed by security / compliance
   reviewer (mod-108) and lists residual risks by official
   taxonomy where applicable.
6. **Three failure modes** rehearsed, each with the guardrail
   shown and the kill switch named.
7. **Fallback deck** complete; the demo runs end-to-end with
   the network unplugged.
8. **Attribution and redaction** cleared per mod-108 exercise-01;
   no PII or confidential text appears on screen without a
   redaction pass.
9. **Live-moment safety net** tested (seed set, timeout wired,
   fallback artifact a single keystroke away).
10. **Post-meeting bundle** pre-staged so it can be sent within
    24 h of the demo.

## 4. Rubric / review checklist

Score 0–2 per dimension; 24/34 passes before the demo is
cleared to run. The rubric is also used post-demo to grade the
recording (if any) for continuous improvement.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Decision sentence | Absent | Vague | Specific decision, owner, horizon |
| Scenario pre-registration | None | Internal only | In exercise-05 log, visible to sponsor |
| Same-input discipline | Different inputs Before/After | Same task, different inputs | Same fixture id, same seed |
| Rubric consistency | Different rubrics | Same rubric, different evaluators | Same rubric and evaluator role |
| Confidence intervals | Absent or hidden | Present, not explained | Present, n stated, interpretation given |
| Architecture slide boundary | Only "what it does" | "Does / does not" present | Does / does not / human-in-the-loop / data boundary all present |
| Residual risk vocabulary | Generic | Named failure modes | Keyed to OWASP ML / ATLAS where applicable |
| Failure-mode demo | None | Narrated, not shown | Three live-visible failures with guardrails |
| Kill switch visibility | Not named | Named | Named and demonstrated |
| Six-beat timing | Over 12 min | Over 10 min | ≤ 10 min, no beat skipped |
| Live-moment safety net | None | Timeout only | Seed + timeout + fallback artifact + venue-network dry run |
| Rehearsal depth | One run | Pod rehearsal | Pod + hostile dry run |
| Attribution and redaction | Not reviewed | Reviewed | Reviewed by security/compliance, signed off |
| Post-meeting bundle | Not pre-staged | Pre-staged partial | Three artifacts ready to send within 24 h |
| Ask clarity | Absent | Present | Specific, dated, owned |
| Reversibility surfaced | Absent | Mentioned | Rollback path named with gate + operator |
| Governance language | Marketing tone | Mixed | Reads as a governance artifact (NIST AI RMF alignment) |

## 5. Common mistakes

- **Tour instead of comparison.** Demos that walk through the
  UI without a Before side give executives nothing to decide
  against. Rebuild around the §2.3 artifact pair.
- **Live generation on an unseeded path.** The first time
  variance produces a weak answer live, credibility is gone.
  Seeds and fallbacks are not paranoia; they are professional
  practice.
- **Different inputs Before/After.** The sponsor will notice.
  If they don't, their security officer will.
- **Hiding residual risk.** Sophisticated executives trust
  teams that name their risks more than teams that don't.
  "We mitigate everything" reads as naive or deceptive.
- **Running Beat 4 without Beat 3.** The after-output without
  the architecture boundary is magic; magic cannot be approved.
- **Using the sponsor's time for status.** The weekly review
  (exercise-03) is where status lives. The exec demo is for a
  decision.
- **Letting the demo drift past 10 minutes.** The attention
  budget is finite and shared with Q&A. Protect it.
- **No pre-registration.** Live-choosing inputs in the room
  invites "why that one?" The decision log is the answer.
- **Letting marketing own the slides.** A decision artifact is
  a different genre than a sales deck; swap any slide that
  oversells.
- **No post-meeting bundle.** The sponsor walks out, cannot
  retell the story, and the decision stalls. The 24-hour
  bundle is where decisions actually get made.
- **Treating "demo failed" as a career event.** If the system
  fails live, the fallback runs and the team names what
  happened; teams that recover visibly earn trust that no
  perfect demo can buy.
- **Showing customer data on stage without clearance.** A demo
  that leaks data is worse than a demo that fails. Mod-108
  ex-01 sensitivity class decides what is on screen.

## 6. References

- **NIST AI Risk Management Framework.** `MAP 5.*` (expected
  benefits and costs), `MEASURE 2.*` (performance against
  metrics), `GOVERN 1.*` (transparent communication of
  capabilities and limitations) anchor §2.1, §2.5, §2.8.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Residual-risk
  vocabulary used in §2.5 and §2.8.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Technique-id vocabulary for adversarial
  failure modes shown in §2.8.
  <https://atlas.mitre.org/>
- Companion exercises: exercise-02 (one-page exec brief paired
  with this demo), exercise-03 (weekly review this demo feeds
  into), exercise-04 (resistance handling the rehearsal
  prepares for), exercise-05 (decision log that pre-registers
  the scenario), exercise-06 (knowledge transfer that
  eventually retires the "vendor-demos-it" pattern).
- Companion modules: mod-104 (architecture slide), mod-107
  (eval rubric for the quality column), mod-108 ex-01 (data
  sensitivity for what appears on stage), mod-108 ex-03
  (tenancy / residency), mod-108 ex-04 (DPA / recording),
  mod-109 (rollout gate and kill switch), mod-110 ex-04
  (failure modes used in Beat 5).

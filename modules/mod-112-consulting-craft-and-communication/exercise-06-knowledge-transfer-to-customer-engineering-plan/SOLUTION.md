# exercise-06 — Knowledge Transfer to Customer Engineering Plan · Reference Solution

## 1. Solution overview

The deliverable is a **knowledge transfer plan (KT plan)** that
moves operational ownership of the pilot workflow from the
vendor FDE pod to the customer's engineering (or
engineering-adjacent) team. The plan is a dated, named,
reviewable artifact that runs over a defined handoff window
and ends with the customer team operating the system without
the FDE in the loop for routine operations. It is the exercise
that lets the pilot *end* cleanly — either into a renewal
without FDE dependency, or into a wind-down with no abandoned
dependencies.

Three principles separate a defensible KT plan from "we
scheduled some sessions":

1. **The plan is operational, not educational.** It lists the
   runbooks, SLOs, dashboards, access roles, and on-call
   duties the customer team will own. Education is a means;
   operation is the end. Per **NIST AI RMF `GOVERN 2.*`
   (accountability) and `MANAGE 4.*` (continuous
   improvement, documentation, roles)**, the KT plan is how
   accountability actually transfers.
2. **Transfer is verified, not declared.** A role has
   transferred when the customer team has done the work
   unassisted for N cycles. Stated-but-not-verified transfer
   is the single most common mistake in FDE engagements.
3. **The plan has a wind-down branch.** If the pilot ends
   without renewal, the plan still produces a clean exit:
   data custody, access revocation, retention schedule,
   remaining-risk disclosure. A KT plan that assumes success
   is incomplete.

> This exercise consumes every other mod-112 exercise: the
> decision log (exercise-05) is the handoff manifest, the
> weekly brief (exercise-02) becomes a customer-owned
> artifact, the weekly review (exercise-03) is handed off to
> customer facilitation, exercise-01 demos retire when the
> customer can run them, exercise-04 resistance
> patterns inform which stakeholders need deeper transfer.
> It also consumes mod-107 (eval harness), mod-108 (security
> and compliance posture), mod-109 (rollout gates), mod-110
> (observability + oncall), and mod-111 (field-to-product
> loop).

Primary references (official):

- **NIST AI Risk Management Framework.** `GOVERN 2.*`
  (accountability), `GOVERN 4.*` (documentation),
  `MANAGE 2.*` (risk management strategies implemented),
  `MANAGE 4.*` (continuous improvement, documentation,
  roles) anchor the KT plan as governance transfer.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Residual
  risks disclosed in the exit and surfaced in the training
  curriculum.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Adversarial-pattern vocabulary used in
  the "what to watch for" section of the KT curriculum.
  <https://atlas.mitre.org/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) the customer-side team that will own the system (platform, data, ML engineering, SRE, business team), (b) the handoff window (default 8–12 weeks after pilot stabilization), (c) the paid-support model after handoff (break-fix, retainer, none), (d) the retention and residency obligations post-transfer under mod-108 ex-04 DPA, (e) whether any transfer is contingent on legal events (signed MSA, DPA amendment). -->

## 2. Worked implementation

### 2.1 The two branches — renewal or wind-down

The KT plan has one head and two branches. Make the branch
explicit from the start.

- **Head**: everything through "pilot is stable, operations
  are clean, decision point reached." This phase builds the
  runbooks, dashboards, and roles regardless of outcome.
- **Branch A — renewal transfer**: customer team becomes
  the operator; FDE pod transitions to back-stop. Typical
  handoff window 8–12 weeks after stability.
- **Branch B — wind-down**: pilot does not renew; the plan
  retires the system, revokes access, migrates data
  custody, and discloses remaining risk. Typical wind-down
  window 2–6 weeks.

Rules:

- **Decide the branch only once the data supports it** —
  the exec demo (exercise-01) + brief trail (exercise-02) +
  decision log (exercise-05) provide the evidence base.
- **Pre-write both branches.** A wind-down drafted the day
  of cancellation is a mess; a wind-down drafted during
  stability is a service.
- **The customer co-signs the branch decision** in an
  exercise-05 decision-log entry.

### 2.2 The transfer manifest — what transfers, to whom

A single page enumerating each operational responsibility,
its current owner (FDE role), its target owner (customer
role), its transfer method, its verification criterion, and
its date.

```
| Responsibility                   | From       | To                 | Method        | Verified when             | Date      |
|----------------------------------|------------|--------------------|---------------|---------------------------|-----------|
| Model routing / rollout (mod-109)| FDE lead   | customer-platform  | Shadow + runbook | 2 rollouts unassisted  | 2027-02-15|
| Eval harness (mod-107)           | FDE pod    | customer-ML-eng    | Co-ownership → sole | 1 cycle unassisted   | 2027-01-31|
| On-call / triage (mod-110 ex-04) | FDE pod   | customer-SRE       | Shadowed on-call  | 2 incidents handled   | 2027-02-28|
| Postmortems (mod-110 ex-05)      | FDE lead   | customer-SRE lead  | Co-author → sole  | 1 postmortem authored | 2027-02-28|
| Field-signal triage (mod-111)    | FDE pod    | customer-TPM       | Co-triage        | 1 week unassisted      | 2027-01-15|
| Weekly brief (exercise-02)       | FDE lead   | customer-TPM       | Co-write → sole  | 2 briefs unassisted    | 2027-02-15|
| Weekly review (exercise-03)      | FDE lead   | customer-TPM       | Co-facilitate    | 2 reviews unassisted   | 2027-02-15|
| Decision log (exercise-05)       | FDE lead   | customer-TPM       | Co-steward       | 1 cycle unassisted     | 2027-01-31|
| DPA posture (mod-108 ex-04)      | FDE + counsel | customer counsel | Walk-through     | DPA signed             | 2026-12-31|
| Access roles (mod-108 ex-03)     | FDE pod    | customer-IAM       | Delegation       | Roles mirrored         | 2027-01-15|
| Exec sponsor relationship        | FDE lead   | customer-TPM       | Introduce → exit | 2 standups unassisted  | 2027-03-01|
```

Rules:

- **Every row has all six columns.** A missing column
  (owner, method, verification, date) means the row is
  decorative.
- **Verification is behavioral, not verbal.** "Trained" is
  not verification; "handled an incident unassisted" is.
- **Verification is N cycles, not 1.** A single successful
  cycle might be luck; two or more is a transfer.

### 2.3 The transfer method — four modes

Every responsibility transfers via one of four modes. State
the mode in the manifest.

**Mode 1 — Shadowed.** Customer observes FDE do the work
for M cycles, then does the work with FDE observing for N
cycles. Typical M + N: 2 + 2. Used for operational duties
where muscle memory matters (on-call, incident response,
weekly review facilitation).

**Mode 2 — Co-ownership → sole.** FDE and customer own
jointly for a window; ownership shifts formally on a
named date. Used for authored artifacts (eval harness,
pattern writeups, weekly brief).

**Mode 3 — Delegation.** FDE grants the customer the
access, surface, or authority; customer uses it with FDE
as consultant. Used for config and access ownership
(IAM, feature flags, kill switch).

**Mode 4 — Walk-through.** FDE documents the artifact;
customer reads and acknowledges. Used for static docs
(data-flow diagrams, DPA, residency statements).
Walk-through is the weakest transfer mode; use it only
for genuinely static artifacts.

### 2.4 The runbook library — what the customer takes with them

The customer team receives a runbook library that mirrors
the mod-110 practice. Each runbook is one page, procedural,
verified in practice.

Required runbooks:

- **R-oncall** — mod-110 ex-04 page response. Includes
  severity ladder, kill-switch procedure, who to wake.
- **R-rollout** — mod-109 rollout gate procedure (canary,
  rollback, kill).
- **R-eval-regression** — mod-107 eval regression
  response.
- **R-retrieval-rebuild** — retrieval index rebuild
  procedure (mod-111 ex-02 pattern consumption).
- **R-DPA-event** — data-handling event response
  (mod-108 ex-04).
- **R-access-event** — IAM role grant / revoke procedure
  (mod-108 ex-03).
- **R-postmortem** — postmortem authoring (mod-110 ex-05).
- **R-field-signal** — mod-111 ex-01 capture + triage.
- **R-kill-switch** — kill-switch flip, communications,
  and re-enable.
- **R-brief** — exercise-02 brief authoring.
- **R-review** — exercise-03 weekly review facilitation.
- **R-decision** — exercise-05 decision-log authoring.
- **R-resistance** — exercise-04 resistance-handling
  pocket card (summary of the catalog, not the full
  document).

Rules:

- **One page.** Pages that run long are not runbooks.
- **Procedural, imperative mood.** "Open X. Click Y. If
  Z, do W." Not essays.
- **Verified in exercise.** A runbook is not shipped
  until someone other than its author has walked it in
  practice and corrected the one thing that was wrong.
- **Linked to its canonical source.** The runbook points
  to the mod-XXX exercise or exercise-05 decision that
  justifies each step.

### 2.5 The curriculum — what the customer learns

The learning curriculum is designed around the manifest.
Four tracks, each with a time budget.

**Track 1 — Operator (customer-SRE, ~20 h over 4 weeks).**

- Session 1: pilot architecture + residency boundary
  (mod-104, mod-108 ex-03).
- Session 2: observability + SLOs (mod-110 ex-01/ex-03).
- Session 3: on-call + incident response (mod-110
  ex-04/ex-05).
- Session 4: kill switch + rollback + rollout gates
  (mod-109).
- Live exercise: handle a shadowed oncall rotation.
- Checkpoint: pass two mock incidents unassisted.

**Track 2 — ML engineer / platform (customer-ML or platform,
~24 h over 6 weeks).**

- Session 1: model routing, prompts, and version pinning
  (mod-104).
- Session 2: eval harness + rubrics (mod-107).
- Session 3: retrieval, grounding, and drift (mod-105,
  mod-110 ex-04 F-02).
- Session 4: residual risks and security surface (OWASP
  ML Top 10 + MITRE ATLAS crosswalk).
- Live exercise: author one eval regression end-to-end.
- Checkpoint: ship one rollout change unassisted with the
  rollout runbook.

**Track 3 — TPM / program (customer-TPM, ~16 h over 4
weeks).**

- Session 1: weekly brief (exercise-02), decision log
  (exercise-05).
- Session 2: weekly review facilitation (exercise-03).
- Session 3: resistance-handling baseline (exercise-04).
- Session 4: field-to-product loop and pattern writeups
  (mod-111).
- Live exercise: facilitate two weekly reviews with FDE
  observing silently.
- Checkpoint: author one weekly brief solo with sponsor
  sign-off.

**Track 4 — Sponsor / exec (customer-exec, ~3 h total).**

- Session 1 (90 min): architecture, residual risks,
  governance posture (mod-104, mod-108, NIST AI RMF).
- Session 2 (90 min): what changes after FDE exits —
  escalation paths, retainer model, roadmap channel.
- Checkpoint: receive two consecutive customer-authored
  briefs without escalation to FDE.

Rules:

- **Checkpoint is behavioral.** No checkpoint without an
  action the customer team performed.
- **Timing follows readiness, not calendar.** The
  manifest dates are plans; they move if a checkpoint
  isn't hit.
- **Materials are customer-tenant resident.** No training
  deck lives only in the vendor tenant post-handoff.

### 2.6 Access and credentials — the transfer surface

Access transfer is the most error-prone part of KT.

Required steps:

1. **Inventory**: list every credential, API key, service
   account, role grant, and shared mailbox the FDE pod
   has in the customer's environment.
2. **Classify**: each item is either (a) vendor-owned
   and must leave, (b) vendor-owned and transitions to
   customer, or (c) customer-owned and stays.
3. **Mirror**: create customer-side equivalents for every
   (b) item before revocation. "Mirror then revoke" is the
   rule.
4. **Revoke on date**: scheduled revocation per the
   manifest, done by customer IAM, witnessed by FDE.
5. **Smoke test**: after revocation, the customer runs the
   operator-track smoke test to verify the system still
   works without FDE access.
6. **Document**: the inventory + classification + revoke
   dates live in the exercise-05 decision log as a
   one-way decision entry.

Rules:

- **Default to revoke.** If an access is not needed for
  back-stop support, it leaves.
- **No shared accounts survive.** Every credential maps
  to a role; shared accounts are closed.
- **Break-glass access is explicit.** If the renewal
  branch retains a vendor emergency surface, the
  break-glass procedure (how to grant, logging, timeout,
  revocation) is documented and tested.

### 2.7 The back-stop model — what "FDE support after exit" means

If the branch is renewal and the vendor stays involved in
some capacity, define what FDE support means after exit.

Four tiers, pick one per engagement:

- **None.** No vendor involvement post-exit. The
  customer owns everything; vendor is only reachable via
  product support.
- **Break-fix.** Vendor available for incident response
  at an agreed SLO; no routine involvement.
- **Office hours.** Scheduled weekly office hours; no
  on-call commitment.
- **Retainer.** Named FDE hours per month; involvement
  within an agreed scope sheet.

Rules:

- **State the tier.** Ambiguity about back-stop is the
  single most common post-exit conflict.
- **Separate SLA from SLO.** Promise what you can
  deliver and no more.
- **Define exit from back-stop.** Every tier has an end
  date or an evergreen-with-review clause.

### 2.8 The wind-down branch — a specific checklist

If the branch is wind-down, the plan runs a different arc.

```
Wind-down checklist
───────────────────
□  Decision to wind down logged in exercise-05 (one-way).
□  Communication to sponsor and working team within 48 h.
□  Access revocation schedule drafted (§2.6).
□  Data custody decision: return, destroy, or retain
    (per mod-108 ex-04 DPA).
□  Retention clocks applied to all pilot artifacts.
□  Patterns worth keeping escalated to mod-111 ex-02
    permanent writeups.
□  Platform requests already in flight: either land, or
    re-scope to post-pilot (mod-111 ex-03).
□  Final residual-risk disclosure to customer sponsor
    (one page; what the customer takes on by exiting).
□  Final decision-log audit (one-way vs reversible;
    anything accepted as residual risk).
□  Tenant decommission (vendor side) completed and
    witnessed.
□  Lessons-learned retro with customer TPM (not
    optional; feeds mod-111 ex-05 knowledge base).
```

Rules:

- **Wind-down is not failure to be hidden.** Clean
  wind-downs preserve the customer relationship and the
  team's reputation.
- **Data custody is first.** Before any revocation, the
  custody decision is logged and executed.
- **Residual risk is disclosed.** The customer may be
  inheriting technical debt or an unsupported surface;
  say so in writing.

### 2.9 Sensitivity, residency, retention

- **Residency**: KT plan + runbooks + inventory live in
  the customer tenant. The vendor retains a sanitized
  pattern copy for mod-111 ex-05 (field knowledge
  base) only with customer consent.
- **Sensitivity**: KT plan inherits the pilot's
  working-doc class; runbooks that touch customer
  procedures inherit the customer's internal classification.
- **Retention**: KT plan retains per the pilot retention
  schedule; after handoff, custody of the plan transfers
  to customer records management.
- **DPA**: handoff that changes the data-controller /
  data-processor relationship triggers mod-108 ex-04
  review before transfer completes.
- **Credentials**: inventory is retained as a one-way
  decision-log entry; the credential bodies are destroyed
  per vendor key-management policy.

### 2.10 Non-goals

- A certification program. Checkpoints are behavioral,
  not credentialed.
- A sales-renewal pitch. The KT plan is operational; the
  renewal conversation is a separate channel.
- A full rewrite of the customer's org. Transfer lands in
  roles that already exist; org changes are the
  customer's to make.
- A permanent dependency. The plan intentionally reduces
  FDE involvement; evergreen dependency is a failure
  mode, not a design.

## 3. Validation steps

Before the KT plan is accepted as production:

1. **Transfer manifest** (§2.2) complete, with all six
   columns per row, co-signed by customer TPM and FDE
   lead.
2. **Branch pre-decided** (renewal or wind-down) and
   logged in exercise-05.
3. **Runbook library** (§2.4) published; each runbook
   walked once by someone other than its author.
4. **Curriculum** (§2.5) scheduled; checkpoints for each
   track are behavioral.
5. **Access inventory** (§2.6) complete, classified,
   mirrored, and revocation scheduled.
6. **Back-stop tier** (§2.7) stated in writing and signed
   by both parties.
7. **Wind-down branch** (§2.8) pre-drafted even in a
   renewal scenario (so a late pivot is survivable).
8. **DPA check** (mod-108 ex-04) completed for the
   data-controller / processor change.
9. **Residual-risk disclosure** (§2.8) drafted and
   reviewed by security / compliance.
10. **Post-handoff shadow period** of at least two
    cycles scheduled, with explicit "FDE silent" windows
    to validate transfer.
11. **Verification criteria met**: no manifest row marked
    "transferred" without its N-cycle behavioral check.

## 4. Rubric / review checklist

Score 0–2 per dimension; 26/36 passes.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Manifest completeness | Freeform | Partial rows | All six columns, every row |
| Branch pre-decided | None | Implicit | Logged in exercise-05 |
| Verification is behavioral | "Trained" | Single-cycle | N-cycle unassisted |
| Transfer modes named | None | Mixed | Each row has one of four modes |
| Runbook library | Missing | Partial | Full set, each one page, verified by non-author |
| Curriculum tracks | One track only | 2–3 tracks | Four tracks with behavioral checkpoints |
| Access inventory | None | Partial | Inventoried, classified, mirrored, revoke dated |
| Back-stop tier | Ambiguous | Stated | Stated, signed, with exit |
| Wind-down pre-drafted | None | Draft exists | Pre-drafted and reviewed, ready to activate |
| DPA check | Skipped | Drafted | Completed and signed |
| Residual-risk disclosure | Missing | Partial | One-page disclosure, reviewed by sec/compliance |
| Residency of materials | Vendor tenant | Mixed | Customer tenant for all transferred artifacts |
| Credentials discipline | Shared accounts live | Partial | No shared accounts; mirror-then-revoke verified |
| Post-handoff shadow | None | Scheduled only | At least two "FDE silent" cycles passed |
| Documentation of lessons | None | Debrief only | Lessons feed mod-111 ex-05 and future pilots |
| Governance tone | Marketing | Mixed | NIST AI RMF accountability transfer evident |
| Customer sponsorship | FDE pushes | Customer nominally supports | Customer-side owner named per responsibility |
| Timeline realism | Over-ambitious | Mostly plausible | Dates revise on readiness, not calendar |

## 5. Common mistakes

- **Declaring transfer without verification.** "We did a
  training session" is not a transfer. The customer
  must have done the work unassisted.
- **Single-cycle checkpoints.** One successful cycle is
  evidence, not transfer. N ≥ 2 is the floor.
- **Access transfer at the end.** Access is the thing
  most likely to break post-exit; mirror early, revoke
  late, test in between.
- **No wind-down branch.** The pilot that assumes
  renewal is unprepared for the pivot; drafts of both
  branches cost little.
- **Shared accounts surviving handoff.** The customer
  cannot audit a shared credential; they also cannot
  revoke it without breaking FDE back-stop.
- **Walk-through for everything.** Walk-through is the
  weakest transfer mode; using it for operational
  duties means they will not transfer.
- **Ambiguous back-stop.** "We're still around if you
  need us" collapses into unlimited support on the
  worst day. State the tier.
- **DPA skipped.** Changing the controller/processor
  posture without a DPA review is a compliance event.
- **Residual-risk hidden in exit.** Customers accepting
  silent risk resent the vendor at the first incident.
  Disclose in writing.
- **No shadow period.** Transferring in theory and
  leaving on the same day is a recipe for a crisis
  call-back.
- **Training materials only in vendor tenant.** After
  exit, access drops; the customer can't read their
  own training.
- **Treating KT as sales handoff.** KT is operational;
  the renewal conversation is a separate motion.
- **FDE "just this once" after exit.** Erodes the
  transfer; the back-stop tier is the right surface.
- **Treating lessons-learned as optional.** The field
  knowledge base (mod-111 ex-05) and the next pilot both
  depend on the retro.

## 6. References

- **NIST AI Risk Management Framework.** `GOVERN 2.*`,
  `GOVERN 4.*`, `MANAGE 2.*`, `MANAGE 4.*` anchor the KT
  plan as governance transfer.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Taxonomy
  for the residual-risk disclosure in §2.8 and the
  curriculum's security track.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Adversarial-pattern vocabulary used in
  the "what to watch for" section of Track 2.
  <https://atlas.mitre.org/>
- Companion exercises: exercise-01 (demos retire when
  customer can run them), exercise-02 (brief transfers
  to customer TPM), exercise-03 (review facilitation
  transfers), exercise-04 (resistance baseline becomes
  a pocket card), exercise-05 (decision log is the
  handoff manifest root).
- Companion modules: mod-104 (architecture in Track 1/2),
  mod-105/mod-107 (grounding + eval in Track 2), mod-108
  ex-01/ex-03/ex-04 (sensitivity, residency, DPA),
  mod-109 (rollout gates in operator curriculum),
  mod-110 ex-01/ex-03/ex-04/ex-05 (observability,
  SLOs, oncall, postmortems), mod-111 ex-01 (field
  signal), mod-111 ex-02/ex-05 (patterns and knowledge
  base continuity).

# exercise-03 — Canary, Shadow, and A/B Rollouts for LLM Features · Reference Solution

## 1. Solution overview

The deliverable has three parts:

1. A **rollout pattern catalog** — precise definitions of canary,
   shadow, and A/B for LLM features; when to pick each; what a
   deterministic microservice rollout does and does not transfer
   to generative output.
2. A **gated progression plan** — ring schedule with entry and exit
   criteria, metric gates, automatic rollback triggers, and
   blast-radius caps expressed in users, tenants, and regions.
3. A **worked example** — a rollout plan for a new contract-intake
   triage model version across the pilot archetypes U-01 / U-02 /
   U-03, including the change ticket, the Argo Rollouts / Flagger /
   Istio pattern used, and the rollback script the on-call runs.

Three principles separate a defensible LLM rollout from "we
pushed it to 10% and watched the dashboard":

1. **Progression is gated on evals, not on vibes.** Each ring has a
   pre-defined set of offline eval gates (from mod-107), online
   quality proxies, safety-regression counters, and cost / latency
   SLOs. Progression without a passing gate is a change-management
   violation, not a judgment call.
2. **Blast radius is capped before the push, not after.** Each
   ring has a hard cap on how many users, tenants, or regions can
   be affected, and an automatic rollback trigger wired to the
   smallest cap that will fire. "We'll watch and respond" is not a
   cap.
3. **Shadow traffic respects the data contract.** Running v2 on
   v1's real inputs is a data-processing activity under the same
   DPA that governs production. Shadow logs, PII handling, and
   retention are negotiated in exercise-04 of mod-108 and enforced
   here.

> This exercise is the **traffic-shaping half** of the rollout.
> The flag plumbing it depends on is exercise-02; the per-tenant
> version pinning it coexists with is exercise-04; the dashboards
> and SME training that see the rollout from the customer side are
> exercise-05. Observability instruments all of them (mod-110) and
> evals gate progression into them (mod-107).

<!-- pilot-signoff reminder: confirm at signoff which infra layer (model gateway vs. service mesh) the customer allows you to split traffic at; some regulated customers forbid mesh-level routing for AI-tagged traffic and require a gateway split with an audit log. -->

## 2. Worked answer and implementation

### 2.1 Pattern catalog

Three rollout patterns are in scope. They are not substitutes; a
mature rollout uses all three at different stages.

| Pattern | What it does | Good for (LLM) | Bad for (LLM) |
|---|---|---|---|
| **Canary** | New version serves a progressive percentage of real traffic (1% → 5% → 25% → 50% → 100%); old version serves the rest. | Any user-visible change where real behavior matters: prompt edits, retriever changes, new model versions, tool schema changes. | Changes with slow-to-observe quality signals that are not detectable at 1% volume (e.g., a monthly-report generator). |
| **Shadow / mirror** | New version runs on real production inputs, but its response is **discarded** (never shown to the user). Diff vs. prod computed offline. | High-risk, low-signal changes: new base model, new tool, retrieval index swap. Lets you catch regressions without user exposure. | Any workflow with side effects (tool calls that write, charge, email) — shadowing executes them twice unless side effects are suppressed. |
| **A/B** | Two (or more) variants concurrently serve users bucketed on a stable key; metrics compared with a pre-declared test plan. | Deliberate quality experiments: prompt A vs. prompt B, rerank on/off, HITL threshold change. | Rollouts that must be safe at 50% from day one (A/B at 50/50 is a rollout, not an experiment); features gated by regulation (you cannot A/B a safety control off). |

LLM-specific notes:

- **Canary ≠ progressive rollout alone.** For a classic stateless
  microservice, 1% CPU-level canary is enough. For an LLM feature,
  progression is **gated on a quality proxy**, not elapsed time.
  "24 hours at 5%" with no quality signal is a timer, not a gate.
- **Shadow is expensive.** Double inference doubles cost per
  shadowed call. Shadow at a **sampled** rate — typical
  practitioner ranges are a single-digit to low-double-digit
  percent of traffic, tuned against cost ceiling and signal
  needs — and sample with a stable hash so the same session
  shadows consistently.
- **A/B on generative output is high-variance.** A deterministic
  classifier's A/B might converge in hundreds of events. A
  generative output comparison's variance per sample is much
  larger; expect to need stratified sampling by task type and
  tenant, and to use eval-as-judge for throughput.

### 2.2 Which pattern, when

A simple decision tree, in order:

1. **Does the change have a side effect that can't be suppressed in
   shadow** (writes, external tool call, charge, email)?
   - Yes → **Canary only** (or A/B if it's an experiment).
   - No → consider Shadow for the lowest-risk first ring.
2. **Is the change a deliberate experiment where you want to compare
   two production behaviors**?
   - Yes → **A/B**, with a pre-registered plan, bucketing key, and
     stopping rules. Not a rollout.
   - No → **Canary** for progression.
3. **Is the change a new base model, a new retriever index, or a
   new tool that an attacker-shaped input might exploit**?
   - Yes → **Shadow first, then Canary.** Catch catastrophic
     regressions off-user before giving even 1% exposure.
4. **Is there a regulatory floor (safety control, HITL threshold,
   content policy) you're considering changing**?
   - Do **not** A/B a safety floor "off" to measure its value. If
     you must measure, use offline evals + a red-team set (mod-107).

### 2.3 Ring schedule and blast-radius caps

The canonical ring schedule for an LLM rollout in a regulated
customer environment:

```
Ring 0  — Internal dogfood (vendor employees)         0 real users
Ring 1  — Shadow on production traffic                0 user-visible, N% shadowed
Ring 2  — 1% canary, synthetic + opt-in internal      ≤ 1% traffic, 1 tenant, 1 region
Ring 3  — 5% canary, one pilot tenant                 ≤ 5% traffic, 1 tenant, 1 region
Ring 4  — 25% canary, pilot tenants                   ≤ 25%, pilot cohort only
Ring 5  — 50% canary, general availability cohort     ≤ 50%, GA cohort
Ring 6  — 100% + old version deprecated with window   100%, prior version on standby N days
```

Each ring has explicit **entry criteria**, **exit criteria**, a
**minimum soak time**, and a **hard blast-radius cap**:

| Ring | Entry (must be green) | Exit (to next ring) | Min soak | Blast-radius cap |
|---|---|---|---|---|
| 0 | Offline eval suite passes vs. prod baseline; no regressions on red-team set (mod-107); model-card and change ticket filed | Internal dogfood thumbs ≥ baseline; no P1/P2 feedback | 1 business day | Internal only |
| 1 | Ring 0 exit; shadow runner deployed; PII redaction confirmed | Shadow diff within tolerance (`token-overlap`, `task-outcome agree`, `tool-call parity`); cost of shadow within budget | Enough to cover all traffic shapes (at minimum one full business cycle) | 0 users; N% of inputs doubled |
| 2 | Ring 1 exit; feature flag wired to a stable bucket key (exercise-02); rollback runbook linked | Online quality proxy (thumbs-up rate, task-completion) ≥ baseline; no safety-counter spike; p95 latency within SLO | 1 business day | ≤ 1% of one tenant |
| 3 | Ring 2 exit; pilot customer notified via change-management (§2.8); HITL thresholds unchanged or justified | Same gates as Ring 2 at 5% volume; cost per task within budget | 2 business days | 1 tenant |
| 4 | Ring 3 exit; customer admin dashboard shows version and lets customer pin (exercise-04 + exercise-05) | Gates at 25% volume; no tenant-specific regressions | 2–3 business days | Pilot cohort |
| 5 | Ring 4 exit; GA cohort opt-out available | Gates at 50% volume | 2 business days | GA cohort |
| 6 | Ring 5 exit; prior version keep-alive window scheduled | N/A (fully rolled out) | N/A | All |

The cap **is the smallest trip wire**. If the "1 tenant" cap and
the "1% traffic" cap disagree, the smaller one wins and the flag
clamps.

### 2.4 Metric gates — what makes a ring "green"

Four gate families. Each must be measurable **before** progression,
not inferred after.

1. **Offline eval gates (from mod-107 exit-eval).** Deterministic
   test suite: task-level eval pass-rate, red-team hold-out
   pass-rate, groundedness pass-rate (for RAG), tool-use
   correctness. These gate Ring 0 and 1. A new version that
   regresses on red-team does not leave Ring 0.
2. **Online quality proxies.** These gate Rings 2–6:
   - Thumbs-up / thumbs-down rate per task type.
   - Task-completion rate (did the user accept the output, run
     the follow-up, mark resolved).
   - Human override / correction rate (for HITL workflows —
     mod-106).
   - Retrieval recall proxy: fraction of answers citing at least
     one retrieved document when the task is retrieval-shaped.
3. **Safety-regression counters.** Hard counters, not averages:
   - Tool-call denies (policy engine rejections).
   - Jailbreak detector hits (pattern + classifier).
   - PII emission in outputs (DLP scanner, post-generation).
   - Content-policy violation counter.
   - Human escalation rate above a threshold.
   Any spike vs. 7-day baseline **trips** the rollback trigger —
   it does not open a Jira.
4. **Cost and latency.**
   - p95 / p99 end-to-end latency.
   - Cost per task (prompt + completion tokens × unit price, plus
     tool-call cost).
   - Error budget burn-down, SLO-style (see §2.5).

Each metric has: baseline source, threshold (absolute or
relative), measurement window, and attribution (which flag /
version it's conditioned on). Record these in the change ticket
(§2.8) before the ring opens; recording them after the fact is
the "eyeballing it" anti-pattern.

### 2.5 Guardrails — error budget and automatic rollback

Treat the rollout as an SRE-style error budget consumer. The
error budget for the rollout window is the allowed degradation vs.
prior-version baseline. Concretely:

- **Budget**: for each gated metric, the maximum allowed negative
  delta over the soak window. The specific threshold expression
  (fixed delta, rolling σ band, EWMA, burn-rate over multiple
  windows, SPRT) is pilot-chosen; a defensible starting point
  for latency/error SLOs is multi-window multi-burn-rate
  alerting as described in the Google SRE Workbook
  (<https://sre.google/workbook/alerting-on-slos/>), adapted to
  the gated quality/safety metric.
- **Burn rate**: if the rolling delta exceeds the budget faster
  than linear (e.g., 25% of the budget consumed in the first 10%
  of the window), trip early.
- **Trip**: automatic flag flip back to prior version (exercise-02
  flag, with `fallback: v_prev`); on-call paged; incident ticket
  opened.
- **Trip conditions in practice**: safety-counter spike is a
  **hard trip** (no averaging); quality proxy regression is a
  **soft trip** at the burn-rate threshold; latency / cost
  regressions are soft trips. The policy is in the runbook.
- **Mean time to rollback (MTTR-R)**: documented target.
  Rollbacks that take longer than minutes mean the flag plumbing
  (exercise-02) is wrong, not the rollout plan.

The rollback itself is a flag change, not a redeploy. Rebuilding
an image to roll back is an anti-pattern.

### 2.6 Shadow traffic for LLMs — the PII- and side-effect-safe pattern

Shadow (also called mirror or dark launch) runs v2 on the same
inputs v1 sees, discards the v2 output, and compares. Done wrong,
it leaks PII to a different log scope, doubles tool-call side
effects, or produces a diff nobody reads.

Design:

- **Where to split**: at the model gateway (preferred for LLM
  features — one authoritative traffic cop, audit log, redaction
  pipeline). Service-mesh split at the HTTP layer (Istio
  `mirror`) works for the service in front of the gateway but
  must not bypass gateway-level redaction. See Istio traffic
  mirroring: <https://istio.io/latest/docs/tasks/traffic-management/mirroring/>.
- **Side-effect suppression**: any tool calls v2 emits in shadow
  must be marked and routed to a **no-op executor**. Writes
  simulated, external tools stubbed. Never execute v2's side
  effects on real customer state.
- **PII handling**: the shadow runner reuses the production
  prompt-redaction pipeline. Shadow output goes to a separate
  log scope with the **same retention and encryption** as
  production — not a dev bucket. If the DPA (mod-108
  exercise-04) prohibits storing raw prompts, shadow stores
  hashes and summary deltas only.
- **Diff mode**: three levels, strongest to weakest.
  1. **Diff on task outcome**: when the task has a verifiable
     outcome (did the extraction match ground truth? did the
     routing decision agree?), compare outcomes. This is the only
     diff mode where "equal" is unambiguous for generative
     output.
  2. **Diff on tool-call parity**: did v2 call the same tools in
     the same order with equivalent arguments? High signal for
     agentic workflows; cheap to compute.
  3. **Diff on tokens**: last resort. LLM outputs vary at the
     token level for identical inputs — token diff alone is
     noise. Use semantic equivalence (eval-as-judge rubric) on a
     **sampled** subset.
- **Sampling**: shadow rate is deliberate. Shadowing 100% of
  traffic doubles inference cost and risks doubling tool-use
  side effects even with stubs. Typical practitioner patterns
  sample shadow by stable hash; the specific rate is pilot-tuned
  against cost ceiling and signal needs. Published practitioner
  numbers vary and are mostly anecdotal — choose a rate from an
  explicit cost/signal trade and record it in the change ticket
  (§2.8) rather than quoting a canonical figure.
- **Eval-as-judge rubric for diff**: the sampled subset is scored
  by an LLM-as-judge against a pre-registered rubric (correctness,
  groundedness, safety). The judge model is pinned and its drift
  is itself monitored (mod-107).

### 2.7 A/B specifics for LLM outputs

A/B tests on LLM features look like classical experiments, but
the output distribution is much higher-variance than a click or a
revenue outcome. Design implications:

- **Bucketing on a stable key**. Bucket on a key that does not
  change mid-session (user id, tenant id, session id). Bucketing
  on request id puts the same user in both arms and contaminates
  the comparison.
- **Pre-register the plan**. Metrics, direction of effect,
  stopping rule, and minimum detectable effect **before** traffic
  starts. Post-hoc metric fishing on generative output is noise.
  Kohavi, Tang & Xu, *Trustworthy Online Controlled Experiments*
  (Cambridge, 2020), treats α = 0.05 and power = 0.80 as
  industry-standard starting points; the MDE is always
  domain- and pilot-dependent and must be set from a practical-
  significance argument, not copied.
- **Stratified sampling**. Variance is not homogeneous across
  task types. Stratify by task type (contract-intake, triage,
  escalation), tenant tier, and locale. Report per-stratum
  effects, not only the overall.
- **Eval-as-judge replaces human raters at scale**. Human labels
  are the gold standard but do not scale to the rate an A/B
  produces. Use a pinned eval-judge model with a published rubric
  for the per-sample score; use a small human-labeled sample to
  periodically **validate the judge** (judge-vs-human agreement).
  Report judge drift alongside result. The judge is a dependency
  of the experiment, not an invisible helper.
- **Never A/B a safety floor "off"**. If you want to measure the
  cost of a safety control, measure its effect in offline eval
  with a red-team corpus (mod-107), not by exposing users.
- **Interaction with per-tenant pinning**. Some tenants pin a
  specific version (exercise-04). Those tenants are **not** in
  the A/B. Report A/B eligible population and exclusion counts.

### 2.8 Change ticket template

Every ring progression is a change-management event. A minimal
template, filed before the ring opens:

```
Change ID:            CHG-YYYY-NNNN
Title:                Roll out model v2 for contract-intake triage
Owner (FDE):          <name>
Approver (eng):       <name>
Approver (customer):  <name> (ring ≥ 3)
Linked artifacts:
  - Model card: evidence-packet/06-ai-appendix/model-cards/v2.md
  - Eval report: mod-107 exit-eval run <id>
  - Flag: launchdarkly://flags/triage-model-version (exercise-02)
  - Dashboards: <mod-110 observability link>
Ring plan:
  - Ring 1 shadow: <dates>, N% shadow rate
  - Ring 2 1%:     <dates>
  - Ring 3 5%:     <dates> (pilot tenant X notified <date>)
  - ...
Gates (per ring; same table as §2.4):
  - Eval pass threshold:         ...
  - Online quality proxy:        ...
  - Safety counters:             ...
  - Latency SLO:                 ...
  - Cost per task ceiling:       ...
Rollback triggers:
  - Hard: safety-counter spike   → immediate flag flip to v1
  - Soft: quality burn rate      → flip + incident
  - Soft: latency or cost        → flip + incident
Rollback mechanism:              flag flip; MTTR-R target <minutes>
Communication:
  - Customer notice:             <link> (ring ≥ 3)
  - Internal #release channel:   per ring
Backout window:                  N days prior version warm
```

The ticket is the audit evidence the customer's change-management
reviewer (mod-108 exercise-01 CC8) consumes. The same ticket is
linked from the per-tenant pin record (exercise-04) and the admin
dashboard (exercise-05).

### 2.9 Worked example — triage model v2 rollout across U-01 / U-02 / U-03

**Change**: replace model v1 with v2 for the contract-intake
triage workflow. Base model upgraded; retriever unchanged; tool
schemas unchanged.

**U-01 (Archetype A, mid-sized regulated US customer)**:

- Ring 0 (internal): eval suite passes; red-team hold-out passes.
- Ring 1 (shadow): shadow at a sampled rate; diff on task outcome
  (triage routing decision) and diff on tool-call parity. PII
  redaction reused from production; shadow logs pinned to the
  same retention as prod. Exit when disagreement rate on routing
  is within pre-registered tolerance.
- Ring 2 (1%): bucketing on `tenant_id × user_id`. Gates: thumbs,
  routing-override rate (HITL — mod-106), safety counters.
- Ring 3 (5%) — first customer-visible: notify U-01 admin via
  change-management the business day prior; link the change
  ticket and the dashboard.
- Rings 4–6: progress on exit criteria; keep v1 warm for the
  backout window.

**U-02 (Archetype B, EU-residency customer)**:

- Same ring plan **plus** two constraints. (1) Shadow traffic is
  evaluated and stored **in-region**; cross-region eval is a DPA
  violation. (2) Sub-processor list (mod-108 exercise-01) must
  already name v2's provider if it differs; if it does, that is a
  contract gate before Ring 1, not a release gate.

**U-03 (Archetype C, air-gapped customer)**:

- No shadow or canary on customer infra from the vendor side; the
  customer controls their own rollout. The vendor ships v2 as a
  signed artifact (mod-108 exercise-05 supply-chain) with the
  eval report and model card. The vendor's responsibility is
  shipping the artifact and the recommended ring plan; the
  customer's responsibility is executing it. The RASCI from
  mod-108 exercise-01 §2.5 governs.

### 2.10 Infrastructure patterns — gateway vs. mesh splits

Two layers to split traffic at. They are not equivalent for LLM
features.

- **Model-gateway split** (preferred for LLM routing). A single
  gateway in front of all model providers owns: percentage split,
  bucketing key, per-tenant pin override (exercise-04), prompt
  redaction, response logging, cost accounting. One place to
  audit; one place to roll back. The gateway is where
  `model_version` is a flag (exercise-02) rather than a
  deployment.
- **Service-mesh split** (Istio, Linkerd). Useful for splitting
  the service in front of the gateway (e.g., a new retriever
  implementation). Must **not** be used to bypass the gateway's
  redaction or logging. Istio supports both canary (weighted
  routing: <https://istio.io/latest/docs/tasks/traffic-management/traffic-shifting/>)
  and shadow (mirroring: <https://istio.io/latest/docs/tasks/traffic-management/mirroring/>).
- **Progressive delivery controllers** on Kubernetes:
  - **Argo Rollouts** <https://argoproj.github.io/argo-rollouts/>
    — canary / blue-green with analysis runs that query a metrics
    provider and promote/abort automatically. The analysis run is
    where the quality-gate query lives.
  - **Flagger** <https://docs.flagger.app/> — similar progressive
    delivery, works with Istio / Linkerd / NGINX / Gateway API.
  Either is fine; neither understands LLM metrics natively — they
  understand **the Prometheus / OpenTelemetry metrics you emit**
  (mod-110). The LLM-specific gates land in those metrics or in a
  custom analysis-run webhook.
- **OpenTelemetry** <https://opentelemetry.io/docs/> is the
  wire-format for the traces and metrics that power the gates.
  Tag every span with `model_version`, `flag_variation`, and
  `ring` so the dashboards attribute correctly.

### 2.11 Integration with the rest of mod-109 and companion modules

- **exercise-01 (deployment mode)** — the rollout pattern is
  constrained by the deployment mode. Air-gapped customers (U-03)
  cannot receive a vendor-driven canary.
- **exercise-02 (feature flags)** — the flag plumbing. Every
  ring, cap, rollback trigger, and A/B bucket is a flag.
- **exercise-04 (per-tenant versioning and replay)** — a tenant
  can pin a version. Pinned tenants are excluded from the rollout
  denominator; the rollout plan must name the exclusion.
- **exercise-05 (customer admin dashboards and SME training)** —
  the customer sees the active version, can pin, and reads the
  rollout history. The SME training explains the ring plan so the
  customer is not surprised by "the answer is different today."
- **mod-107 (evals)** — the exit-eval report is the gate into
  Ring 1. The eval judge used for A/B diff mode is a pinned
  version with its own drift monitor.
- **mod-108 exercise-01 (security questionnaire)** — change
  tickets are CC8 evidence. The shadow traffic plan is referenced
  in the AI appendix.
- **mod-108 exercise-04 (data contract)** — shadow logs, A/B
  logs, and rollout telemetry are data-processing activities
  under the same DPA.
- **mod-110 (observability and on-call)** — the dashboards and
  alerts that drive the gates and the rollback trigger. If
  mod-110 is empty, there is no rollout.

## 3. Validation steps

Before the rollout plan is customer-ready:

1. **Every ring has entry criteria and exit criteria written down.**
   A ring whose exit is "it looks good" is not a ring.
2. **Each gate has a measurable threshold and a data source.**
   "Quality is OK" is not a gate; "thumbs-down rate within 2σ of
   7-day baseline from the Prometheus series `llm_feedback_total`"
   is a gate.
3. **Automatic rollback trigger exists and has been tested.** A
   staging flip from v2 → v1 in under the MTTR-R target, with the
   on-call paged, before Ring 2 opens.
4. **Blast-radius cap is the smallest of user-percent, tenant, and
   region.** The flag clamps to the smallest cap; a code read
   confirms this.
5. **Shadow runner suppresses side effects.** A manual test
   confirms v2's tool calls in shadow route to the no-op executor
   and do not hit customer systems.
6. **Shadow logs respect the DPA.** The retention, region, and
   redaction of shadow logs matches production; a `grep` of
   shadow-log storage confirms no raw prompts where the contract
   prohibits them.
7. **A/B plan is pre-registered.** Metrics, direction, bucketing
   key, stratification, stopping rule written down before
   traffic; pinned tenants excluded from the denominator.
8. **Eval-as-judge drift monitor is live.** The judge used for
   shadow diff and A/B scoring has a pinned version and a human-
   agreement sample.
9. **Change ticket filed and linked.** Ticket includes the eval
   report, model card, flag ID, dashboards, and rollback
   mechanism.
10. **Customer notification path works.** For rings that touch
    customer-visible traffic, a recent dry-run notification
    confirms the channel (not "we'll figure it out at the time").
11. **Per-tenant pins are honored during the rollout.** A pinned
    tenant (exercise-04) receives their pinned version, not the
    current ring's variant; a smoke test proves it.
12. **Prior version keep-alive is scheduled.** The backout window
    is on the calendar, not implicit.

## 4. Rubric / review checklist

Score 0–2 per dimension. 12/16 passes before the rollout opens
Ring 1.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Pattern selection rationale | Picks one pattern by habit | Picks pattern but no rationale | Decision tree applied; rationale recorded |
| Metric gates named + measurable | Narrative only | Named but no threshold or source | Threshold, source, and attribution per gate |
| Blast-radius controls | None | User-% only | Users + tenants + regions, smallest wins |
| PII-safe shadow | Shadow leaks raw prompts | Redaction present but retention differs | DPA-equivalent retention, region, redaction |
| Eval-gated progression | Time-based progression | Eval mentioned but not required | mod-107 exit-eval is hard gate into Ring 1 |
| Automatic rollback | Manual only | Partial auto for some signals | Auto trip on hard signals; tested MTTR-R |
| A/B statistical rigor | Metric fishing post-hoc | Pre-registered metric, no stratification | Pre-registered plan, stratified, judge-drift monitored, honest limits |
| Customer communication | Silent change | Ad-hoc notice | Change ticket + scheduled notice + rollback runbook link |

## 5. Common mistakes

- **Progressing on a timer, not an eval.** "24 hours at 5% and
  then bump" with no quality signal is a timer. The timer is a
  floor, not a gate.
- **Eyeballing the canary dashboard.** Human judgment on a
  dashboard is not a gate; the burn-rate expression is. "Looks
  good to me" is not auditable.
- **Shadow that leaks PII into a dev log bucket.** Different
  retention, different region, different encryption scope — a
  DPA violation disguised as an engineering shortcut.
- **Shadow that double-fires side effects.** Forgetting to route
  tool calls in shadow to a no-op executor duplicates writes,
  sends real emails, charges real cards. The first time, it is
  always "we didn't realize those were idempotent through v1."
- **A/B with request-id bucketing.** Puts the same user in both
  arms, contaminates variance, and makes the test uninterpretable.
- **A/B of a safety floor "off" to measure its value.** Measure
  in offline eval against a red-team corpus (mod-107). Do not
  expose users to a known-worse safety posture.
- **Progressing on latency alone.** Latency is a **floor**, not a
  **ceiling**. A faster v2 that is less correct is not an
  improvement.
- **Rollback by redeploy.** Rollback must be a flag flip. If it
  requires a new image, the plumbing from exercise-02 is wrong.
- **Forgetting evaluator-as-LLM drift.** The judge model's
  version is a dependency of the experiment. A new judge build
  can move the measured delta without any change to the system
  under test.
- **Running A/B with pinned tenants silently in the denominator.**
  Pinned tenants receive a fixed version regardless of ring; they
  must be excluded from the comparison.
- **One global error budget for all metrics.** Safety-counter
  spikes are not budget line items; they are hard trips. Mixing
  them into a shared budget delays the trip.
- **"Shadow tells us everything" — using shadow to skip canary.**
  Shadow does not test user-visible behavior (acceptance,
  override rate, task completion). Skipping canary because
  shadow passed misses the whole class of regressions users
  surface.

## 6. References

- **NIST AI Risk Management Framework.** Govern / Map / Measure /
  Manage functions that the metric-gate families map to; the
  rollout is a Measure + Manage activity.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **NIST AI 600-1 — Generative AI Profile.** GenAI-specific risks
  that the safety-regression counters target (confabulation,
  CBRN-relevant output, harmful content, data leakage).
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- **OWASP Machine Learning Security Top 10.** Categories to
  consider in red-team hold-outs that gate Ring 0 → Ring 1.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Adversary techniques to represent in the
  red-team corpus used as a hard eval gate.
  <https://atlas.mitre.org/>
- **Argo Rollouts.** Progressive delivery controller for
  Kubernetes with analysis runs for automated promote/abort.
  <https://argoproj.github.io/argo-rollouts/>
- **Flagger.** Progressive delivery operator that integrates with
  Istio / Linkerd / NGINX / Gateway API.
  <https://docs.flagger.app/>
- **Istio — traffic shifting (canary).** Weighted virtual-service
  routing for progressive rollouts.
  <https://istio.io/latest/docs/tasks/traffic-management/traffic-shifting/>
- **Istio — traffic mirroring (shadow).** Mirror live traffic to
  a shadow destination without affecting the response path.
  <https://istio.io/latest/docs/tasks/traffic-management/mirroring/>
- **Kubernetes — Deployment strategies.** Canonical rolling
  update and recreate strategies; progressive delivery builds on
  these.
  <https://kubernetes.io/docs/concepts/workloads/controllers/deployment/>
- **OpenTelemetry documentation.** Wire format for the traces
  and metrics that feed the gates; tag spans with
  `model_version`, `flag_variation`, and `ring`.
  <https://opentelemetry.io/docs/>
- Companion exercises in mod-109: exercise-01 (deployment mode —
  SaaS / VPC / on-prem / air-gapped), exercise-02 (feature flag
  strategy with LaunchDarkly / Statsig / Unleash), exercise-04
  (per-tenant versioning and replay workflow), exercise-05
  (customer admin dashboards and SME training).
- Companion modules: mod-106 (agentic workflows, HITL thresholds
  the rollout must respect); mod-107 (eval-gated CI/CD, the
  exit-eval that gates Ring 1); mod-108 exercise-01
  (security questionnaire / CC8 change-management evidence);
  mod-108 exercise-04 (data contract that shadow and A/B logs
  live under); mod-110 (observability and on-call that power
  gates, dashboards, and the rollback trigger).
- **VeriSwarm rollout playbook** (practitioner implementation
  example of a gateway-level canary + shadow pattern):
  <https://veriswarm.ai>.

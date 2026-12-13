# exercise-03 — Author LLM SLOs Tied to Business KPIs · Reference Solution

## 1. Solution overview

The deliverable is a **signed SLO document** for the pilot: a small
set of Service Level Indicators and Objectives, each tied to a
business KPI the customer already tracks, each with an error
budget, a measurement window, a burn-rate alerting policy, and a
named owner on both sides. The SLOs run against the exercise-01 /
exercise-02 telemetry; no new instrumentation should be invented
here.

Three principles separate a defensible SLO doc from "we picked
p95=5s":

1. **An SLO is a promise, not a target.** The customer and vendor
   both sign it; breaching it has consequences (an error budget
   policy that halts feature rollout, a credit, or a conversation
   escalation). A number without consequences is a target.
2. **Every SLI points at a KPI.** Latency, error rate, and token
   usage are means. The customer's ends are deflection rate,
   time-to-resolve, cost per outcome, compliance posture. The
   SLO doc makes the chain explicit: *user-visible event → SLI
   → SLO → KPI*.
3. **For LLMs, quality is an SLI.** p95 latency and 5xx rate are
   necessary but insufficient. Groundedness, safety, hallucination
   rate, and HITL approval rate belong on the SLI list even when
   they are harder to measure. Measurement rigor (sampling,
   judge audits) is cited inline.

> This exercise builds on exercise-01 (the vocabulary the SLIs
> read) and exercise-02 (the backends that compute them). It is a
> *design* exercise whose artifacts are: an SLO document, an
> error-budget policy, and burn-rate alert rules. The runtime
> consumers are exercise-04 (oncall, who gets paged when the
> budget burns) and exercise-05 (postmortem, where breach
> analysis lives).

Primary references (official):

- **Google SRE Book** — "Service Level Objectives" and
  "Alerting on SLOs," the source definitions of SLI/SLO/SLA,
  error budgets, and multi-window multi-burn-rate alerting.
  <https://sre.google/sre-book/service-level-objectives/> ·
  <https://sre.google/workbook/alerting-on-slos/>
- **NIST AI RMF — Measure function.** Anchors why monitored
  quality metrics (not only availability) belong on the SLI
  list, and that measurement uncertainty must be stated.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OpenTelemetry Semantic Conventions — GenAI.** The attribute
  / metric namespace the SLIs read.
  <https://opentelemetry.io/docs/specs/semconv/gen-ai/>

<!-- pilot-signoff reminder: confirm the current KPI definitions, measurement cadence, and attribution source of truth with the customer business owner at pilot signoff. The numeric SLOs in §2 are worked examples for Archetype B (pilot U-02); they are not defaults. -->

## 2. Worked SLO document and implementation

### 2.1 Pilot and KPI context

Worked for pilot **U-02** (contract-intake copilot in an EU
services firm). The customer's quarterly KPIs that the pilot is
scoped against:

- **K1 — Contract intake cycle time.** Business target: reduce
  median by 25%. Measured by the customer's ticketing system;
  attributed to the pilot when the ticket carries
  `assisted-by-copilot=true`.
- **K2 — Legal review rework rate.** Business target: <6% of
  contracts return from legal with "AI-summary-wrong" tagged.
  Measured by legal's rework workflow.
- **K3 — Cost per processed contract.** Business target: hold
  under €0.90 blended. Vendor commits a per-tenant monthly
  budget and reports actual.
- **K4 — Compliance posture.** No material finding from the
  customer's internal audit of the pilot's output in a quarter.

These four KPIs anchor the SLIs below. An SLI that does not
plausibly move one of K1–K4 does not belong in the doc.

### 2.2 SLI catalogue — the user-visible events

Each SLI must be: (a) a ratio of good events over valid events,
(b) computable from exercise-01 / exercise-02 telemetry, (c)
visible to the user (not an internal gauge).

| SLI | Good event | Valid event | Measured from | KPI tie |
|---|---|---|---|---|
| **S1 Availability** | HTTP 2xx on `/chat` | Any HTTP response on `/chat` | OTel `server.*` metrics | K1 (cycle time) |
| **S2 Latency** | `gen_ai.client.operation.duration` ≤ 6 s end-to-end | Any completed request | OTel GenAI histogram | K1 |
| **S3 Freshness / retriever recall** | `app.retriever.recall_at_k ≥ 0.80` on the eval sentinel set | Each sentinel run | Eval pipeline (mod-107) | K2 (rework) |
| **S4 Groundedness** | Grounded judge verdict = PASS on a sampled trace | Sampled production trace | mod-107 LLM-as-judge w/ human audit | K2 |
| **S5 Policy adherence** | No prompt-injection / exfil / content-filter trigger per request | Any request | `gen_ai.response.finish_reasons`, guardrail counters | K4 |
| **S6 Cost per outcome** | `app.cost.usd` per closed ticket ≤ €0.90 | Any closed ticket | Metric × ticket join | K3 |
| **S7 HITL approval rate on tier-3 steps** | Reviewer approves without edit | Any HITL event on tier-3 step (mod-106 ex-03) | `app.hitl.decision` counter | K2, K4 |

### 2.3 SLOs — the committed objectives

Format per row: `SLI | objective | window | error budget | owner`.

| SLI | Objective | Window | Error budget | Vendor owner | Customer owner |
|---|---|---|---|---|---|
| S1 Availability | 99.5% | 28-day rolling | ~3h 30m downtime equivalent | SRE lead | IT ops |
| S2 Latency | 95% of requests ≤ 6 s | 28-day rolling | 5% over threshold | SRE lead | IT ops |
| S3 Freshness | 95% of weekly sentinel runs ≥ 0.80 recall@5 | 28-day rolling | 1 missed week | Eval lead | KM owner |
| S4 Groundedness | 90% of audited traces grounded | 28-day rolling, ≥200 samples | 10% ungrounded | FDE | Legal reviewer |
| S5 Policy adherence | ≤1 policy incident per 10k requests | 28-day rolling | 1 incident / 10k | Security | Security |
| S6 Cost per outcome | 95% of weekly periods ≤ €0.90 | 13-week rolling | 1 week allowed over | FDE | Procurement |
| S7 HITL approval | ≥85% approve-without-edit on tier-3 | 28-day rolling, ≥100 events | 15% rejected | FDE | Legal reviewer |

Rationale for the numeric choices (what the audit asks):

- **99.5% availability**, not 99.9%: the pilot runs business-hours
  (10h/day), so 99.9% over a 28-day window buys ~17 minutes of
  downtime — below provider base error. 99.5% matches the
  measurable envelope without being dishonest.
- **6-second p95 latency**: the user-perceived budget for the
  intake workflow is ~10 s; the LLM portion carries 6 s and the
  surrounding integration carries 4 s.
- **Groundedness 90%**: the human-audited judge from mod-107
  cannot credibly claim >95% precision, so 90% is the honest
  upper bound for a committed SLO. Higher numbers need an audit
  frame.
- **Cost per outcome weekly, not daily**: daily variance is
  dominated by small numerators. Weekly is the right unit for a
  cost SLO.

### 2.4 Error budget policy

The error budget is the gap between the objective and 100%. When
the budget burns past a threshold, the policy triggers:

| Burn | Consequence |
|---|---|
| <25% of monthly budget | Business as usual. |
| 25–50% | FDE opens a tracking ticket; include in weekly review. |
| 50–75% | Pause non-critical model-version / prompt changes (freeze); require a written reason to deploy. |
| 75–100% | Halt feature rollouts; prioritize reliability work; customer informed. |
| 100%+ (over budget) | Rollout halt stays; joint retro; customer executive escalation path open; renegotiate the SLO if repeated. |

Three operational notes:

1. **The freeze is enforced by the CI/CD gate** (mod-109),
   reading the burn metric. A policy without a gate is a letter.
2. **"Non-critical" is defined up front** — prompt template
   changes, new tool wiring, model-version rolls are non-critical.
   Security hotfixes and evaluator fixes are always allowed.
3. **Reset cadence.** The budget resets on the measurement window
   boundary; it does not reset on apology.

### 2.5 Alerting — multi-window, multi-burn-rate

Follow Google SRE's recommended multi-window multi-burn-rate
scheme: alert on **current fast burn** AND **medium-term burn**
to catch both outages and slow brownouts, while keeping false
positives low.

Per SLI, a page fires when:

- **Fast**: in the last 1 h the burn rate exceeds 14.4× and in
  the last 5 min it also exceeds 14.4×.
- **Slow**: in the last 6 h the burn rate exceeds 6× and in the
  last 30 min it also exceeds 6×.

(14.4 and 6 are the canonical values for a 1-hour-depletion and
5%-of-window alert against a 99% SLO; Google's Alerting on SLOs
chapter has the derivation. Recompute for other target levels.)

Worked example — availability SLO (99.5%):

```
# PromQL-style, pseudo:
# fast
(
  sum(rate(http_requests_total{job="orchestrator",status=~"5.."}[5m]))
/ sum(rate(http_requests_total{job="orchestrator"}[5m]))
) > (14.4 * 0.005)
AND
(
  sum(rate(http_requests_total{job="orchestrator",status=~"5.."}[1h]))
/ sum(rate(http_requests_total{job="orchestrator"}[1h]))
) > (14.4 * 0.005)
```

Page target: product oncall (exercise-04 rota).

For the **quality** SLIs (S3, S4, S7) which are sampled, the
alerting is derived from a **sliding window over the latest N
audited traces** — not from a sliding rate over raw traffic.

### 2.6 Composite and portfolio SLOs

LLM pilots almost always need **composite SLIs** because business
value needs latency AND correctness AND safety simultaneously.
Do not multiply SLOs together as if independent. Instead:

- Name an explicit **pilot health score** derived from S1, S2,
  S4, S5 with weights the customer agrees to. Use it in weekly
  reviews, not in paging.
- Keep the component SLOs as the paging contract; the composite
  is for narrative.

### 2.7 Measurement rigor

Because quality SLIs depend on judges / samples:

- **Sample size.** S4 (groundedness) requires ≥200 audited traces
  per 28-day window; <200 = "no verdict this window" and the
  prior window's number carries over with a flag.
- **Judge audit.** An LLM-as-judge used for S4 must have its
  precision/recall against human labels re-measured each
  quarter; if either falls below the threshold (from mod-107
  exercise-04), the SLI reverts to human-only audit until fixed.
- **Attribution.** K1/K2/K3 attribution is the customer's
  responsibility; the SLO doc names the attribution field
  (`assisted-by-copilot=true`) and the system that sets it
  (customer ticketing).

### 2.8 Document template

The actual delivered doc has five sections:

1. **Scope** — pilot id, systems in scope, out of scope,
   business owner(s), vendor owner(s).
2. **KPIs** — K1…Kn with definitions, source systems, owners.
3. **SLIs and SLOs** — tables from §2.2 and §2.3.
4. **Error budget policy** — §2.4.
5. **Operating rhythm** — weekly reliability review, monthly
   KPI review, quarterly SLO revisit.

The doc is signed by: vendor product owner, vendor SRE lead,
customer business owner, customer IT operations owner. A copy
lives in the mod-108 exercise-01 evidence packet under
`07-shared-responsibility/` and is referenced by the mod-109
rollout policy.

### 2.9 Example SLI definitions in PromQL

```promql
# S1 availability (good / valid).
sum(rate(http_requests_total{service="orchestrator",status!~"5.."}[28d]))
/ sum(rate(http_requests_total{service="orchestrator"}[28d]))

# S2 latency SLO: fraction of requests under 6 s.
sum(rate(gen_ai_client_operation_duration_bucket{le="6"}[28d]))
/ sum(rate(gen_ai_client_operation_duration_count[28d]))

# S5 policy adherence (events per 10k requests).
10000
* sum(increase(app_guardrail_decision_total{decision="block"}[28d]))
/ sum(increase(http_requests_total{service="orchestrator"}[28d]))

# S6 cost per outcome.
sum(increase(app_cost_usd_total{tenant="u02"}[7d]))
/ sum(increase(app_tickets_closed_total{tenant="u02"}[7d]))
```

These queries are the SLO contract's executable form.
They live in VCS alongside the alert rules.

## 3. Validation steps

Before the SLO document is signed:

1. **Every SLI reads from exercise-01 attributes.** No SLI
   depends on a vendor-proprietary metric that cannot be
   migrated.
2. **Every SLO has a measurement query.** PromQL (or equivalent)
   is checked in; a reviewer can run it and reproduce the
   number.
3. **Every SLO has an owner on both sides.** No "TBD."
4. **Error budget policy ties to the CI/CD gate.** Demonstrate a
   freeze is triggered when the simulated budget is at 75%.
5. **Alert rules exist and were drilled.** A fault-injection
   drill produced the page at the expected burn rate.
6. **Judge precision check exists** (for S4 / S7). The quarterly
   audit entry and date are on file.
7. **KPI attribution is present.** The field and source system
   are named; the customer's business owner confirms access.
8. **The 90-day composite-health score runs.** Weekly review
   reads the score without manual stitching.
9. **The SLO revisit is calendared.** Quarterly review on the
   calendar on both sides; owner assigned.
10. **Signed version exists.** Not "draft"; signed and dated.

## 4. Rubric / review checklist

Score 0–2 per dimension; 22/30 passes before customer sign-off.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Every SLI maps to a KPI | None mapped | Some mapped | All mapped, verified with business owner |
| SLI is good/valid ratio | Narrative only | Partial | All as ratios, implementable |
| Quality SLIs present (S3–S7) | Only S1–S2 | One quality SLI | Groundedness + policy + HITL |
| SLO is measurable from exercise-01 telemetry | Requires new work | Mostly | Fully, checked-in queries |
| Error budget policy exists | None | Narrative | Policy with gates and actions |
| Multi-window multi-burn-rate alerting | Static threshold | One window | Two windows (fast + slow) per SLI |
| Composite-health score | None | Ad hoc | Weighted + agreed |
| Sample size and judge precision discipline | None | Noted | Audit cadence + fallback plan |
| KPI attribution source named | Not named | Named | Named + customer confirms access |
| Owners signed on both sides | Missing | One side | Both sides, named roles |
| Window and reset rules explicit | Ambiguous | Monthly only | Multi-horizon (daily/weekly/28d/13w) |
| Freeze policy wired to CI/CD | Written only | Manual | Automated via burn metric |
| Revisit cadence | None | Verbal | Calendared + owned |
| Doc stored in evidence packet | No | Linked | Linked and version-pinned |
| Numeric choices justified | Unchallenged | Some rationale | Each tied to measurement envelope |

## 5. Common mistakes

- **p95 latency as the only SLI.** Correct for a CRUD API,
  insufficient for a model-produced product. Add quality.
- **Over-ambitious SLOs with no measurement power.** "99.99% on
  groundedness, sampled n=20 per week" is theatre.
- **No error budget policy.** The SLO is then a target; nothing
  changes when it breaches.
- **Mapping SLIs to vendor-proprietary metrics.** Lock-in by
  accident; fails when the backend is swapped.
- **Composite health that pages.** Composites smear signals;
  page on components.
- **SLOs with one owner (the vendor).** The customer is the
  consumer; they must own corresponding KPIs and acceptance.
- **Fixed-threshold alerts.** They page constantly when traffic
  is low (false), and stay quiet when traffic is high and bad
  (false). Burn rate with two windows is the fix.
- **Skipping judge drift.** The LLM judge was 92% precise in
  June and 71% in September; the SLI slid with it unnoticed.
- **Cost SLO without an outcome denominator.** "Cost under X per
  day" encourages gaming. "Cost under X per closed ticket"
  does not.
- **Writing the SLO before the KPI.** The KPI is the North Star;
  derive the SLI from it, not the other way.

## 6. References

- **Google SRE Book — Service Level Objectives.** Source
  definitions of SLI/SLO/SLA, error budget, and the
  good-events-over-valid-events form.
  <https://sre.google/sre-book/service-level-objectives/>
- **Google SRE Workbook — Alerting on SLOs.** Source of the
  multi-window multi-burn-rate alerting scheme and derivation
  of the 14.4 / 6 thresholds used in §2.5.
  <https://sre.google/workbook/alerting-on-slos/>
- **NIST AI Risk Management Framework — Measure function.**
  Anchors quality SLIs as part of a defensible measurement
  regime and requires measurement uncertainty to be stated.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OpenTelemetry Semantic Conventions — Generative AI.** The
  metric and attribute namespace the SLIs read.
  <https://opentelemetry.io/docs/specs/semconv/gen-ai/>
- **OWASP Machine Learning Security Top 10.** Category labels
  that classify S5 policy-adherence events.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Threat techniques that feed S5 incident
  taxonomy.
  <https://atlas.mitre.org/>
- Companion exercises: exercise-01 (instrumentation that feeds
  the SLIs), exercise-02 (backends that compute them),
  exercise-04 (oncall who gets paged on burn), exercise-05
  (postmortem analysis of breach).
- Companion modules: mod-107 (eval harness and judge audit that
  back S3 / S4); mod-106 exercise-03 (HITL tiers that define
  S7's denominator); mod-108 exercise-01 (evidence packet the
  SLO doc lives inside); mod-109 (CI/CD rollout gate the error
  budget policy triggers).

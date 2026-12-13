# exercise-02 — Deploy LLM Observability at the Customer's Compliance Posture · Reference Solution

## 1. Solution overview

The deliverable is a **customer-shaped observability deployment**:
the same instrumentation layer from exercise-01, but routed,
redacted, retained, and accessed in a way that matches the pilot's
compliance posture. The same telemetry vocabulary; three (often
four) different physical shapes.

Three principles separate "we turned on Datadog" from an
observability deployment that survives a security review:

1. **Compliance posture is an input, not an afterthought.** The
   data-residency, sub-processor, retention, and access-review
   requirements determine where the collector lives, who stores
   the data, and how long it is kept — not the backend's default.
2. **Telemetry is regulated data.** Prompts can contain PHI;
   retrieval doc ids can leak customer schema; vendor response
   ids can be used to subpoena a provider. Treat telemetry as
   in-scope for the pilot's data classification policy
   (mod-108 exercise-01 `02-policies/data-classification-handling-policy.md`).
3. **One vocabulary, many destinations.** The OTel semconv is
   the contract (exercise-01 §2). What varies is *where* spans
   and metrics go, *who* can read them, and *how long* they
   persist.

> This exercise builds on exercise-01's instrumentation and feeds
> exercise-03 (SLOs on this telemetry), exercise-04 (oncall triage
> from this backend), and mod-108 exercise-04 (data contract that
> covers the telemetry plane). It does not re-specify the
> attributes; it specifies the *deployment*.

Primary references (official):

- **OpenTelemetry Collector** — the deployment component that
  does routing, redaction, sampling, and multi-destination fanout.
  <https://opentelemetry.io/docs/collector/>
- **NIST AI RMF** — the Govern function (data, third-party,
  disclosure) and Measure function (continuous monitoring) anchor
  the posture choices.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **MITRE ATLAS** — threat techniques whose detection patterns
  must land in the telemetry plane.
  <https://atlas.mitre.org/>
- **OWASP Machine Learning Security Top 10** — categories used
  for alert routing and dashboards.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

<!-- pilot-signoff reminder: confirm at pilot signoff: (a) the customer's current data-residency scope (regions in and out), (b) the current list of approved sub-processors for telemetry backends, (c) the retention clocks required by their regulators, (d) whether the OTel Collector version in use supports every processor cited below in its stable channel. The archetype mapping below is a template, not a prediction. -->

## 2. Worked deployment and implementation

### 2.1 Pilot archetypes — the three postures to design for

Reuse the archetypes used across the curriculum so the deployment
work is grounded:

- **Archetype A — Hosted SaaS, light regulation (pilot U-01).**
  SOC 2 Type II required. No PHI. Mid-latency tolerance for
  telemetry (seconds). US multi-region OK. Prompts/completions
  may be captured with masking.
- **Archetype B — Hosted SaaS, heavier regulation (pilot U-02).**
  GDPR + customer-mandated EU residency. Data subject rights
  apply. Sub-processors require named approval. Prompts/completions
  are captured only when the tenant policy permits; redaction
  policy version pinned.
- **Archetype C — Air-gapped or VPC-only (pilot U-03).** No egress
  to a SaaS telemetry vendor. Customer-owned backends. Vendor
  (us) sees telemetry only via the customer's agreed-upon secure
  channel, or not at all.

The rest of §2 is written from Archetype B's point of view,
because it is the posture most pilots land on; §2.8 enumerates
what changes for A and C.

### 2.2 Deployment reference diagram (Archetype B)

```
   ┌──────────────────────────── customer VPC (eu-west-1) ──────────────────────────┐
   │                                                                                │
   │  pod: orchestrator  ──►  pod: otel-collector (gateway tier)                    │
   │     (SDK, §2 ex-01)         │                                                  │
   │                             ├── redact → tail-sample → tenant-route            │
   │                             │                                                  │
   │                             ├── traces  ──► Tempo (customer-owned, EU)         │
   │                             ├── metrics ──► Prometheus (customer-owned, EU)    │
   │                             └── logs    ──► Loki (customer-owned, EU)          │
   │                                                                                │
   │  pod: otel-collector (export tier, policy-gated)                               │
   │     │                                                                          │
   │     ├── metadata-only slice ──► vendor SaaS (US) ──┐                           │
   │     └── (no bodies, no PII)                         │ (telemetry sub-processor │
   │                                                     │  list, DPA §X)           │
   └──────────────────────────────────────────────────── │ ──────────────────────────┘
                                                         ▼
                                            vendor's customer-support dashboard
                                            (used by FDE during the pilot only)
```

The design intent:

- **Full-fidelity telemetry stays in the customer's region and in
  the customer's backend** (EU, customer-owned).
- **A metadata-only slice** (model, latency, error class, token
  counts, cost — never bodies, never user ids, never retrieval
  payloads) flows to a vendor backend the FDE team can see. This
  is explicitly listed as a telemetry sub-processor in the DPA.
- The gateway OTel Collector is the policy enforcement point; the
  export-tier Collector has **no** ability to send bodies.

### 2.3 Collector pipeline — the policy enforcement point

A worked `otelcol-contrib` config for the gateway tier
(abbreviated):

```yaml
receivers:
  otlp:
    protocols:
      grpc: {}
      http: {}

processors:
  # 1. attach tenant and environment resource attributes we trust.
  resource:
    attributes:
      - key: app.pilot_id
        action: upsert
        value: "u02-eu"
      - key: app.region
        action: upsert
        value: "eu-west-1"

  # 2. redact anything the SDK might have leaked.
  transform/redact:
    trace_statements:
      - context: span
        statements:
          - replace_pattern(attributes["gen_ai.prompt"], "(?i)\\b[\\w._%+-]+@[\\w.-]+\\.[a-z]{2,}\\b", "<email>")
          - delete_key(attributes, "app.user_id")   # must be hashed upstream
          - truncate_all(attributes, 8192)

  # 3. tail sampling — keep errors, slow, blocked.
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: slow
        type: latency
        latency: { threshold_ms: 5000 }
      - name: content-filter
        type: string_attribute
        string_attribute:
          key: gen_ai.response.finish_reasons
          values: ["content_filter"]
      - name: eval-fixture
        type: string_attribute
        string_attribute:
          key: app.eval.fixture
          values: ["true"]
      - name: baseline
        type: probabilistic
        probabilistic: { sampling_percentage: 5 }

  # 4. split: full → customer backend; metadata-only → vendor.
  filter/metadata_only_drop_bodies:
    traces:
      span:
        - 'IsMatch(attributes["gen_ai.prompt"], ".+")'   # drop events in the copy
    logs: {}
    # downstream pipeline will remove message events via transform.

  batch:
    send_batch_size: 1024
    timeout: 5s

exporters:
  otlp/customer_tempo:
    endpoint: tempo.customer.internal:4317
    tls: { ca_file: /etc/ssl/customer-ca.pem }
  prometheusremotewrite/customer:
    endpoint: https://prom.customer.internal/api/v1/write
  loki/customer:
    endpoint: https://loki.customer.internal/loki/api/v1/push

  otlp/vendor_metadata_only:
    endpoint: otlp.vendor.example:4317
    headers:
      # service account scoped to the metadata-only project.
      authorization: "Bearer ${env:VENDOR_METADATA_TOKEN}"

service:
  pipelines:
    traces/customer:
      receivers: [otlp]
      processors: [resource, transform/redact, tail_sampling, batch]
      exporters: [otlp/customer_tempo]

    traces/vendor_metadata_only:
      receivers: [otlp]
      processors: [resource, transform/redact, tail_sampling,
                   filter/metadata_only_drop_bodies, batch]
      exporters: [otlp/vendor_metadata_only]

    metrics/customer:
      receivers: [otlp]
      processors: [resource, batch]
      exporters: [prometheusremotewrite/customer]

    logs/customer:
      receivers: [otlp]
      processors: [resource, transform/redact, batch]
      exporters: [loki/customer]
```

Design notes:

- The **gateway tier** is the only place the full fidelity exists
  outside the service process. Harden it: minimal image, no
  shell, read-only root FS, mounted secrets.
- The **metadata-only pipeline** is a *separate* pipeline, not a
  branch of the customer pipeline — so a misconfigured filter can
  never silently add bodies to the vendor stream.
- **No exporter is ever exposed to the orchestrator pod.** The
  pod only knows the in-cluster OTLP receiver.

### 2.4 Backend topology and retention

| Signal | Primary backend | Residency | Retention | Access |
|---|---|---|---|---|
| Traces (full) | Customer Tempo | EU | 30 days hot / 90 days cold | Customer + FDE on explicit break-glass |
| Traces (metadata-only) | Vendor SaaS | US | 30 days | FDE team (named list) |
| Metrics | Customer Prometheus | EU | 13 months | Customer + vendor SRE |
| Logs (incl. message events) | Customer Loki | EU | 7 days bodies / 30 days metadata | Customer + FDE on break-glass |
| Audit log of break-glass access | Customer SIEM | EU | 7 years | Customer security only |

Retention rules are **set in the backend**, not in the collector.
The collector must not be the single point of retention policy
because it is restartable and ephemeral.

### 2.5 Access, authn / authz, and break-glass

- **Who can read what:**
  - Customer admins: everything in customer backends.
  - FDE team: metadata-only vendor backend by default; customer
    backend only after break-glass (ticket + customer approval +
    time-limited).
  - Model-vendor support: nothing (except what the customer
    forwards).
- **Identity source of truth.** Reuse the customer's SSO (OIDC /
  SAML) for backend access; map groups to backend roles via the
  mod-103 (enterprise-integration) identity design.
- **Break-glass procedure.** Written, dated, auditable: create a
  ticket, customer security approves, time-limited credential is
  issued, read-only session is recorded, SIEM receives the
  session log. No standing full-fidelity access.
- **Tenant isolation at the dashboard layer.** A single shared
  Grafana instance is acceptable only with row-level filters on
  `app.tenant_id` enforced server-side and tested. Default to
  per-tenant workspaces where the backend supports them.

### 2.6 Dashboards and views (what gets built)

Four opinionated views, all backed by the same telemetry. Each
view is linked from the exercise-04 runbook.

1. **Oncall triage view.**
   - Request rate, error rate, p50/p95/p99 end-to-end latency —
     sliced by `app.tenant_id`, `gen_ai.response.model`,
     `error.type`.
   - "Top failing traces (last 1h)": click-through to the trace.
   - "Top content-filter fires": group by prompt pattern.
   - "Top guardrail blocks": group by `guardrail_name`.

2. **Cost and token view.**
   - Tokens by `gen_ai.request.model` × `app.tenant_id` × hour.
   - `app.cost.usd` daily by tenant, with a budget line.
   - Streaming / retry overhead (requests whose
     `gen_ai.response.finish_reasons = ["length"]` or that
     retried).

3. **Quality view.**
   - Eval labels joined on `trace_id` (mod-107).
   - Regression counts per release.
   - HITL decision rates (`approve | reject | edit`) by step.

4. **Security view.**
   - OWASP ML Top 10 and MITRE ATLAS tags (set by guardrails or
     after-the-fact labelling).
   - Prompt-injection attempts, exfiltration attempts, policy
     violations — joined to the user / tenant hash with the
     break-glass access flow.

### 2.7 Alerts (minimal starter set)

Rich alerting belongs to exercise-03 (SLOs); this exercise sets
the policy-level starter set that always ships:

- **Pipeline health** — collector export error rate > 1% for 10 min.
  Paging; silent failures here invalidate everything downstream.
- **Retention clock breach** — any signal's effective retention
  diverges from the contracted retention (collected via a daily
  sampler job that queries the backends). Paging to compliance
  on-call (not product oncall).
- **Content-capture policy drift** — a span emitted with
  `gen_ai.prompt` content when the tenant policy for that
  `app.tenant_id` is `deny`. Paging to security + a hard block on
  ingest.
- **Break-glass used.** Non-paging notification to customer
  security and vendor security both.

### 2.8 Archetype deltas

**Archetype A (Hosted SaaS, lighter regulation).**

- Single collector tier allowed. Bodies may flow to the vendor
  backend if the customer DPA permits; redaction and gating
  (exercise-01 §2.7) still apply.
- Retention defaults: 14 days bodies / 60 days metadata.
- Break-glass still required for raw prompts; "any FDE can read
  prompts" is not a posture.

**Archetype C (air-gapped / VPC-only).**

- There is **no export-tier collector to our side.** The vendor
  (us) sees **no** telemetry by default.
- Telemetry stays in customer-owned backends; customer owns
  retention, access, and reviews.
- FDE support happens via customer-issued time-limited read-only
  credentials into the customer backend, or via customer-
  provided export packets at ticket time.
- The collector image is still *our* image, but it runs with
  **no outbound DNS**; a customer-side webproxy is the only
  escape, policy-whitelisted.
- All dashboards, alerts, and runbooks (§2.6, §2.7) exist on the
  customer side and are versioned in the customer's config repo.

### 2.9 How this ties to the data contract and the evidence packet

- The telemetry sub-processor (if any) must appear in
  `05-data-contract/sub-processors.csv` from mod-108 exercise-01,
  with the data classes it processes and the retention.
- The retention and residency commitments in §2.4 become part of
  the DPA from mod-108 exercise-04.
- The redaction policy version (`app.policy.redaction_version`)
  is a change-managed artifact; its history is auditable and the
  SOC 2 Type II evidence locker links to it.

### 2.10 Change-management and SDLC gates for telemetry

- Collector config lives in the same VCS as the service code; the
  same peer-review + CI pipeline gates land both.
- A CI job diff-checks any processor removal or `gen_ai.*`
  attribute passthrough change against a goldenfile; a reviewer
  must approve a diff that would loosen redaction.
- A nightly job compares the running collector version and
  configured processors to the baseline, filing a drift ticket if
  not matched.

## 3. Validation steps

Before the deployment is customer-ready:

1. **Residency proven.** Run a synthetic request from the service;
   query each backend for the resulting trace / metric / log.
   Confirm they resolve to endpoints in the required region,
   including TLS terminating on in-region load balancers.
2. **Metadata-only pipeline cannot leak bodies.** Fire a request
   with `capture_content=true` and a known PII fixture; confirm
   the body appears in the customer backend and **does not**
   appear in the vendor backend (grep message events in the
   exported batch).
3. **Access review reproducible.** Run the customer SSO group
   membership export; cross-check each group to backend role;
   confirm the FDE read-only role has no access to the full
   customer backend outside break-glass.
4. **Break-glass works end-to-end.** Run the drill: ticket →
   approval → time-limited credential → read session recorded →
   session expires → audit log entry created.
5. **Retention is enforced in the backend, not the collector.**
   Drop the collector; confirm no signals accumulate anywhere;
   confirm backend retention jobs still run on their schedule.
6. **Redaction is version-pinned.** Query any ten traces; confirm
   each carries `app.policy.redaction_version` and that the value
   matches the deployed collector's version.
7. **Alerts fire.** Simulate a collector exporter failure, a
   content-capture policy drift, and a break-glass use; each
   paging target receives its expected alert.
8. **Tenant isolation.** As a user in tenant A, query the
   dashboard filtered to tenant B; receive no data. Prove via a
   backend-level test, not a UI test.
9. **Vendor-side artifacts match the metadata-only promise.** Do
   a quarterly spot check of a sampled vendor-side trace;
   nothing beyond the policy-permitted field set is present.
10. **Runbook linkage.** Each dashboard links to the runbook step
    that uses it; exercise-04's drill passes without any ad-hoc
    URL hunting.

## 4. Rubric / review checklist

Score 0–2 per dimension; 22/30 passes before the deployment is
called shippable.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Residency enforced | Not verified | Verified by claim | Verified by observation |
| Collector as policy enforcement point | None | Shared pipeline | Dual-tier, separate pipelines |
| Redaction centralised | In service | In service + partial | In collector, version-pinned |
| Metadata-only vendor pipeline | Bodies flow | Filter present, untested | Separate pipeline, leak-tested |
| Backend retention set | Unknown | Per-backend default | Contract-matched per signal |
| Break-glass procedure | None | Written | Written + drilled + audited |
| Tenant isolation at dashboard | None | UI-only | Server-side enforced + tested |
| Sub-processor listing updated | Missing | Present, stale | Present, dated, linked to DPA |
| Alerts for pipeline/policy/break-glass | None | Pipeline only | Pipeline + policy drift + break-glass |
| Change management on collector config | Ad-hoc | Reviewed | Diff gate + nightly drift job |
| Archetype A / C deltas documented | Missing | Narrative | Diff tables with config excerpts |
| Dashboards wired to runbook | Disjoint | Linked | Round-tripped through drill |
| Eval / cost / security views exist | One view | Two or three | All four, backed by one vocabulary |
| Non-collector retention | Collector-held | Mixed | Backend-held and tested |
| Posture-change playbook | None | Verbal | Written, reviewed with customer |

## 5. Common mistakes

- **One collector pipeline for both destinations.** A single
  pipeline with a filter is one misconfiguration from a data
  spill. Two pipelines with distinct exporters is cheap insurance.
- **Letting the vendor backend be the retention authority.** The
  contract says the data lives for N days; the vendor says
  "default 15, upgrade to 400 for a price." Without a backend
  policy you own, you cannot promise N.
- **Treating the metadata-only slice as low-risk.** Even metadata
  (model id, token counts, timestamps, tenant hashes) can be
  used for inference. Treat it as regulated-lite and still log
  access.
- **Hosting a shared Grafana without row-level filters.** A single
  dashboard that queries "all tenants" and relies on the
  dropdown to filter is not isolation.
- **Standing full-fidelity access for the FDE team.** Convenient,
  audit-failing. Make break-glass fast instead.
- **Forgetting telemetry from the sub-processor list.** The DPA
  becomes misleading the moment telemetry leaves the customer's
  control; procurement will catch this.
- **Tying the dashboard to a vendor-specific attribute.** Build
  dashboards against `gen_ai.*`; migrating vendors must not
  invalidate the view.
- **Alerting on cost without a quality SLI.** Cost without
  quality encourages regressions that look cheaper. Pair the
  cost dashboard with the eval view.
- **Changing the redaction regex without a version bump.**
  Auditors cannot reconstruct what was captured when.
- **Skipping the air-gapped archetype.** "We'll figure it out if
  it comes up" guarantees a last-minute redesign when it does.

## 6. References

- **OpenTelemetry Collector** — architecture, receivers, processors,
  exporters; the component that this exercise configures.
  <https://opentelemetry.io/docs/collector/>
- **OpenTelemetry Semantic Conventions for Generative AI** — the
  attribute vocabulary this deployment routes.
  <https://opentelemetry.io/docs/specs/semconv/gen-ai/>
- **NIST AI Risk Management Framework.** Govern function (data,
  third-party, disclosure) and Measure function (monitoring) —
  anchors §2.4, §2.5, §2.7.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **MITRE ATLAS.** Threat techniques whose patterns become
  guardrail tags surfaced in the security dashboard view (§2.6).
  <https://atlas.mitre.org/>
- **OWASP Machine Learning Security Top 10.** Category labels used
  by the security dashboard view.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- Companion exercises: exercise-01 (instrumentation vocabulary
  this deployment routes), exercise-03 (SLOs on this backend),
  exercise-04 (oncall triage through this backend), exercise-05
  (postmortem across this backend).
- Companion modules: mod-103 (identity / SSO integration this
  deployment reuses); mod-108 exercise-01 (evidence packet the
  retention + sub-processor claims feed), mod-108 exercise-04
  (data contract this deployment honors); mod-109 (change
  management on collector config + rollouts).

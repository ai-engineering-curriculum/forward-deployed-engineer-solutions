# exercise-01 — Instrument an LLM App with OpenTelemetry and GenAI Semantic Conventions · Reference Solution

## 1. Solution overview

The deliverable is a **running instrumentation layer** that emits
OpenTelemetry **traces, metrics, and logs** for every LLM, embedding,
retriever, tool, and agent call, with attribute names drawn from the
OpenTelemetry **Semantic Conventions for Generative AI**. The payoff
is that oncall, security, finance, and the eval team all read the
same telemetry — not three different vendor dashboards.

Three principles separate "we turned on tracing" from a defensible
instrumentation layer:

1. **One vocabulary across the stack.** Every span attribute,
   metric name, and log field follows the OTel semantic
   conventions. Vendor-specific tags (`openai.*`, `anthropic.*`,
   `langchain.*`) are additive; they do not replace the
   `gen_ai.*` / `server.*` / `http.*` namespaces.
2. **Traces bind cost, quality, and safety.** A single `trace_id`
   lets finance (tokens → dollars), oncall (latency → paging),
   eval (judgments → regression triage), and security
   (prompt-injection → blast radius) stitch the same request
   together without reconciliation.
3. **Prompt and completion bodies are opt-in and gated.** The
   semantic conventions explicitly treat prompt/completion
   contents as sensitive. They are off by default, flagged by
   configuration, and redacted before export.

> This exercise builds the **shared instrumentation substrate**
> that exercise-02 (observability deployment), exercise-03 (SLOs),
> exercise-04 (oncall triage), and exercise-05 (postmortem /
> regression backfeed) all consume. The code and attribute names
> here are the contract; downstream exercises do not re-invent
> them.

Primary references (official):

- **OpenTelemetry Semantic Conventions for Generative AI** — the
  `gen_ai.*` attribute namespace and the `gen_ai.client.*` metric
  names used throughout this solution.
  <https://opentelemetry.io/docs/specs/semconv/gen-ai/>
- **OpenTelemetry Specification** (signals, context propagation,
  SDK, exporters).
  <https://opentelemetry.io/docs/specs/otel/>
- **W3C Trace Context** — the `traceparent` / `tracestate` HTTP
  headers used to propagate `trace_id` across services.
  <https://www.w3.org/TR/trace-context/>
- **NIST AI RMF** — the Measure function anchors why we emit
  this telemetry; see `MEASURE 2.*` subcategories on continuous
  monitoring.
  <https://www.nist.gov/itl/ai-risk-management-framework>

<!-- pilot-signoff reminder: the GenAI semantic conventions are still versioned as evolving; at pilot signoff confirm the current stable version and whether any `gen_ai.*` attribute has graduated or been renamed. The names below reflect the convention set at time of writing. -->

## 2. Worked implementation

### 2.1 Scope — what gets a span

Every one of the following emits a span; all spans in a single
request share one `trace_id`:

- **Entry point** — the HTTP / gRPC handler that receives the user
  request. Root span.
- **Agent step** — one span per planner/executor iteration.
- **LLM call** — chat completion, text completion, or streamed
  equivalent. Spans named `chat <model>` / `text_completion <model>`
  per the GenAI semantic conventions.
- **Embedding call** — named `embeddings <model>`.
- **Tool call** — one per invoked tool, named after the tool.
- **Retriever call** — vector-store / BM25 / hybrid search.
- **Guardrail / safety filter** — input and output moderation.
- **Downstream HTTP / DB call** — standard `http.*` / `db.*`
  conventions; required because LLM latency is almost always
  dominated by one of these.

### 2.2 Attribute set — the vocabulary we commit to

All attribute names are from the GenAI semantic conventions unless
noted. Treat the following as the *minimum* set.

**Required on every `gen_ai` span:**

| Attribute | Type | Example | Notes |
|---|---|---|---|
| `gen_ai.system` | string | `openai`, `anthropic`, `azure.ai.openai`, `bedrock` | Provider enum from the convention |
| `gen_ai.operation.name` | string | `chat`, `text_completion`, `embeddings` | Operation enum from the convention |
| `gen_ai.request.model` | string | `gpt-4o-mini`, `claude-opus-4-7` | The *requested* model id |
| `gen_ai.response.model` | string | `gpt-4o-mini-2024-07-18` | The *served* model id (often more specific) |
| `server.address` | string | `api.openai.com` | Standard `server.*` namespace |
| `server.port` | int | `443` | — |

**Token and cost telemetry:**

| Attribute | Type | Example |
|---|---|---|
| `gen_ai.usage.input_tokens` | int | `842` |
| `gen_ai.usage.output_tokens` | int | `127` |
| `gen_ai.request.max_tokens` | int | `1024` |
| `gen_ai.request.temperature` | double | `0.2` |
| `gen_ai.request.top_p` | double | `1.0` |
| `gen_ai.response.finish_reasons` | string[] | `["stop"]` |
| `gen_ai.response.id` | string | provider response id |

Cost itself is **not** in the semantic conventions. Derive it in a
separate attribute (`app.cost.usd`) using a pricing table keyed on
`gen_ai.response.model`; do not bake pricing into the SDK.

**Retrieval / RAG:**

The convention namespace is `gen_ai.*` for the LLM side; retrievers
should additionally carry:

- `app.retriever.name` — index identifier.
- `app.retriever.query_type` — `vector | bm25 | hybrid`.
- `app.retriever.top_k` — int.
- `app.retriever.returned_doc_ids` — string[] (hashed if sensitive).
- `app.retriever.score.min` / `.max` / `.mean` — floats.

The `app.*` prefix is an application-specific namespace (not part
of the OTel semconv) used for attributes the convention does not
define yet. Keep `app.*` stable across services.

**Agent / tool use:**

- `gen_ai.agent.name` — the agent identifier.
- `gen_ai.tool.name` — the tool being called.
- `gen_ai.tool.call.id` — correlates the LLM's tool call to the
  tool-execution span.

**Prompt and completion bodies (sensitive; opt-in):**

- `gen_ai.prompt` — the full prompt (or recorded as a log event).
- `gen_ai.completion` — the model response.
- Both are gated by `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true`
  (per the convention) **and** a tenant policy flag before any
  export. Redact PII before capture; see §2.7.

**Security / compliance correlation (application):**

- `app.tenant_id`, `app.user_id_hash`, `app.environment`,
  `app.release`, `app.pilot_id`.
- `app.policy.redaction_version`, `app.policy.prompt_template_sha`.

### 2.3 Metric set — the counters and histograms

Per the semantic conventions, the GenAI client metrics are:

- `gen_ai.client.operation.duration` — histogram, seconds.
- `gen_ai.client.token.usage` — histogram, tokens, with
  `gen_ai.token.type ∈ {input, output}`.

Attach these common attributes to every point so you can slice by
them in exercise-03's SLOs:

- `gen_ai.system`, `gen_ai.operation.name`, `gen_ai.request.model`,
  `gen_ai.response.model`.
- `error.type` (standard OTel attribute) when the operation fails.
- `app.tenant_id` (bounded cardinality — tenant count).
- `app.environment`, `app.release`.

Application-level metrics (not in semconv) you almost always need:

- `app.cost.usd` — observable gauge or histogram, per request.
- `app.retriever.recall_at_k` — observable gauge emitted by the
  eval pipeline (mod-107), labelled `retriever_name` and
  `fixture_set`.
- `app.guardrail.decision` — counter incremented on
  `allow | block | redact`, labelled `guardrail_name`.
- `app.hitl.decision` — counter (`approve | reject | edit`) tied
  to the mod-106 HITL design.

### 2.4 Log event conventions

Emit prompt/completion content as **log events** attached to the
span (not as span attributes), because logs have better size and
retention affordances. Event names from the convention:

- `gen_ai.system.message` — system prompt.
- `gen_ai.user.message` — user turn.
- `gen_ai.assistant.message` — assistant turn.
- `gen_ai.tool.message` — tool response fed back to the model.
- `gen_ai.choice` — the model's selected choice(s).

Each event carries `gen_ai.system`, the message role, and the
redacted content. Gating and redaction rules in §2.7 apply.

### 2.5 Context propagation

Any external caller must send W3C `traceparent`; any outbound call
to a model vendor, tool, or database must include it. This is what
lets a single `trace_id` tie a browser click → gateway → agent →
LLM → tool → DB → back.

- Internal services: propagate with the OTel propagator; verify
  with a contract test that asserts a span created in service B
  has the same `trace_id` as the originating span in service A.
- External model APIs: most providers accept arbitrary headers and
  echo none; still emit `traceparent` so an in-network proxy or
  gateway can log it alongside the provider's own request id.
  Pair the provider's response id with `gen_ai.response.id` for
  correlation.

### 2.6 Resource attributes (set once per process)

These describe *the exporter*, not any single request:

| Attribute | Example |
|---|---|
| `service.name` | `copilot-orchestrator` |
| `service.version` | `2026.12.03-abc1234` |
| `service.namespace` | `pilot-u02-eu` |
| `service.instance.id` | pod name / host id |
| `deployment.environment.name` | `prod`, `staging`, `canary` |
| `telemetry.sdk.language` | auto |
| `telemetry.sdk.name` | auto |

Resource attributes are the primary join key between telemetry and
deployment metadata; exercise-02 relies on them to route data to
the right tenant tier.

### 2.7 Redaction, gating, and sampling

Three dials, in priority order:

1. **Prompt / completion capture gate.** Off by default. Enabled
   only when:
   - Env var `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true`.
   - Tenant policy (`app.policy.capture_content = allow`) is set.
   - Data contract permits it (exercise-04 of mod-108).
   Anything that fails all three falls back to **metadata only**:
   token counts, finish reason, model, latency.
2. **Redaction pipeline.** Before export, run prompt and
   completion content through:
   - A **PII detector** (the mod-108 exercise-04 redaction tool).
   - A **regex guard** for the pilot's known sensitive patterns
     (customer-id, policy number, MRN, etc.).
   - A **size cap** (e.g., 8 KB per message event) with a
     `truncated=true` marker when applied.
   Record the redaction pass's version in
   `app.policy.redaction_version` so a changed policy is
   auditable.
3. **Sampling.** Head-based sampling at the collector for routine
   traffic; **tail-based sampling** to always keep traces that:
   - Errored (`error.type` set).
   - Exceeded a latency threshold.
   - Had `gen_ai.response.finish_reasons = ["content_filter"]`.
   - Were marked by a guardrail as `block` / `redact`.
   - Were labelled as eval fixtures.
   Tail sampling costs more but is the right default for LLM
   workloads; errors and tail-latency traces are exactly what
   oncall needs.

### 2.8 Worked code — Python reference service

Minimal shape of a service correctly emitting the above. Comments
mark the attribute choices.

```python
# pyproject.toml (minimum)
# opentelemetry-api
# opentelemetry-sdk
# opentelemetry-exporter-otlp
# opentelemetry-instrumentation-fastapi
# opentelemetry-instrumentation-httpx
```

```python
# telemetry.py — set up once at process start.
from opentelemetry import trace, metrics
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.metrics import MeterProvider
from opentelemetry.sdk.metrics.export import PeriodicExportingMetricReader
from opentelemetry.exporter.otlp.proto.grpc.metric_exporter import OTLPMetricExporter

def init_telemetry(service_name: str, service_version: str, environment: str):
    resource = Resource.create({
        "service.name": service_name,
        "service.version": service_version,
        "service.namespace": "pilot-u02-eu",
        "deployment.environment.name": environment,
    })

    tp = TracerProvider(resource=resource)
    tp.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))
    trace.set_tracer_provider(tp)

    mp = MeterProvider(
        resource=resource,
        metric_readers=[PeriodicExportingMetricReader(OTLPMetricExporter())],
    )
    metrics.set_meter_provider(mp)
```

```python
# llm_client.py — one LLM call, instrumented.
from opentelemetry import trace, metrics

tracer = trace.get_tracer("copilot.llm")
meter = metrics.get_meter("copilot.llm")

op_duration = meter.create_histogram(
    name="gen_ai.client.operation.duration",
    unit="s",
    description="Duration of GenAI client operation",
)
token_usage = meter.create_histogram(
    name="gen_ai.client.token.usage",
    unit="{token}",
    description="Token usage per operation",
)

def chat(model: str, messages, *, tenant_id: str, capture_content: bool):
    # Span name convention: "<operation.name> <request.model>".
    with tracer.start_as_current_span(f"chat {model}") as span:
        span.set_attribute("gen_ai.system", "openai")
        span.set_attribute("gen_ai.operation.name", "chat")
        span.set_attribute("gen_ai.request.model", model)
        span.set_attribute("app.tenant_id", tenant_id)

        start = _monotonic_seconds()
        try:
            resp = _call_provider(model, messages)
            span.set_attribute("gen_ai.response.model", resp.model)
            span.set_attribute("gen_ai.response.id", resp.id)
            span.set_attribute("gen_ai.response.finish_reasons", resp.finish_reasons)
            span.set_attribute("gen_ai.usage.input_tokens", resp.usage.prompt_tokens)
            span.set_attribute("gen_ai.usage.output_tokens", resp.usage.completion_tokens)

            common = {
                "gen_ai.system": "openai",
                "gen_ai.operation.name": "chat",
                "gen_ai.request.model": model,
                "gen_ai.response.model": resp.model,
                "app.tenant_id": tenant_id,
            }
            token_usage.record(resp.usage.prompt_tokens,
                               {**common, "gen_ai.token.type": "input"})
            token_usage.record(resp.usage.completion_tokens,
                               {**common, "gen_ai.token.type": "output"})

            if capture_content:
                _emit_message_events(span, messages, resp)

            return resp
        except Exception as exc:
            span.set_attribute("error.type", type(exc).__qualname__)
            span.record_exception(exc)
            raise
        finally:
            op_duration.record(
                _monotonic_seconds() - start,
                {"gen_ai.system": "openai",
                 "gen_ai.operation.name": "chat",
                 "gen_ai.request.model": model,
                 "app.tenant_id": tenant_id},
            )
```

```python
# emit_message_events: logs, not span attributes.
def _emit_message_events(span, messages, resp):
    for m in messages:
        span.add_event(
            name={
                "system": "gen_ai.system.message",
                "user": "gen_ai.user.message",
                "assistant": "gen_ai.assistant.message",
                "tool": "gen_ai.tool.message",
            }[m.role],
            attributes={
                "gen_ai.system": "openai",
                "content": _redact(m.content),
            },
        )
    for choice in resp.choices:
        span.add_event(
            name="gen_ai.choice",
            attributes={
                "gen_ai.system": "openai",
                "index": choice.index,
                "finish_reason": choice.finish_reason,
                "content": _redact(choice.message.content),
            },
        )
```

### 2.9 Agent, tool, and retriever spans

Same span-name convention; the parent/child relationship is what
makes the trace readable:

```
POST /chat                       (entry)
└── agent.step                   gen_ai.agent.name=triage-v3
    ├── retriever.search         app.retriever.name=policy-kb
    ├── chat gpt-4o-mini         gen_ai.operation.name=chat
    │   └── (tool call id tc_1)
    ├── tool.lookup_customer     gen_ai.tool.name=lookup_customer gen_ai.tool.call.id=tc_1
    │   └── HTTP GET /customers/{id}
    └── chat gpt-4o-mini         (second turn, stop)
```

### 2.10 Collector topology (just enough)

The service never exports direct to a vendor. One **OTel Collector**
per environment, deployed as sidecar or node agent, does:

- Attribute enrichment (`app.pilot_id`, `app.region`, resource
  pairs from k8s).
- PII redaction (second layer, in case a service misbehaves).
- Tail sampling (§2.7).
- Fanout to backends: one for traces (e.g., Tempo / Jaeger / vendor),
  one for metrics (Prometheus / vendor), one for logs (Loki /
  vendor). The collector is the single-point-of-change for
  destinations; exercise-02 extends this with tenant-tier routing.

### 2.11 Vendor and framework specifics

- **OpenAI / Azure OpenAI**: use a provider SDK wrapper or the
  official OTel GenAI instrumentation if available in your
  language; otherwise emit attributes manually as in §2.8.
- **Anthropic**: same attributes; `gen_ai.system = "anthropic"`;
  distinct `gen_ai.response.id` naming.
- **Bedrock / Vertex**: use `gen_ai.system = "aws.bedrock"` /
  `"gcp.vertex_ai"` per the convention registry.
- **LangChain / LlamaIndex / Semantic Kernel**: these frameworks
  offer OTel integrations, but verify attribute names against the
  current semconv — framework names and semconv names have drifted
  historically. If drift exists, prefer a thin provider wrapper
  with correct `gen_ai.*` names over the framework integration.

### 2.12 Test harness

Add a unit test that asserts the attribute set on one span. This
catches silent attribute removals when SDKs upgrade.

```python
# tests/test_instrumentation.py
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
# ... set up provider with InMemorySpanExporter ...

REQUIRED = {
    "gen_ai.system", "gen_ai.operation.name",
    "gen_ai.request.model", "gen_ai.response.model",
    "gen_ai.usage.input_tokens", "gen_ai.usage.output_tokens",
    "app.tenant_id",
}

def test_chat_span_carries_required_attributes(exporter):
    chat("gpt-4o-mini", messages=[...], tenant_id="t-42",
         capture_content=False)
    spans = exporter.get_finished_spans()
    chat_span = [s for s in spans if s.name.startswith("chat ")][0]
    missing = REQUIRED - chat_span.attributes.keys()
    assert not missing, f"missing attributes: {missing}"
```

A second test asserts that with `capture_content=False`, **no**
`gen_ai.*.message` events are emitted. This is the privacy
regression guard.

## 3. Validation steps

Before the instrumentation layer is called done:

1. **Single `trace_id` end to end.** Fire one request; verify a
   single `trace_id` appears on every span from entry handler
   through model + tool + DB.
2. **Attribute coverage.** The unit test in §2.12 passes for
   every `gen_ai.*` span type (chat, embeddings, tool, retriever).
3. **Metric cardinality is bounded.** `gen_ai.client.*` series
   count ≈ `|systems| × |models| × |operations| × |tenants|`.
   Confirm it is not `× |user|` by inspecting the backend's active
   series count.
4. **Content capture defaults OFF.** With default env, grep the
   collected traces for any `gen_ai.*.message` event — there must
   be zero.
5. **Content capture respects the gate.** Flip the env *and* the
   tenant policy; verify events appear. Flip only the env; verify
   they do *not*.
6. **Redaction runs.** Inject a known-PII fixture into a prompt
   with capture on; verify the exported content has the PII
   replaced per the redaction version recorded in
   `app.policy.redaction_version`.
7. **Error spans.** Force a provider 429 and a timeout; verify
   `error.type` is set, the exception is recorded, and the tail
   sampler kept the trace.
8. **Context propagation.** Hit the entry handler with a known
   `traceparent`; verify downstream LLM-call spans share its
   `trace_id`.
9. **Cost derivation.** Attach a pricing table; verify
   `app.cost.usd` on a span equals `(input_tokens * price_in +
   output_tokens * price_out) / 1000` within rounding.
10. **Runbook drill.** Open one trace from a real incident the
    pilot has already closed; verify oncall, finance, and eval
    can each answer their questions from the single trace view.

## 4. Rubric / review checklist

Score 0–2 per dimension; 22/30 passes before this layer is called
"shippable."

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| OTel semantic conventions used | Vendor-only tags | Mixed vendor + `gen_ai.*` | Pure `gen_ai.*` + documented `app.*` |
| Required attributes on every LLM span | <80% | 80–99% | 100%, unit-tested |
| `gen_ai.client.*` metrics emitted | None | Duration only | Duration + token usage, labelled |
| Trace context propagation | Internal only | Internal + one external | End-to-end, contract-tested |
| Prompt/completion gating | Always on or always off | Env flag only | Env + tenant + contract |
| Redaction | None | Regex only | Regex + PII detector + version pin |
| Tail sampling for errors / slow / blocked | None | Errors only | Errors + latency + content-filter + eval |
| Resource attributes (service/env/release) | <3 set | Partial | Full set, consistent across services |
| Agent / tool / retriever spans | Missing | Flat spans | Nested spans mirroring call tree |
| Cost derivation (`app.cost.usd`) | None | Hardcoded | Priced from table, model-versioned |
| Framework instrumentation drift check | Not considered | Noted | Verified against semconv at signoff |
| Unit tests pin required attribute set | None | Smoke only | Required-set test + no-content test |
| Collector topology | Direct export | Collector, single destination | Collector, multi-destination, per-tenant routing |
| Runbook integration | None | Linked | Walkthrough proves triage from one trace |
| Docs | No doc | Drift from code | README + attribute glossary in VCS |

## 5. Common mistakes

- **Reinventing attribute names.** Shipping `model_name`,
  `prompt_tokens`, `completion_tokens` loses interoperability with
  every downstream tool that reads the convention.
- **Dumping prompts into span attributes by default.** Span
  attribute size limits and retention are not designed for 16 KB
  payloads. Use events, gate them, and redact.
- **`app.user_id` as a metric label.** High-cardinality labels
  blow up the metrics backend bill. Hash + bucket, or drop.
- **Letting the framework pick names.** Framework-provided OTel
  integrations frequently lag or diverge from semconv; audit at
  integration time.
- **No tail sampling.** With head sampling only, the 1-in-1000
  anomaly is what you dropped. For LLM, it is also the
  interesting one.
- **Confusing `gen_ai.request.model` with `.response.model`.**
  The provider often routes "gpt-4o-mini" to a dated snapshot;
  without `.response.model` you cannot explain a regression after
  a snapshot shift.
- **Omitting `error.type`.** Without it, the error-rate SLI
  (exercise-03) cannot separate timeouts from rate-limits from
  content filters.
- **Instrumenting only the orchestrator.** Tools and retrievers
  are where latency and failures actually live; leaving them bare
  makes traces dead ends.
- **No redaction version attribute.** Changing the regex quietly
  and shipping six months later means old traces look differently
  redacted for no auditable reason.
- **One collector per service.** Centralise policy (sampling,
  redaction, routing) at the collector, not in N services.

## 6. References

- **OpenTelemetry Semantic Conventions — Generative AI.** The
  authoritative source for `gen_ai.*` attribute names, operation
  enums, event names, and metric names used throughout §2.
  <https://opentelemetry.io/docs/specs/semconv/gen-ai/>
- **OpenTelemetry Specification.** Signals, SDK, exporters,
  resource, context, and the collector.
  <https://opentelemetry.io/docs/specs/otel/>
- **W3C Trace Context.** The `traceparent` / `tracestate` header
  format required for cross-service correlation (§2.5).
  <https://www.w3.org/TR/trace-context/>
- **OpenTelemetry Semantic Conventions — General Attributes.**
  `server.*`, `error.*`, `service.*` namespaces used alongside
  `gen_ai.*`.
  <https://opentelemetry.io/docs/specs/semconv/general/attributes/>
- **NIST AI Risk Management Framework.** `MEASURE` function —
  anchors the "why monitor" case; cited for the Measure 2.*
  subcategories tied to continuous measurement.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Used by exercise-02
  and exercise-04 to label categories detected in telemetry.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Threat techniques referenced by exercise-04
  triage flows; its IDs become span tags when a guardrail detects
  a known pattern.
  <https://atlas.mitre.org/>
- Companion exercises: exercise-02 (deploy observability at
  customer compliance posture), exercise-03 (SLOs on this
  telemetry), exercise-04 (oncall triage), exercise-05
  (postmortem + regression backfeed).
- Companion modules: mod-104 (gateway-level instrumentation that
  must emit the same vocabulary); mod-106 (agent and tool spans);
  mod-107 (eval labels that join on `trace_id`); mod-108
  (data-contract gating of content capture).

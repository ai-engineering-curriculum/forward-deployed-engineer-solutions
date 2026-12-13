# exercise-04 — Per-Tenant Versioning and Replay Workflow · Reference Solution

## 1. Solution overview

The deliverable has two parts:

1. A **per-tenant version-pinning scheme** — a `TenantRelease`
   record that names every artifact in the serving stack by exact
   identifier, so "what was tenant T running on 2026-06-04 at
   14:22 UTC" has a single defensible answer.
2. A **replay harness** — a tool that takes a captured request
   trace, reconstructs the pinned stack of the release the request
   ran against, re-executes the request against that reconstructed
   stack, and diffs the result against the original (or against a
   candidate release) using an evaluator-as-judge from mod-107.

Three principles separate a defensible implementation from "we
log the model name":

1. **If you did not pin it, it is not reproducible.** The pin set
   is a closed world: model (provider + model id + revision),
   system prompt, retrieval index + chunker config, tools and tool
   schemas, guardrail configs, evaluator config, service git SHA.
   Anything outside that set is drift waiting to happen.
2. **Replay is a *reconstruction*, not a rerun.** A rerun hits
   today's live retriever and today's live model and lies about
   what the tenant experienced. A replay reconstructs every pinned
   artifact at the release's identifier and treats nondeterminism
   explicitly (seed if supported; otherwise sample N and compare
   distributions).
3. **The release is per-tenant, not per-service.** Different
   tenants are on different pins at the same wall-clock time by
   design — that is the whole point of canary (exercise-03) and
   flagging (exercise-02). The system of record for "what was T
   on" is the `TenantRelease` store, not a deploy log.

> This exercise builds the **versioning and reproducibility
> substrate** the rest of the module relies on. exercise-02 flags
> gate exposure *to* a release; exercise-03 canary/shadow routes
> traffic *between* releases; exercise-05 dashboards *display* the
> current release. This exercise defines what a release *is* and
> how to go back to one.

The record-keeping obligations under the EU AI Act for high-risk
systems (automatic logging of events over the system's lifetime)
make this workflow a compliance artifact as well as an engineering
one. <!-- needs-research: confirm the exact EU AI Act article
number for automatic event logging / record-keeping requirements
for high-risk AI systems -->

## 2. Worked answer and implementation

### 2.1 Pilot context (concrete scenario the workflow serves)

Reuse the pilot archetypes:

- **U-01** Contract-intake triage — mid-sized regulated US
  customer. Hosted SaaS; single-tenant namespace; weekly release
  cadence.
- **U-02** SOC 2 evidence collection — EU-residency customer.
  Hosted in EU; multi-tenant with per-tenant retriever index;
  regulated pilot, EU AI Act record-keeping expectations apply.
- **U-03** On-call triage copilot — air-gapped customer. On-prem
  Kubernetes; no egress; replay harness must run inside the
  customer environment with no external calls.

The worked example in §2.7 is written for **U-02** because the
EU AI Act record-keeping and the multi-tenant pin split make it
the hardest typical case.

### 2.2 The artifact set that must be version-pinned

A release is the tuple of pins below. Each is required; omitting
any one of them means the next incident has an unexplainable
component.

| Artifact | What the pin identifies | Why it matters |
|---|---|---|
| **Model** | `provider / model_id / revision` (e.g., `anthropic/claude-sonnet-4-7/20260115`) | Model revisions change outputs even at the same name. Without `revision`, the same `model_id` on two days is two different models. |
| **System prompt** | SHA-256 of the fully rendered system-prompt template + the template's semver | Prompt drift is the #1 silent regression source. Two tenants on the same model and different prompts are different products. |
| **Retrieval index + chunker** | `index_id@snapshot_id` + `chunker_version` + `embedder_model@revision` | Re-indexing rewrites history. A replay that hits a reindexed store is not a replay. |
| **Tools and tool schemas** | For each tool: `tool_id@semver` + SHA of the JSON schema | Schema changes silently change tool-call shapes. Tool *implementation* version also matters — a tool that patched its SQL is a different tool. |
| **Guardrail config** | `guardrail_bundle_id@semver` + per-rule hashes | Blocklist / regex / classifier-threshold changes change what gets blocked. Audits ask what rules were active on date X. |
| **Evaluator config** | `evaluator_bundle_id@semver` (rubric text hash, judge model id + revision, thresholds) | Non-pinned eval config means yesterday's pass/fail is not reproducible. Required for eval-gated CI (mod-107). |
| **Service code** | Git SHA of the serving binary + container digest | Code paths change retries, truncation, parsing, redaction. Debuggers assume source-code identity. |
| **Config** | Rendered config SHA (timeouts, retry policy, sampling) | "We changed the top_p last Tuesday" is a real root cause. |

Argument for each inclusion, in one line:

- **Model revision** — provider "point" updates are opaque; same
  `model_id` ≠ same model.
- **Prompt hash** — system prompts are the biggest behaviour
  surface outside the model itself.
- **Retriever pin** — RAG grounding changes with every reindex;
  without a snapshot id, replay silently sees new documents.
- **Tool schemas and impls** — schema SHA pins the contract; impl
  semver pins the behaviour the agent actually invoked.
- **Guardrails** — the "why did this get blocked" question is
  only answerable if you can reload yesterday's blocklist.
- **Evaluator** — otherwise the eval gate (mod-107) becomes
  irreproducible and CI blocks become undefeatable.
- **Code SHA** — a redaction regex change in service code
  changes what the model sees.
- **Config** — small knob changes have large output effects.

### 2.3 TenantRelease — the pinning data model

Stored in a `tenant_releases` table (append-only; releases are
immutable) and mirrored to a Git-tracked YAML per release so the
pin set is reviewable and air-gapped-portable.

```yaml
# tenant-releases/u02/releases/2026-06-04T09-00-00Z--rel-00147.yaml
tenant_id: u02
release_id: rel-00147
created_at: 2026-06-04T09:00:00Z
created_by: fde-jsmith
change_ticket: CHG-4821
supersedes: rel-00146

model_pins:
  primary:
    provider: anthropic
    model_id: claude-sonnet-4-7
    revision: "20260115"
  judge:                      # separately pinned; mod-107
    provider: anthropic
    model_id: claude-sonnet-4-7
    revision: "20260115"

prompt_pins:
  system_prompt:
    template_id: u02-intake-sys
    template_semver: 3.2.0
    rendered_sha256: "6f1b…c9a2"
  user_wrap:
    template_id: u02-intake-wrap
    template_semver: 1.4.0
    rendered_sha256: "2a0d…77e4"

retriever_pin:
  index_id: u02-contracts-v7
  snapshot_id: snap-2026-06-03T22-11
  embedder:
    model_id: text-embedding-3-large
    revision: "20250901"
  chunker_version: 2.3.1
  top_k: 8
  reranker:
    model_id: rerank-2
    revision: "20260110"

tool_pins:
  search_cases:
    tool_id: search_cases
    tool_semver: 4.1.0
    schema_sha256: "aa11…ff00"
  draft_memo:
    tool_id: draft_memo
    tool_semver: 2.0.2
    schema_sha256: "b3d9…1c7a"

guardrail_pin:
  bundle_id: u02-guardrails
  bundle_semver: 5.0.1
  bundle_sha256: "4e2c…9910"

eval_pin:
  bundle_id: u02-eval
  bundle_semver: 1.7.0
  rubric_sha256: "77aa…44bb"
  judge_model_id: claude-sonnet-4-7
  judge_model_revision: "20260115"
  thresholds:
    faithfulness: 0.85
    citation_coverage: 0.95

code_sha: "d4f29ab8"           # serving binary git SHA
container_digest: "sha256:91c0…"
config_sha256: "5500…ee"

flags_resolved_at_release:     # frozen flag set at cut (links exercise-02)
  u02.retriever.use_reranker: true
  u02.safety.strict_block: true
  u02.agent.max_steps: 6

canary_plan:                   # links exercise-03
  plan_id: canary-2026-06-04
  stages:
    - traffic_pct: 5
      min_duration: 24h
    - traffic_pct: 25
      min_duration: 48h
    - traffic_pct: 100
```

Hashing rules:

- Rendered-prompt SHA is over the *fully rendered* template
  (variables substituted with the release defaults) so prompt
  drift from a variable default change is captured.
- Tool schema SHA is over the canonicalised JSON schema
  (sorted keys, stable number formatting).
- Config SHA is over the canonicalised merged config (not the
  raw files) so include-order changes do not falsely trigger new
  hashes.

### 2.4 Promotion path from release N to N+1

The record above is produced by a release-cut job, not edited by
hand. Steps:

1. **Propose.** FDE opens a change ticket referencing the
   diff: new model revision, prompt change, new retriever
   snapshot, etc. Links to exercise-02 flag plan and exercise-03
   canary plan.
2. **Cut.** CI runs the release-cut job, which gathers the pins,
   writes the YAML, commits it, and inserts the row in
   `tenant_releases`. The release is **staged** — present in the
   table with status `staged`, not yet routable.
3. **Pre-promotion replay.** Replay harness (§2.5) replays the
   last K production traces for this tenant (K between 200 and
   2000 depending on pilot) against the staged release. Eval
   bundle from `eval_pin` runs on both the historical and the
   replayed outputs. Regression report is attached to the change
   ticket.
4. **Approve.** Two approvals required: FDE on the pilot +
   either the owning SRE/platform lead or, for regulated pilots
   (U-02), the customer-side approver per the shared-responsibility
   matrix (mod-108 exercise-01).
5. **Canary.** Release status moves to `canary`. exercise-03's
   canary controller routes the planned traffic percentage to the
   new release; the rest of the tenant stays on N.
6. **Promote.** On canary pass, release moves to `active`.
   Release N moves to `superseded` (**not** deleted — superseded
   releases must remain replayable for the retention window).
7. **Rollback.** If canary fails or a post-promotion regression
   is detected: the controller flips the tenant back to N by
   setting N's status to `active` and the new release to
   `rolled_back` with a reason. No "undo"; rollback is itself a
   state transition that is audited.

Status machine (any → any transitions require a ticket):

```
staged ─┬─> canary ─┬─> active ─┬─> superseded
        │           │           └─> rolled_back
        └─> rolled_back        
```

Interaction with flags (exercise-02): a release cut **freezes**
the flag values at cut time into `flags_resolved_at_release`.
In-flight flag flips during a canary do not retroactively mutate
a release; they trigger a new release cut.

### 2.5 Replay harness — architecture

Inputs:

- A captured trace (see §2.6 schema) with `trace_id`, `tenant_id`,
  `release_id`, the prompt, retrieval hits, tool invocations, and
  timestamps.
- A target release — either the trace's own `release_id` (post-incident
  replay) or a different release (pre-promotion regression replay).
- A mode — `faithful` (reuse captured retrieval hits and tool
  outputs; only re-run the model call) or `reconstructed` (hit the
  pinned retriever snapshot and the pinned tool impls fresh).

```
┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
│ trace store      │   │ release store    │   │ artifact store   │
│ (OTel + object)  │   │ (YAML + table)   │   │ (prompts, tools, │
│                  │   │                  │   │  guardrails,     │
│                  │   │                  │   │  eval bundles)   │
└────────┬─────────┘   └────────┬─────────┘   └────────┬─────────┘
         │                      │                      │
         └──────────┬───────────┴──────────┬───────────┘
                    │                      │
              ┌─────▼──────┐        ┌──────▼──────┐
              │ replay     │        │ retriever   │
              │ orchestrator│──────▶│ snapshot    │
              │            │        │ reloader    │
              └─────┬──────┘        └─────────────┘
                    │
              ┌─────▼──────┐
              │ model call │ ◀── seed if supported; else N samples
              └─────┬──────┘
                    │
              ┌─────▼──────┐
              │ guardrail  │ ◀── pinned bundle reloaded
              │ runner     │
              └─────┬──────┘
                    │
              ┌─────▼──────┐
              │ differ +   │ ◀── evaluator-as-judge (mod-107)
              │ judge      │     from eval_pin
              └─────┬──────┘
                    │
              ┌─────▼──────┐
              │ replay     │
              │ report     │
              └────────────┘
```

Nondeterminism handling:

- If the pinned model supports a `seed`, the harness passes the
  original `seed` captured on the trace. One sample suffices.
- If seed is unsupported: sample N times (default N=10; raise for
  eval-gated replays). Compare **distributions**, not strings.
  The judge from `eval_pin.judge_model_id` renders a rubric score
  per sample; the harness reports `pass_rate`, `median_score`,
  and `worst_sample` so a flaky regression is not hidden by a
  mean.
- `temperature` and `top_p` are themselves pins; reducing them
  to 0 for determinism *changes the system under test* and must
  be an explicit harness flag (`--force-greedy`) with a label on
  the report.

Faithful vs reconstructed:

- **Faithful mode** proves "given what the pipeline showed the
  model last time, would the pinned model produce the same
  answer?" — isolates the model.
- **Reconstructed mode** proves "would the pinned pipeline
  produce the same answer end-to-end?" — isolates the whole
  release.

Running both and diffing their outputs localises a regression
to the model vs the retriever/tools.

### 2.6 Trace capture — what gets logged and how

Replay is only as good as the trace. Trace capture uses
OpenTelemetry spans (see
<https://opentelemetry.io/docs/concepts/signals/traces/>) with
AI-specific attributes. The required attribute set:

| OTel attribute | Example | Why |
|---|---|---|
| `tenant.id` | `u02` | Required for per-tenant scoping. |
| `release.id` | `rel-00147` | Join key to `tenant_releases`. |
| `model.provider` | `anthropic` | Replay needs provider. |
| `model.id` | `claude-sonnet-4-7` | Replay needs model id. |
| `model.revision` | `20260115` | Catches silent model rev drift. |
| `prompt.template_id` | `u02-intake-sys` | Join to prompt artifact store. |
| `prompt.template_semver` | `3.2.0` | Prompt pin. |
| `prompt.rendered_sha256` | `6f1b…c9a2` | Detects variable drift. |
| `retriever.index_id` | `u02-contracts-v7` | Retriever pin. |
| `retriever.snapshot_id` | `snap-2026-06-03T22-11` | Catches reindex. |
| `retriever.hit_ids[]` | `[doc:841#p3, …]` | Lets faithful replay reuse hits. |
| `tool.<name>.semver` | `search_cases=4.1.0` | Tool pin. |
| `tool.<name>.schema_sha256` | `aa11…ff00` | Schema pin. |
| `guardrail.bundle_id` | `u02-guardrails@5.0.1` | Guardrail pin. |
| `eval.bundle_id` | `u02-eval@1.7.0` | Eval pin. |
| `code.sha` | `d4f29ab8` | Service code pin. |
| `request.seed` | `1719400000` | Determinism anchor if supported. |
| `request.id` | ULID | Correlation. |

Payloads (prompt, retrieved chunks, tool arguments and outputs,
model response) are written to an **object store** keyed by
`trace_id`, referenced from the span by object URL. Three reasons
for payload-out-of-span:

1. Spans must stay small (tracing backends cap attributes).
2. PII handling needs a separate retention/redaction lifecycle.
3. Payloads are the heavy input to replay and need streamable
   reads.

Retention and PII handling (contract with mod-108 exercise-04
data contract):

- Traces (span data) retained per the pilot's logging retention
  (typical 90–400 days; regulated pilots often longer).
- Payloads live in the customer's region and under their key
  (BYOK if contracted); redaction for tenant-specified PII
  categories applied at capture; rotation key set by customer.
- Replay harness requires read access to both; air-gapped pilots
  (U-03) read from the customer's in-cluster object store with
  no external calls.

For regulated pilots, the EU AI Act's record-keeping requirement
for high-risk systems applies and sets a floor on trace
retention. <!-- needs-research: confirm the exact EU AI Act
article for automatic logging of events / record-keeping
obligations for high-risk AI systems -->

### 2.7 Worked example — U-02 regression replay

**Incident.** On 2026-06-10, U-02's reviewer flags that a
contract-intake response citing "Clause 14.2 — indemnification
cap" is wrong — the correct citation is 14.5. The user reported
the issue via the exercise-05 admin dashboard; the dashboard's
"report issue" flow attached `trace_id = 01HXXK…NM`.

**Step 1 — pin lookup.**

```bash
$ replay inspect 01HXXK...NM
trace_id:    01HXXK...NM
tenant:      u02
release:     rel-00147
model:       anthropic/claude-sonnet-4-7@20260115
prompt:      u02-intake-sys@3.2.0   rendered_sha256 6f1b...c9a2
retriever:   u02-contracts-v7@snap-2026-06-03T22-11
tools:       search_cases@4.1.0, draft_memo@2.0.2
guardrails:  u02-guardrails@5.0.1
eval:        u02-eval@1.7.0
code_sha:    d4f29ab8
```

**Step 2 — faithful replay against the same release.**

```bash
$ replay run 01HXXK...NM \
    --against rel-00147 \
    --mode faithful \
    --samples 10
```

Result:

- 7/10 samples still cite 14.2 (reproduces the regression).
- 3/10 cite 14.5.
- Judge from `eval_pin` scores faithfulness 0.62 (threshold
  0.85) → fails.

**Step 3 — reconstructed replay against release N-1.**

```bash
$ replay run 01HXXK...NM \
    --against rel-00146 \
    --mode reconstructed \
    --samples 10
```

Result:

- 10/10 samples cite 14.5.
- Judge scores faithfulness 0.94 → passes.

**Step 4 — localise.** Diff `rel-00146 → rel-00147` pins. The
only delta is `retriever.snapshot_id` (new embedding of an
updated contract set) and `retriever.reranker.revision`. Run a
**reconstructed** replay against `rel-00147` but with the
reranker swapped to the N-1 revision:

```bash
$ replay run 01HXXK...NM \
    --against rel-00147 \
    --mode reconstructed \
    --override reranker.revision=20250815 \
    --samples 10
```

Result: 9/10 cite 14.5 → the regression is isolated to the new
reranker revision, not the new index snapshot.

**Step 5 — remediation.** FDE opens a change ticket to cut
`rel-00148` pinning the reranker back. exercise-02 flag plan is
to canary at 5% → 25% → 100% per exercise-03. The replay
report, the pin diff, and the judge scores attach to the change
ticket as audit evidence.

**Step 6 — customer explanation.** The admin dashboard
(exercise-05) shows the user a resolution note: "The citation
reflected a retriever reranker update introduced on 2026-06-04.
It has been reverted in release rel-00148 (canary started
2026-06-11)." The report trace id is linked so the customer's
SME can see the full chain.

### 2.8 Replay use cases (why the harness earns its complexity)

- **Post-incident replay** — §2.7 is the canonical case.
- **Pre-promotion regression replay** — part of the promotion
  path (§2.4 step 3). Replay last K traces against the staged
  release; block promotion if the judge regresses beyond the
  release's tolerated delta.
- **Auditability for regulated pilots** — EU AI Act high-risk
  record-keeping; auditors ask "show me the exact system that
  produced record X on date Y, and replay it." The harness is
  the demonstration.
  <!-- needs-research: confirm the exact EU AI Act article for
  record-keeping / event logging for high-risk AI systems -->
- **Eval-gated CI** — mod-107 gates on the `eval_pin` bundle;
  replays run in CI against a corpus of frozen traces to detect
  regressions before a release is cut.
- **Customer-facing "why did the model do this"** — exercise-05
  dashboard links each user-reported issue to its replay report;
  the customer-side SME sees the pinned stack, the retrieval
  hits, the tool calls, and the judge verdict.
- **Differential debugging** — faithful vs reconstructed replays
  localise a regression to model vs pipeline.
- **Model vendor change** — swap `model_pins.primary` and replay
  against a saved trace corpus to produce a quantitative
  acceptance report.

### 2.9 Air-gapped considerations (U-03)

The harness must run with zero external dependencies.

- Model artifacts: either on-prem model server (`provider` is a
  local endpoint) or a signed container image delivered via the
  customer's pull-through registry. The `revision` pin is the
  **container digest**, not an opaque vendor string.
- Retriever: the index snapshot lives in the customer's object
  store (e.g., in-cluster MinIO). Snapshot restores are tested
  during the mod-108 exercise-01 DR exercise.
- Tool impls: tool containers also pinned by digest, pulled from
  the customer registry.
- Evaluator judge: in air-gapped deployments, the judge is either
  an on-prem model or a deterministic rubric scorer; the choice
  is itself a pin (`eval_pin.judge_model_*`).
- Trace store: OTel collector → on-prem backend (e.g., Tempo /
  Jaeger) and on-prem object store for payloads. No vendor
  exfiltration.

The replay CLI is distributed as a single static binary alongside
the service and expects the three stores (trace, release,
artifact) to resolve via in-cluster DNS.

### 2.10 Anti-patterns to avoid (checklist)

- Pinning only the model; prompt free-floats → **prompt drift**
  silently rewrites behaviour.
- Implicit retriever version ("we re-index nightly") → **reindex
  rewrites history**; yesterday's answer cannot be reproduced.
- Replay that transparently re-fetches live retrieval → claims to
  be replay, is actually a rerun.
- Eval config not pinned → **CI gates irreproducible**; a release
  that passed yesterday cannot be re-verified.
- Tenant pin stored only in process memory → restart loses
  identity; another instance disagrees on what tenant is on.
- Pin set stored in a mutable record (overwrites allowed) → audit
  story collapses; releases must be append-only / immutable.
- Rollback that **deletes** the prior release's pins instead of
  flipping a state → prior state is not replayable.
- Determinism faked by setting temperature=0 without labelling
  the report → different system, hidden caveat.
- Treating `superseded` releases as garbage-collectable → breaks
  the legal replay window.
- Trace redaction so aggressive the prompt is unrecoverable →
  replay impossible; align redaction policy with the data
  contract (mod-108 exercise-04) so replayable fields survive
  under BYOK.

## 3. Validation steps

Before the versioning + replay workflow is customer-ready:

1. **Full pin set populated.** For each active release, every
   field in §2.3 is non-empty — especially `model.revision`,
   `retriever.snapshot_id`, `eval_pin`, and `code_sha`.
2. **Tenant lookup is deterministic.** `SELECT release_id FROM
   tenant_releases WHERE tenant_id = :t AND :ts BETWEEN
   effective_from AND COALESCE(effective_to, 'infinity')` returns
   exactly one row.
3. **Faithful replay reproduces a known trace.** Pick a sample
   trace from last week; faithful replay matches within the
   judge's threshold (seed or N=10 distribution).
4. **Reconstructed replay reproduces a known trace.** Same
   trace, reconstructed mode, same acceptance.
5. **Retriever snapshot restores.** `retriever.snapshot_id` from
   a 30-day-old release can be reloaded and returns the same
   top-k for the captured query.
6. **OTel attributes present on every production span.** Sample
   100 random spans; every one has `tenant.id`, `release.id`,
   `model.revision`, `retriever.snapshot_id`, `prompt.rendered_sha256`.
7. **Payload store round-trips.** For each sampled trace the
   payload object resolves and is readable under the harness's
   service account.
8. **Pre-promotion replay gate is enforced in CI.** A synthetic
   regression injected into a staged release blocks promotion;
   removing it unblocks.
9. **Rollback is a state transition, not a delete.** Prior
   release row is still readable and still replayable post-rollback.
10. **Air-gapped mode works.** Run the harness on a disconnected
    VM; it resolves trace, release, and artifact stores
    in-cluster and completes a replay with no DNS to public
    model vendors.
11. **Retention honours the data contract.** Trace retention
    matches the pilot's data contract (mod-108 exercise-04)
    floor; EU AI Act record-keeping floor also met for regulated
    pilots.
12. **Dashboard link resolves end-to-end.** From exercise-05
    admin dashboard, "replay this trace" lands on the report
    page and completes within the expected SLA.

## 4. Rubric / review checklist

Score 0–2 per dimension. 12/16 passes before customer delivery.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Completeness of pin set | Model only | Model + prompt | Full §2.3 set including eval and code SHA |
| Replay faithfulness | Rerun against live | Faithful only | Faithful + reconstructed, both demonstrated |
| Trace schema | Ad-hoc attributes | Some OTel attrs | OTel per §2.6 + object-store payloads |
| Audit trail | In-memory | Table only | Append-only table + Git-tracked YAML |
| Rollback mechanics | Delete | Flag flip | State transition on immutable records |
| Evaluator-config pinning | Not pinned | Bundle id | Bundle id + judge model + thresholds |
| Integration with flags (ex-02) | Separate | Loose link | Flag values frozen into release at cut |
| Integration with canary (ex-03) | Separate | Loose link | Release status machine includes canary stage |
| Customer-facing explainability | None | Internal only | Dashboard link per user-reported issue |
| Nondeterminism handling | Ignored | Temperature=0 silently | Seed or N-sample distribution, labelled |
| PII / data-contract alignment | Payloads leaked | Redacted only | Redaction + BYOK + residency honoured |
| Air-gapped runnable | Needs vendor API | Partial | Fully in-cluster, static binary |
| Pre-promotion replay gate | Manual | Advisory | Enforced in CI; blocks promotion |
| Regulated-pilot retention | Default | Pilot-specific | EU AI Act record-keeping floor met |
| Rollback replayability | Prior release gone | Partial | Superseded releases remain replayable |
| Localisation workflow | None | Manual diff | Faithful-vs-reconstructed + pin-override replay |

## 5. Common mistakes

- **Pinning only the model.** The model is one of eight
  artifacts in the release; drift on any of the other seven
  produces the same symptoms and the same unexplainable
  regressions.
- **Implicit retriever versioning.** "The index is reindexed
  nightly" means every replay older than today is a lie. Snapshot
  the index and reference the snapshot id.
- **Replay that silently re-fetches live retrieval.** The code
  path looks the same; the output is contaminated with today's
  retriever. Faithful mode must reuse captured hits.
- **Non-reproducible evaluator config.** If the judge model or
  rubric drifts, "passing eval" is not a fact, it's a mood.
- **Tenant pin stored only in memory.** Lose a pod, lose the
  identity. The pin must be read-after-write from a store, not
  cached-only.
- **Rollback by delete.** Deleting the prior release's pins makes
  the audit trail lie about what tenants ran on. Rollback is a
  state transition; prior releases must remain replayable.
- **Hash the prompt template, not the rendered prompt.** A
  variable-default change changes the rendered prompt but not the
  template. Hash what the model actually saw.
- **Flags not frozen at release cut.** If flag values keep
  flipping during a canary, a release is actually many releases
  and the replay has no ground truth.
- **Treating temperature=0 as replay determinism.** A different
  temperature is a different system. Use seed if available;
  otherwise measure distribution.
- **Trace payloads kept in the span.** Backends truncate large
  attributes and lose exactly the content replay needs. Put
  payloads in object storage and reference by URL.
- **Over-redaction destroys replay.** Redaction must align with
  the data contract (mod-108 exercise-04) so the replayable
  fields survive; otherwise the harness is decorative.
- **Skipping air-gapped mode.** A harness that only works against
  vendor endpoints cannot be used inside the pilots that need it
  most (U-03).

## 6. References

- **OpenTelemetry — Traces.** Authoritative source for span /
  attribute conventions used in the trace schema (§2.6).
  <https://opentelemetry.io/docs/concepts/signals/traces/>
- **OpenTelemetry — Semantic Conventions.** The base for tenant
  and model attribute naming; extend with the AI-specific
  attributes enumerated in §2.6.
  <https://opentelemetry.io/docs/specs/semconv/>
- **NIST AI Risk Management Framework.** The Measure and Manage
  functions underpin reproducibility, incident replay, and
  post-deployment monitoring that this exercise implements.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **NIST AI 600-1 — Generative AI Profile.** GenAI-specific risks
  (provenance, confabulation, value chain) that reinforce the
  requirement to pin model revision, retriever snapshot, and
  tool versions.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- **OWASP Machine Learning Security Top 10.** The reproducibility
  and model-supply-chain categories motivate the pin-set
  completeness argument in §2.2.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Techniques involving model/retriever
  tampering; replay is the operational response to detect them
  after the fact.
  <https://atlas.mitre.org/>
- **EU AI Act — record-keeping / automatic event logging for
  high-risk AI systems.** Sets the floor for trace retention and
  the auditability requirement replay satisfies.
  <!-- needs-research: confirm the exact EU AI Act article
  number for automatic logging of events over the lifetime of a
  high-risk AI system -->
- Companion exercises in mod-109: exercise-01 (deployment-mode
  decision — SaaS / VPC / on-prem / air-gapped, which bounds the
  replay harness's deployment footprint), exercise-02 (feature
  flags — the frozen-flag set in `flags_resolved_at_release`),
  exercise-03 (canary / shadow / A/B — the status machine's
  canary stage and traffic split), exercise-05 (customer admin
  dashboard — the "replay this trace" surface for user-reported
  issues).
- Companion modules: mod-104 (gateway / model runtime that emits
  `model.*` attributes), mod-105 (retriever that emits
  `retriever.*` attributes and owns index snapshots), mod-106
  (agents/tools that emit `tool.*` attributes and HITL spans),
  mod-107 (eval-gated CI/CD; the `eval_pin` bundle and judge
  live here), mod-108 exercise-01 (evidence packet; replay
  reports are an audit artifact), mod-108 exercise-04 (data
  contract; residency, retention, BYOK constraints on trace and
  payload storage), mod-110 (observability; OTel backend, log
  retention, on-call linkage from alert to replay).
- VeriSwarm release and replay console (practitioner
  implementation example of a per-tenant release YAML, OTel-based
  trace capture, and a replay CLI): <https://veriswarm.ai>.

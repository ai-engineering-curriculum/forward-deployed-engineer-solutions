# exercise-02 — Feature-Flag Strategy for an LLM Product (LaunchDarkly / Statsig / Unleash) · Reference Solution

## 1. Solution overview

The deliverable has three parts:

1. A **flag taxonomy** tuned to LLM products — not just release
   flags, but model-version pins, prompt-version pins, tool-call
   kill-switches, cost-shedding flags, and per-tenant entitlement
   flags.
2. A **flag registry** (yaml / json) that every service reads as
   the single source of truth: owner, type, default, targeting
   rules, rollout percentage, dependencies, expiry, and a
   "kill-switch of last resort" marker.
3. A **vendor decision + integration pattern**: a side-by-side
   comparison of LaunchDarkly, Statsig, and Unleash plus a
   vendor-neutral **OpenFeature** abstraction so the application
   code does not pin to any one SDK.

Three principles separate a defensible flag strategy from "we
added `if ff.is_enabled(...)` everywhere":

1. **Release flags and experiment flags are different objects.**
   They have different owners, review cadences, and lifetimes.
   Conflating them is how flag sprawl begins.
2. **A kill-switch is a change-management control, not a toggle.**
   Flipping a kill-switch in prod is a change event that belongs
   in the SOC 2 change-management evidence (see mod-108
   exercise-01). Four-eyes on flip, immutable audit log, and
   written runbook linkage are mandatory, not optional.
3. **LLM apps need flags ordinary web apps do not.** Model
   versions, system prompts, tool allow-lists, retrieval index
   pins, and cost-shedding ladders are flag-shaped because they
   change more often than code, are per-tenant, and need instant
   rollback.

> This exercise builds the **flag plane**. It is the control
> surface the rollout mechanics (exercise-03), per-tenant
> versioning and replay (exercise-04), and customer-facing admin
> dashboards (exercise-05) all consume. It is distinct from the
> deployment-mode decision (exercise-01) because the flag plane
> must work identically across SaaS, VPC, and air-gapped
> deployments — in air-gapped mode, the flag store is
> customer-hosted but the taxonomy and registry are unchanged.

The reference vendors below are cited from their official docs.
OpenFeature is the CNCF vendor-neutral specification used to keep
application code off any single vendor's SDK; see
<https://openfeature.dev/>.

## 2. Worked answer and implementation

### 2.1 Why LLM apps need more than ordinary release flags

Ordinary web apps use flags to ring out code changes. LLM apps
have four additional surfaces that change independently of code
and therefore need their own flag lineage:

1. **Model version.** The served foundation model
   (name + version + provider region) changes on vendor
   roadmaps, failover, and per-tenant contracts. A model swap
   is a behavior change even when the code is byte-identical.
2. **System prompt / prompt template version.** Prompt edits ship
   between code releases and are the most common cause of
   behavior drift. They must be version-pinned per tenant and per
   feature, with instant rollback.
3. **Tool / retrieval allow-list.** Agentic tools, outbound HTTP
   egress, SQL writes, and retrieval sources are safety-critical.
   A flag disabling a specific tool call must reach every running
   process in seconds.
4. **Cost and rate-limit shedding.** When the upstream model API
   is slow, expensive, or throttled, the product should degrade
   to a cheaper model or truncate context *by policy*, not by
   accident.

None of these fit cleanly in "release flag" semantics. Three of
the four are **permanent operational levers** that outlive any
rollout. Treating them as temporary release flags is how you end
up with a 300-item flag list and no idea which are safe to delete.

### 2.2 Flag taxonomy

Six flag types. Every flag must declare exactly one type. The
type drives review cadence, approval chain, and expected lifetime.

| Type | Lifetime | Approver for prod flip | Example |
|---|---|---|---|
| `release` | Short (hours–weeks) | Feature owner | `new_summarizer_ui_v2` |
| `experiment` | Fixed experiment window | Experimentation lead | `prompt_variant_ab_q1` |
| `permission` / `entitlement` | Long (tied to contract) | Account owner | `tenant_has_pro_tools` |
| `ops_kill_switch` | Permanent | Two owners (four-eyes); on-call can flip | `disable_tool_send_email` |
| `cost_control` | Permanent | SRE / FinOps | `shed_to_cheaper_model_under_load` |
| `version_pin` | Long, per-tenant | Change-management board | `model_version_pin`, `system_prompt_version_pin` |

A release flag has an expiry date on creation. An ops kill-switch
does not. Mixing those lifetimes in one flag is the single most
common anti-pattern (see §5).

### 2.3 The flag registry (single source of truth)

Every flag is defined once in a version-controlled registry file
that the deploy pipeline syncs to the vendor via API. Application
code reads the flag at runtime through OpenFeature; the registry
is what the governance process reviews. Representative schema:

```yaml
# flags/registry.yaml
version: 2
flags:
  - name: model_version_pin
    type: version_pin
    owner: fde-platform@example.com
    description: >
      Per-tenant pin of foundation model identifier.
      Default "stable" tier; override per tenant on contract.
    value_type: string
    default: "stable-2026-11"
    targeting:
      - rule: tenant_id in ["acme", "globex"]
        value: "stable-2026-11"
      - rule: tenant_id == "beta-partner-01"
        value: "preview-2026-12"
    rollout_percentage: null       # version pin is categorical, not %
    expiry: null                   # permanent lever
    kill_switch_of_last_resort: false
    depends_on: []
    change_management_class: standard
    audit_required: true

  - name: canary_new_retriever
    type: release
    owner: retrieval-team@example.com
    description: Canary the v2 retriever stack behind a ring rollout.
    value_type: boolean
    default: false
    targeting:
      - rule: tenant_id in canary_ring_1
        value: true
      - rule: tenant_id in canary_ring_2
        value: true   # flipped only after ring_1 bakes
    rollout_percentage: 10         # 10% of eligible users in enabled rings
    expiry: 2027-02-01             # must be removed or promoted by then
    kill_switch_of_last_resort: false
    depends_on: []
    change_management_class: standard
    audit_required: true

  - name: disable_tool_send_email
    type: ops_kill_switch
    owner: platform-oncall@example.com
    description: >
      Hard-disable the send_email tool call across all agents.
      Flip to true during incident; flip back only after RCA sign-off.
    value_type: boolean
    default: false                 # "off" means the kill-switch is NOT engaged
    targeting: []                  # global by design
    rollout_percentage: null
    expiry: null                   # permanent operational lever
    kill_switch_of_last_resort: true
    depends_on: []
    change_management_class: emergency
    audit_required: true
    four_eyes_required: true

  - name: shed_to_cheaper_model_under_load
    type: cost_control
    owner: sre@example.com
    description: >
      When upstream model p95 latency > SLO or spend burn > budget,
      degrade to a smaller model with shorter context.
    value_type: string
    default: "off"                 # "off" | "warn" | "degrade"
    targeting:
      - rule: tenant_tier == "free"
        value: "degrade"
      - rule: tenant_tier == "enterprise"
        value: "warn"              # notify but do not degrade without consent
    rollout_percentage: null
    expiry: null
    kill_switch_of_last_resort: false
    depends_on: [model_version_pin]
    change_management_class: standard
    audit_required: true

  - name: tenant_has_agentic_write_tools
    type: permission
    owner: accounts@example.com
    description: >
      Entitlement flag — gates whether the agent may use any
      write-capable tool. Tied to signed contract + HITL design
      (mod-106 exercise-03).
    value_type: boolean
    default: false
    targeting:
      - rule: tenant_id in signed_write_tools_tenants
        value: true
    rollout_percentage: null
    expiry: null
    kill_switch_of_last_resort: false
    depends_on: []
    change_management_class: standard
    audit_required: true
    note: >
      This is an entitlement, NOT authorization. Authorization is
      enforced in the tool-invocation layer; the flag only gates
      feature availability. See §5 anti-pattern "flag-based auth."
```

Fields worth calling out:

- `change_management_class` maps directly to the SOC 2 CC8 change
  types (`standard`, `normal`, `emergency`) referenced in mod-108
  exercise-01. The registry entry is the artifact the auditor
  reads.
- `kill_switch_of_last_resort: true` means the flag has a
  published runbook entry and on-call authority to flip. All
  such flags must appear in the ops runbook (mod-110).
- `expiry` is mandatory for `release` and `experiment` flags.
  Registry CI fails if these have `expiry: null`.
- `depends_on` is a declared dependency. CI validates there are
  no cycles and that target rules are evaluated consistently
  (same bucketing key) across dependent flags.

### 2.4 Worked flag examples

#### (a) Per-tenant model-version flag

`model_version_pin` above. The flag returns a string
(`stable-2026-11`, `preview-2026-12`, etc.). The model gateway
reads the flag per request using the resolved `tenant_id` as the
evaluation context. Rotation of the "stable" tier itself is a
change-managed update to the registry default — not a silent
vendor upgrade. The pattern composes with per-tenant versioning
(exercise-04): the flag resolves the identifier, the registry
resolves the artifact.

#### (b) Canary rollout flag with ring-based targeting

Rings are explicit:

```yaml
segments:
  - name: canary_ring_0_internal
    description: Vendor employees + designated test tenants.
    rule: tenant_id in ["internal-dogfood", "qa-synth"]
  - name: canary_ring_1
    description: Opted-in friendly design partners.
    rule: tenant_id in ["acme", "initech"]
  - name: canary_ring_2
    description: Broader tier-2 enterprise tenants.
    rule: tenant_id in canary_ring_2_list
  - name: ga
    description: All remaining eligible tenants.
    rule: default
```

The `canary_new_retriever` flag advances ring-by-ring, each ring
"baked" for the dwell time specified by exercise-03's canary
mechanics. Bucketing uses a **consistent hash on `tenant_id`**
(not user id, not request id) so a tenant's cohort is stable
across services and across restarts. Consistent bucketing is a
first-class SDK feature in LaunchDarkly, Statsig, and Unleash;
regardless of vendor, pick one hash input and use it everywhere.

#### (c) Operational kill-switch on an outbound tool call

`disable_tool_send_email` above. Three design properties matter:

1. The tool-invocation layer reads the flag **before** every
   attempted call, with a cache TTL small enough to meet the
   incident SLO (seconds, not minutes).
2. The flag is **fail-safe**: on SDK error the tool call is
   blocked, not allowed. Default-closed under failure is the
   opposite of a release flag's fail-open default.
3. Flip events emit a signed audit record: who, when, from what
   source (console / CLI / API), reason code, linked incident
   ticket. Four-eyes is enforced by the vendor's approval
   workflow where available (see §2.5).

#### (d) Cost-shedding flag that degrades under load

`shed_to_cheaper_model_under_load` above returns one of
`off|warn|degrade`. The model gateway inspects the value per
request and, when `degrade`, substitutes a cheaper model and
shorter context window. Pairing rules:

- Shedding never engages silently for `enterprise` tenants
  whose contract pins a specific model — the flag resolves to
  `warn` for them and the gateway emits an SRE alert instead
  of degrading. Silent degradation is a contract breach, not a
  feature.
- Shedding is bounded by the `model_version_pin` flag's
  dependency — the degraded target is a declared alternate, not
  an arbitrary model.

### 2.5 Vendor comparison: LaunchDarkly, Statsig, Unleash

This comparison is a decision input, not a ranking. Every
practitioner feature below should be re-verified against the
vendor's current docs at pilot signoff.

| Dimension | LaunchDarkly | Statsig | Unleash |
|---|---|---|---|
| Hosting model | SaaS; Relay Proxy / Private Cloud options <https://docs.launchdarkly.com/home/relay-proxy> | SaaS; on-prem option documented <https://docs.statsig.com/> | Open source (Apache-2.0) + SaaS; self-host supported <http://web.archive.org/web/20251128152431/https://docs.getunleash.io/understanding-unleash/hosting-options> |
| Server + client SDKs | Broad language coverage <https://docs.launchdarkly.com/sdk> | Broad language coverage <https://docs.statsig.com/sdk-overview> | Broad language coverage <https://docs.getunleash.io/reference/sdks> |
| Server-side evaluation | Supported <https://docs.launchdarkly.com/sdk/concepts/client-side-server-side> | Supported <https://docs.statsig.com/server/introduction> | Supported <https://docs.getunleash.io/reference/sdks#server-side-sdks> |
| Client-side evaluation with bootstrap | Supported <https://docs.launchdarkly.com/sdk/concepts/client-side-server-side> | Supported <https://docs.statsig.com/client/introduction> | Frontend SDK + Edge/Proxy <https://docs.getunleash.io/reference/front-end-api> |
| Consistent bucketing / sticky assignment | Rule and percentage rollout with bucketing key <https://docs.launchdarkly.com/home/flags/targeting> | Sticky bucketing documented <https://docs.statsig.com/experiments-plus/sticky-bucketing> | Stickiness parameter on gradual rollout strategy <https://docs.getunleash.io/reference/activation-strategies#stickiness> |
| Built-in experimentation | First-class product <https://docs.launchdarkly.com/home/experimentation> | First-class product; stats engine documented <https://docs.statsig.com/experiments-plus/overview> | Experimentation documented (impression + variant data; integrates with external analytics) <https://docs.getunleash.io/reference/experimentation> |
| Approvals / change workflow | Approvals / scheduled changes documented <https://docs.launchdarkly.com/home/releases/approvals> | Reviews / approval workflow documented <https://docs.statsig.com/console/project-settings#reviews> | Change requests feature in Enterprise <https://docs.getunleash.io/reference/change-requests> |
| Audit log | Audit log documented <https://docs.launchdarkly.com/home/account/audit-log> | Audit log API documented; scope and retention not published — confirm with vendor at pilot signoff <https://docs.statsig.com/console-api/audit-logs> | Event log documented <https://docs.getunleash.io/reference/events> |
| Flag-cleanup tooling | `code-refs` finds flag references in source <https://docs.launchdarkly.com/home/observability/code-references> | Permanent/Stale gate tagging + email/Slack reminders <https://docs.statsig.com/feature-flags/permanent-and-stale-gates> | Flag health / stale tagging in UI <https://docs.getunleash.io/reference/technical-debt> |
| OpenFeature provider | Official provider <https://openfeature.dev/ecosystem?instant_search%5BrefinementList%5D%5Bcategory%5D%5B0%5D=Provider> | Official provider <https://openfeature.dev/ecosystem?instant_search%5BrefinementList%5D%5Bcategory%5D%5B0%5D=Provider> | Official provider <https://openfeature.dev/ecosystem?instant_search%5BrefinementList%5D%5Bcategory%5D%5B0%5D=Provider> |
| Pricing posture | Commercial SaaS; tiered plans with enterprise quoted via sales — confirm current tiers at pilot signoff <https://launchdarkly.com/pricing/> | Commercial SaaS with a documented free tier; enterprise quoted via sales — confirm current tiers at pilot signoff <https://www.statsig.com/pricing> | Open-source free (self-host); paid Cloud / Enterprise tiers — confirm current tiers at pilot signoff <https://www.getunleash.io/pricing> |

Decision shortcuts (not rankings — pilot context decides):

- **Air-gapped / VPC-only customer.** Unleash self-host is the
  default because the server is open source and runs in the
  customer's network. LaunchDarkly Relay Proxy and Statsig
  on-prem are possible but add vendor dependence inside the
  customer boundary.
- **Experimentation-heavy product with a stats team.** Statsig
  ships a documented stats engine; LaunchDarkly has
  Experimentation; Unleash typically integrates to an external
  metrics tool.
- **Strict change-management customer (SOC 2 / FedRAMP posture).**
  All three support audit logs and some form of approvals; the
  requirement is less "which vendor" and more "which workflow
  are we bound to in the registry" — see §2.6.
- **Cost-sensitive early-stage pilot.** Unleash OSS has a
  concrete self-host path; the trade-off is operating the
  server yourself.

### 2.6 OpenFeature as the vendor-neutral abstraction

Application code must not import the LaunchDarkly / Statsig /
Unleash SDK directly. It imports **OpenFeature** and the chosen
vendor is wired in as a **provider** at process start. This keeps
the vendor swap boundary thin.

OpenFeature is the CNCF vendor-neutral feature-flag specification:
<https://openfeature.dev/specification/>. Providers for
LaunchDarkly, Statsig, and Unleash are listed on the OpenFeature
ecosystem page cited above.

Minimal Python sketch (illustrative):

```python
# app/flags.py
from openfeature import api
from openfeature.evaluation_context import EvaluationContext

# Provider is chosen once, at startup, from env/config.
# e.g., LaunchDarkly provider, Statsig provider, or Unleash provider.
api.set_provider(load_configured_provider())

client = api.get_client("llm-product")

def model_for(tenant_id: str, user_id: str, feature: str) -> str:
    ctx = EvaluationContext(
        targeting_key=tenant_id,
        attributes={"user_id": user_id, "feature": feature},
    )
    return client.get_string_value(
        flag_key="model_version_pin",
        default_value="stable-2026-11",
        evaluation_context=ctx,
    )

def tool_allowed(tool_name: str, tenant_id: str) -> bool:
    ctx = EvaluationContext(
        targeting_key=tenant_id,
        attributes={"tool_name": tool_name},
    )
    # Default-closed for kill-switches: if SDK fails, assume engaged.
    engaged = client.get_boolean_value(
        flag_key=f"disable_tool_{tool_name}",
        default_value=True,                   # fail-safe
        evaluation_context=ctx,
    )
    return not engaged
```

Two patterns baked in:

1. **`targeting_key = tenant_id`** across the product. Consistent
   bucketing depends on a single key; switching keys between
   flags (sometimes `user_id`, sometimes `session_id`) is how you
   end up with a tenant on two sides of the same rollout
   simultaneously.
2. **Default values are the safe path**, not the feature path.
   For kill-switches the default is "engaged"; for release flags
   the default is "off." The default is the value the code
   returns when the flag plane is unreachable.

### 2.7 Governance and change management

The following rules are enforced by the registry CI and by the
vendor's approval workflow where available:

- **Who can create a flag.** Any engineer, via PR to the
  registry. CI validates schema, forbids `expiry: null` for
  `release` and `experiment` flags, and requires a declared
  owner.
- **Who can flip a flag in prod.**
  - `release`, `experiment`, `permission`, `cost_control`,
    `version_pin`: the owner or an approver on the owning team,
    recorded via the vendor's approval workflow.
  - `ops_kill_switch`: on-call may flip to engage during an
    incident (emergency change). Flipping back to disengaged
    requires **four-eyes**: two named approvers, incident
    retrospective linked, RCA sign-off before disengage.
- **Four-eyes on kill-switches.** Enforced in the vendor
  workflow where supported (e.g., LaunchDarkly Approvals,
  Unleash Change Requests). Where the vendor cannot enforce it
  natively, the registry CI enforces it on the PR that changes
  the flag default or runbook entry.
- **SOC 2 change-management implications.** Every flag flip in
  prod is a change event (CC8 Change Management). The vendor
  audit log is the artifact; the registry commit is the
  pre-approval record. This chain is what mod-108 exercise-01
  CC8 answers point at.
- **Flag cleanup SLA.**
  - `release` flags: remove within 30 days after reaching GA.
  - `experiment` flags: remove within 14 days after experiment
    readout.
  - Permanent flags (`ops_kill_switch`, `cost_control`,
    `version_pin`, `permission`): reviewed quarterly; stale
    permanent flags that have not been flipped in >12 months
    are candidates for retirement, not automatic removals.

A weekly job (or the vendor's stale-flag report) lists registry
entries whose `expiry` has passed and files a cleanup ticket.
Expired-but-still-present flags are a rubric fail.

### 2.8 Integration with other exercises

- **Rollout mechanics (exercise-03).** Canary, shadow, and A/B
  rollouts for LLM features all consume the flag plane. The
  canary flag's ring definitions in §2.4 are the same rings
  used by that exercise's dwell-time mechanics.
- **Per-tenant versioning (exercise-04).** The `model_version_pin`
  and (analogous) `system_prompt_version_pin` flags are the
  resolution layer. The artifact store is exercise-04's concern;
  which artifact a tenant sees today is this exercise's concern.
- **Deployment mode (exercise-01).** In VPC and air-gapped
  deployments, the flag server runs inside the customer's
  boundary. The registry format and governance do not change;
  only the endpoint and the audit-log sink move.
- **Admin dashboards (exercise-05).** Customer-facing admin
  surfaces let the customer see — and in bounded cases, flip —
  entitlement and preference flags. Surface only what the
  governance model allows a customer admin to touch; never
  expose kill-switches to customers.
- **mod-108 exercise-01 (SOC 2).** The flag registry + vendor
  audit log is the evidence that answers CC8 Change Management
  for feature-level changes.

### 2.9 Testing flags

A flag plane is only as safe as its tests. Required test shapes:

- **Deterministic unit tests** use an in-memory OpenFeature
  provider with pinned values. No vendor SDK in unit tests.
- **Local overrides.** Developers set flag values via env or a
  local YAML read by a dev provider — never by poking the real
  vendor's dev environment.
- **Snapshot tests** on resolved flag values for representative
  tenant IDs and contexts, so a targeting-rule change surfaces
  as a diff.
- **Offline evaluation.** The SDK's bootstrap / rules file is
  shipped to CI and air-gapped environments; the application
  can evaluate flags without network access. Each vendor
  supports some form of offline bootstrap — check their docs
  for the specific mechanism.
- **Replay tests** (ties to exercise-04): given a historical
  request plus the flag values at that time, reproduce the
  model + prompt + tools that were in effect. The flag plane
  must be queryable **as-of** a point in time, or the audit log
  must be sufficient to reconstruct it.
- **Game-days.** Scheduled drills that engage each
  `ops_kill_switch` in a staging tenant and verify the product
  degrades as designed. Failing to drill is how you discover at
  3am that the kill-switch was wired fail-open.

## 3. Validation steps

Before the flag plane is customer-ready:

1. **Every flag in the registry declares exactly one `type`,
   owner, default, and (for release/experiment) `expiry`.**
   Registry CI fails any flag without these.
2. **No application code imports a vendor SDK directly.** A
   repo-wide search for the vendor SDK symbol finds only the
   provider wiring at startup; everything else goes through
   OpenFeature.
3. **Kill-switches are fail-safe.** A chaos test that blocks
   outbound traffic to the flag vendor leaves kill-switches
   **engaged** and release flags **off**.
4. **Consistent bucketing.** Two services receiving the same
   `tenant_id` resolve the same cohort for a percentage rollout.
   A unit test asserts this for a representative set of tenant
   IDs.
5. **Four-eyes on kill-switch disengage is enforced.** A dry-run
   attempt by a single approver is rejected by the vendor's
   approval workflow or by the registry CI.
6. **Audit log captures every prod flip.** Each flip event in
   the vendor audit log includes actor, time, reason, and
   (where required) linked ticket/incident.
7. **Cleanup SLA is monitored.** A scheduled job lists `release`
   or `experiment` flags whose `expiry` is in the past;
   outstanding items are >0 only when accompanied by a filed
   cleanup ticket.
8. **Default values are safe.** Kill-switch defaults are
   `true` (engaged); release flag defaults are `false`; cost
   control defaults are `off`.
9. **Replay works.** A representative historical request can be
   re-played with the flag values that were in effect at the
   original time (ties to exercise-04).
10. **Air-gapped mode works.** A full integration run with no
    network access to the flag vendor still resolves flags
    correctly from bootstrap, and the audit log persists to the
    local sink.
11. **No flag gates authorization.** A targeted code review
    finds no case where a flag is the sole gate on a
    privileged action — authorization lives in the authz
    layer; flags gate feature availability only.
12. **Registry round-trips.** A dry-run sync from registry
    to vendor shows zero drift; a reverse diff (vendor to
    registry) is also zero. Drift in either direction is a
    governance incident.

## 4. Rubric / review checklist

Score 0–2 per dimension. 12/16 passes before customer delivery.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Flag taxonomy clarity | One bucket, "feature flag" | Release vs experiment separated | Six-type taxonomy with declared type per flag |
| Vendor-neutral abstraction | Vendor SDK imported everywhere | Partial wrapper | OpenFeature with provider wired at startup; no vendor SDK in app code |
| Audit / approvals | No approvals; log unused | Approvals on some flags | Approvals on all prod flips; audit log is SOC 2 CC8 evidence |
| Kill-switch hygiene | No kill-switches, or fail-open | Present but no four-eyes | Fail-safe, four-eyes on disengage, runbook linked |
| Experimentation vs release separation | Same flags do both | Partial separation | Separate `experiment` and `release` types with different owners |
| Cleanup discipline | No expiry; stale flags | Expiry set; manual cleanup | Expiry enforced; stale-flag job; SLA monitored |
| Cost controls | None | Manual degradation | `cost_control` flags with contract-aware targeting |
| LLM-specific coverage (model / prompt / tool / retrieval) | None of these flag types | 1–2 of the four | All four with `version_pin` and `ops_kill_switch` coverage |

Pass threshold: **12/16**, with no 0 in `vendor-neutral abstraction`,
`kill-switch hygiene`, or `LLM-specific coverage`.

## 5. Common mistakes

- **Permanent flags disguised as release flags.** An
  `ops_kill_switch` with `type: release` gets flagged by
  cleanup CI and either deleted or left in a half-broken
  state. Mis-typing is the root cause of flag sprawl.
- **Flag-based authorization.** `if ff.is_enabled("can_write"):`
  is not authz. A customer who manipulates their client
  identifier should not gain permissions. Authorization lives in
  the authz layer; the flag gates feature availability only.
- **Inconsistent bucketing keys across services.** Service A
  buckets on `user_id`, service B on `tenant_id`. The same
  tenant sees the new variant in one service and the old
  variant in another. Pick one key (usually `tenant_id`) and
  enforce it in the OpenFeature wrapper.
- **Fail-open kill-switches.** A kill-switch that defaults to
  "not engaged" when the SDK is unreachable is worse than no
  kill-switch — it is a documented control that silently fails.
  Kill-switch defaults are fail-safe.
- **Flag sprawl without a registry.** Flags created in the
  vendor UI never land in version control; the registry CI never
  sees them; the SOC 2 auditor can't trace the change. If it is
  not in the registry, it does not exist.
- **Invisible dependencies.** Flag B depends on flag A being on,
  but nothing declares this. A rollback of A breaks B silently.
  `depends_on` in the registry plus CI validation prevents
  cycles and surfaces the graph.
- **Flipping flags to ship bad prompts.** A prompt change that
  cannot survive the eval gate (mod-107) is shipped behind a
  flag "to be safe." Flags are not an eval substitute. The flag
  turns on a prompt that has already passed the eval gate.
- **Experiment flags with no expiry.** Experiments outlive
  their readout and become permanent "temporary" state. Every
  `experiment` flag has a hard expiry enforced by registry CI.
- **Kill-switches no one can find at 3am.** The flag exists but
  isn't in the runbook, isn't in the on-call playbook, and the
  on-call doesn't have access. Every `ops_kill_switch` has a
  runbook entry in mod-110 with the exact flip steps.
- **Vendor lock-in through SDK sprawl.** Three services each
  use a different vendor SDK pattern; swapping vendors becomes a
  rewrite. OpenFeature up front costs little; switching
  providers later costs a lot.
- **Treating the flag UI as change management.** Flipping a
  prod flag in the vendor console with no linked ticket,
  no reason code, and no reviewer is a change event with no
  evidence. The vendor audit log alone does not satisfy SOC 2
  CC8 without a documented process.
- **Exposing kill-switches to customers.** Customer admins see
  entitlement flags; they do not see or flip kill-switches.
  Blurring this is how a customer disables a safety control
  they did not understand.

## 6. References

- **OpenFeature (CNCF) — vendor-neutral feature-flag
  specification.** The abstraction layer used in §2.6 so
  application code is not pinned to any vendor SDK.
  <https://openfeature.dev/> and the specification at
  <https://openfeature.dev/specification/>.
- **OpenFeature ecosystem (providers for LaunchDarkly, Statsig,
  Unleash, and others).**
  <https://openfeature.dev/ecosystem>
- **LaunchDarkly documentation.** Targeting, approvals, audit
  log, and code references used in §2.5 and §2.7.
  <https://docs.launchdarkly.com/>
- **Statsig documentation.** SDK model, sticky bucketing,
  experimentation used in §2.5.
  <https://docs.statsig.com/>
- **Unleash documentation.** Open-source + hosted options,
  activation strategies, change requests, and event log used
  in §2.5 and §2.7.
  <https://docs.getunleash.io/>
- **NIST AI Risk Management Framework.** Govern / Map /
  Measure / Manage — the flag registry and kill-switch
  governance map to Govern and Manage subcategories.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10.** Several items
  (e.g., model skewing, output integrity) are mitigated in
  part by `version_pin` and `ops_kill_switch` flag types.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Referenced from mod-108 exercise-03; some
  ATLAS techniques are mitigated by tool and retrieval
  kill-switches defined here.
  <https://atlas.mitre.org/>
- **AICPA SOC 2 / Trust Services Criteria** (for the CC8
  Change Management linkage in §2.7).
  <https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services>
- Companion exercises in mod-109: exercise-01 (deployment
  mode — SaaS / VPC / on-prem / air-gapped), exercise-03
  (canary / shadow / A/B rollouts for LLM features that
  consume this flag plane), exercise-04 (per-tenant versioning
  and replay — the artifact store behind `version_pin` flags),
  exercise-05 (customer-side admin dashboards and SME
  training).
- Companion modules: mod-104 (gateway and model routing — the
  consumer of `model_version_pin`); mod-105 (retrieval
  sources — the consumer of retrieval kill-switches); mod-106
  (agentic tools and HITL — consumer of tool kill-switches
  and the entitlement flag for write-capable tools); mod-107
  (eval-gated CI/CD — the gate that must pass before a flag
  is turned on); mod-108 exercise-01 (SOC 2 evidence packet
  — the audit-log linkage); mod-110 (observability and
  on-call — the runbook home for kill-switches); mod-111
  (post-pilot change-management handoff).

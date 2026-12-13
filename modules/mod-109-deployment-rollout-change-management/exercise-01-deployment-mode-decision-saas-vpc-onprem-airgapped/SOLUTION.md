# exercise-01 — Deployment Mode Decision: SaaS / Dedicated VPC / On-Prem / Air-Gapped · Reference Solution

## 1. Solution overview

The deliverable is a **deployment-mode decision document** the
account team and the customer sign together before implementation
starts. It has three parts:

1. A **decision matrix** that maps customer constraints (data
   sensitivity, residency, network reachability, latency, update
   cadence, observability access, cost, incident-response model)
   to one of four deployment modes.
2. A **reference topology per mode** — where model inference lives,
   where retrieval and the vector store live, where logs and eval
   data land, how updates get in, and how telemetry gets out.
3. Three **worked customer archetypes** (U-01, U-02, U-03) that
   walk the matrix end-to-end so the framework is not abstract.

Three principles separate a defensible decision document from
"we offered SaaS and they asked for on-prem":

1. **The mode is derived from constraints, not from vendor
   preference.** If the decision matrix picks air-gapped and the
   vendor only ships SaaS, the pilot does not change mode — the
   pilot does not proceed.
2. **Each mode has a shared-responsibility split that is explicit
   before signing.** Moving left from SaaS to air-gapped shifts
   operational responsibility onto the customer; moving right
   shifts data custody onto the vendor. The RASCI is the artifact.
3. **Updates and telemetry are first-class design choices, not
   afterthoughts.** The update path (how new models, prompts, and
   code reach production) and the telemetry path (how metrics,
   logs, and eval signals reach the vendor) are different in every
   mode. Pick them at design time; retrofitting is expensive.

> This exercise is primarily a **design decision**. It produces
> the input every downstream exercise in mod-109 depends on:
> exercise-02 (feature-flag strategy) assumes a flag plane the
> mode can host; exercise-03 (canary / shadow / A-B rollouts)
> assumes a telemetry path and a traffic-splitting layer;
> exercise-04 (per-tenant versioning and replay) assumes an audit
> boundary and an artifact store; exercise-05 (customer admin
> dashboards and SME training) assumes a customer-facing surface.
> Decide the mode first.

Primary standards baseline:

- **NIST AI RMF** (<https://www.nist.gov/itl/ai-risk-management-framework>).
  The four functions — Govern, Map, Measure, Manage — distribute
  differently across vendor and customer depending on the mode.
  Govern/Map typically stay with the customer; Measure and Manage
  split by mode (see §2.6).
- **NIST SP 800-53 Rev. 5** boundary and system categorization
  concepts (authorization boundary, system interconnection) apply
  directly to the vendor/customer line in each mode.
  <https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final>
- For federal / defense air-gapped deployments, **FedRAMP High**
  and the relevant DoD Impact Levels (via DISA) define the baseline
  constraints: <https://www.fedramp.gov/>.

## 2. Worked answer and implementation

### 2.1 The four deployment modes defined

These definitions are strict so reviewers can disambiguate "VPC"
from "on-prem" and "on-prem" from "air-gapped." Many vendor pitches
blur the last two; the decision matrix depends on keeping them
separate.

| Mode | Short name | Control plane | Data plane | Outbound network |
|---|---|---|---|---|
| Multi-tenant SaaS | **SaaS** | Vendor | Vendor (tenant-isolated) | Vendor-controlled |
| Single-tenant VPC | **VPC** | Vendor | Vendor-managed in a dedicated account/project per customer | Vendor-controlled; residency enforced |
| Customer-hosted on-prem (BYOC) | **On-prem** | Customer-operated; vendor-shipped artifacts | Customer VPC / datacenter | Customer-controlled; vendor telemetry possible |
| Air-gapped | **Air-gapped** | Customer-operated; vendor-shipped signed artifacts | Customer datacenter | **None** outbound; media-based ingress only |

Operational nuances:

- **SaaS** is multi-tenant by definition. Logical isolation (per-tenant
  encryption keys, per-tenant row-level filters, per-tenant retrieval
  indexes) — not physical isolation.
- **VPC** is a dedicated single-tenant stack the vendor still
  operates. The customer's data lives in a vendor-owned account
  pinned to the customer's chosen region. The vendor keeps
  admin/break-glass access unless BYOK + customer-held keys remove
  it (see exercise-04 of mod-108).
- **On-prem (BYOC)** is a vendor-shipped artifact (helm chart,
  terraform, OVA, container bundle) the customer runs inside their
  own network boundary. The customer operates the control plane.
  The vendor's support model changes fundamentally: no production
  shell access.
- **Air-gapped** is on-prem with a hard constraint: **no outbound
  connectivity to vendor infrastructure**. Updates arrive via signed
  media or a one-way diode. Telemetry, if any, is pulled manually
  and inspected by the customer before release. "Air-gap theater"
  (see §5) breaks this definition and is a frequent failure mode.

### 2.2 The decision matrix

The matrix is the artifact. Each row is a constraint; the column
that lights up for every row of the customer's profile is the
recommended mode. Conflicting constraints are resolved by the row
marked with (*) — residency and regulatory regime dominate.

| Dimension | SaaS | VPC | On-prem | Air-gapped |
|---|---|---|---|---|
| Data sensitivity: public / internal | Y | Y | Y | Y |
| Data sensitivity: confidential, regulated (SOC 2 / HIPAA) | Y | Y | Y | Y |
| Data sensitivity: restricted (PHI, PCI, export-controlled, CUI) | Conditional | Y | Y | Y |
| Data sensitivity: classified / national-security | N | N | Conditional | Y |
| Regulatory regime: SOC 2 only | Y | Y | Y | Y |
| Regulatory regime: HIPAA (BAA required) | Conditional | Y | Y | Y |
| Regulatory regime: FedRAMP Moderate | Conditional | Y | Y | Y |
| Regulatory regime: FedRAMP High / IL5+ | N | Conditional | Y | Y |
| Residency: single region, vendor-chosen | Y | Y | Y | Y |
| Residency: EU-only (GDPR + Schrems II posture) (*) | Conditional | Y | Y | Y |
| Residency: in-country, customer-controlled (*) | N | Conditional | Y | Y |
| Network reachability: public internet acceptable | Y | Y | Y | N |
| Network reachability: private peering only | N | Y | Y | Y |
| Network reachability: fully air-gapped (*) | N | N | N | Y |
| Latency target: p95 < 2s end-to-end | Y | Y | Y | Y |
| Latency target: p95 < 300ms (edge / co-located) | Conditional | Conditional | Y | Y |
| Model-provider constraint: hosted API only (closed weights) | Y | Y | N | N |
| Model-provider constraint: open-weight / self-hosted required | N | Y | Y | Y |
| Update cadence: continuous, vendor-driven | Y | Y | Conditional | N |
| Update cadence: customer gates every change | N | Conditional | Y | Y |
| Observability: vendor sees prod traffic/evals | Y | Y | Opt-in | N |
| Incident response: vendor-led | Y | Y | Shared | Customer-led |
| Cost model: subscription, no infra | Y | Y | N | N |
| Cost model: customer owns infra (TCO + support uplift) | N | N | Y | Y |

Rules for reading the matrix:

- Any row marked (*) is **gating**: if that row says N for a mode,
  that mode is eliminated regardless of other rows.
- "Conditional" means the mode can satisfy the constraint with
  additional controls (e.g., SaaS + BAA + BYOK for HIPAA; VPC with
  customer-held keys for restricted data). Spell out the conditions
  per row before committing.
- Walk top-down. The first row where only one column remains Y is
  the recommendation. Document the decisive row.

### 2.3 Reference topology per mode

Each mode has a one-page topology. The sections below enumerate the
same six elements for each (inference, retrieval, logs/evals, update
path, telemetry path, control implications) so they compare cleanly.

#### 2.3.1 Multi-tenant SaaS

```
[customer users] --HTTPS--> [vendor edge / WAF] --> [vendor control plane]
                                                        |
                                            +-----------+-----------+
                                            v                       v
                                   [multi-tenant app]        [vendor model gateway]
                                            |                       |
                                            v                       v
                                 [multi-tenant vector DB]   [hosted-API provider(s)]
                                            |
                                            v
                                 [vendor logs / evals / metrics store]
```

- **Inference**: vendor-operated model gateway (mod-104). Hosted
  API calls to the model provider or vendor-run open-weight
  inference, both inside the vendor VPC.
- **Retrieval / vector DB**: multi-tenant, logical isolation by
  tenant ID and per-tenant namespace. See mod-105 for ACLs.
- **Logs / evals**: vendor-owned telemetry pipeline; multi-tenant
  with per-tenant tagging and retention (mod-110).
- **Update path**: vendor CI/CD. Canary / shadow / A-B rollout
  (exercise-03) by tenant cohort. Customer sees release notes via
  the admin surface (exercise-05); no customer gate per release.
- **Telemetry path**: vendor-internal. Customer receives aggregates
  via a status page, trust center, or admin portal.
- **Control implications**: vendor owns Measure and most of Manage
  from the AI RMF; customer owns Govern and Map. See mod-108
  exercise-01 for the evidence packet shape; mod-108 exercise-04
  for the data contract (zero-retention / BYOK / residency).

#### 2.3.2 Single-tenant VPC (vendor-managed)

```
[customer users] --private link or HTTPS--> [vendor edge in customer region]
                                                   |
                                                   v
                               +----------- dedicated vendor account/project ----------+
                               |                                                        |
                               v                                                        v
                        [tenant-only app]                                     [tenant-only model gateway]
                               |                                                        |
                               v                                                        v
                        [tenant-only vector DB]                               [hosted-API provider pinned to region]
                               |
                               v
                        [tenant-only logs / evals / metrics]
                               |
                               +---- optional feed ---> [vendor central telemetry (aggregates only)]
```

- **Inference**: dedicated model gateway in the customer's chosen
  region; model-provider endpoints pinned to the same region
  (and region-locked by contract — see exercise-04 of mod-108).
- **Retrieval / vector DB**: single-tenant; no co-tenancy risk.
  Keys may be customer-held (BYOK).
- **Logs / evals**: single-tenant store in-region. Vendor may pull
  aggregates with explicit contractual permission; raw payloads
  stay in-region.
- **Update path**: vendor CI/CD still; progressive rollout per
  tenant is a cohort of one. Maintenance windows negotiated.
- **Telemetry path**: aggregated, anonymized metrics flow back to
  the vendor if contract allows. No prompts, no outputs.
- **Control implications**: vendor still owns Measure/Manage, but
  Govern increasingly shared (customer dictates residency, SCCs,
  sub-processor list). Mode of choice for EU residency and HIPAA.

#### 2.3.3 Customer-hosted on-prem (BYOC)

```
[customer users] --intranet--> [customer-operated app] --> [customer-operated model gateway]
                                       |                           |
                                       v                           v
                              [customer vector DB]        [self-hosted open weights]  OR
                                                          [hosted API via customer proxy]
                                       |
                                       v
                              [customer logs / evals / SIEM]
                                       |
                                       +--- opt-in feed ---> [vendor telemetry]  (signed, scoped)
```

- **Inference**: runs inside the customer boundary. Two sub-modes:
  (a) self-hosted open-weight model on the customer's GPUs;
  (b) hosted API traffic proxied via a customer-operated egress
  with allow-list and DLP. Picking (b) means the data crosses to
  the model provider — document it as a sub-processor regardless.
- **Retrieval / vector DB**: customer-operated. Vendor ships the
  bootstrap and connectors; the customer runs the cluster.
- **Logs / evals**: customer SIEM is the system of record. Vendor
  may receive sanitized eval summaries if contract allows.
- **Update path**: vendor publishes signed artifacts (container
  images, helm charts, model bundles). Customer-operated CD gates
  rollout. Exercise-03 progressive rollout runs in customer infra.
- **Telemetry path**: opt-in and explicit. Vendor must accept that
  some telemetry it would like (prompt/response pairs) will never
  flow. Design evals (mod-107) to be runnable on the customer side
  with offline ground truth, not on vendor servers.
- **Control implications**: customer runs the control plane;
  vendor's SOC 2 covers the shipped artifacts, not the running
  system. Customer takes over Measure and Manage; vendor retains
  Map for the product itself. RASCI must be explicit (mod-108
  exercise-01 §2.5).

#### 2.3.4 Air-gapped

```
[customer users] --classified / isolated network--> [customer app]
                                                           |
                                                           v
                                                  [customer model gateway]
                                                           |
                                                           v
                                                  [self-hosted open weights, local]
                                                           |
                                                           v
                                                  [customer vector DB, local]
                                                           |
                                                           v
                                                  [customer logs / evals / SIEM]
                                                           |
                                                           v
                                              [air-gap: no outbound traffic]

Update / telemetry flow:

[vendor build farm]
      |
      v
[signed artifact bundle on media]  -- hand-carry / diode --> [customer quarantine]
      |                                                             |
      v                                                             v
[detached signatures, SBOM/MLBOM]                           [offline scan + eval]
                                                                    |
                                                                    v
                                                           [customer staging -> prod]
```

- **Inference**: open-weight model only; closed-API vendors are
  disallowed because they require outbound calls. Model weights
  arrive as signed media.
- **Retrieval / vector DB**: entirely local. No managed cloud DB.
- **Logs / evals**: entirely local SIEM. Eval ground-truth sets are
  shipped on media along with the model so the customer can rerun
  a vendor's eval locally and compare.
- **Update path**: this is the hard one. See §2.4.
- **Telemetry path**: **none in real time.** If telemetry is
  required by contract, it is customer-initiated and customer-
  reviewed before any physical export.
- **Control implications**: customer owns Measure and Manage in
  full. Vendor's Govern/Map obligations are delivered through the
  artifact bundle (SBOM/MLBOM, model cards, eval reports, provenance
  — see mod-108 exercise-05). Shared-responsibility matrix is
  heavily weighted to the customer.

### 2.4 Air-gapped specifics

Air-gapped deployments have more constraints than "no internet."
Spell them out so sales does not promise what engineering cannot
deliver.

- **Signed artifact distribution.** Every artifact that crosses
  the air-gap is signed (sigstore / cosign for containers, detached
  GPG or in-toto attestations for model weights and datasets). Keys
  are held by the vendor's release team; the customer verifies at
  ingress against a pinned public key. Reference: SLSA
  (<https://slsa.dev/>), in-toto (<https://in-toto.io/>), Sigstore
  (<https://www.sigstore.dev/>).
- **SBOM + MLBOM delivery.** Every bundle carries an SBOM for
  software dependencies and an MLBOM/AIBOM for model weights,
  training data references, eval sets, and prompts. See mod-108
  exercise-05. The label at signoff depends on the format in
  use: CycloneDX calls it "ML-BOM" (introduced in v1.5 — see
  <https://cyclonedx.org/capabilities/mlbom/>), while the OWASP
  AIBOM Project uses "AIBOM" and emits CycloneDX-compatible
  documents (<https://owasp.org/www-project-ai-bill-of-materials/>).
- **Offline evals.** The vendor's eval suite (mod-107) must run
  with no outbound network. Any eval that depends on an LLM-as-judge
  hosted API fails in air-gapped by definition. Ship a local judge
  or replace with deterministic metrics.
- **Break-glass update ritual.** Describe it in advance: media
  pickup, dual-control sign-off on the ingress, scan + verify, stage
  to a replica, run eval set, promote on a scheduled window.
  Approvals route through the customer's change board, not the
  vendor's release train. Cross-reference exercise-02 (feature
  flags — the pinned flag set shipped with the release) and
  exercise-04 (per-tenant versioning and replay — the TenantRelease
  record the change board signs off on) for the documents produced.
- **Supportability constraints.** No `kubectl exec` from the vendor.
  Logs come out as scrubbed SIEM exports or screenshots, often
  slowly. Troubleshooting runbooks (mod-110) must assume no shell;
  every diagnostic step is a log line the customer can share.
- **Model/version drift.** The customer may stay on a model version
  for 6–12 months because recertifying a new weight set requires
  reaccreditation. Plan for model-version plurality in the product
  roadmap; do not deprecate aggressively.

### 2.5 Three worked archetypes

These archetypes mirror the ones used in mod-108 solutions (U-01
mid-sized US regulated SaaS, U-02 EU-residency VPC, U-03 air-gapped
federal / defense) so the module hangs together.

#### U-01 — Mid-sized US regulated SaaS

- **Profile.** US-based B2B SaaS customer, ~1,500 employees.
  Processes internal contracts. Requires SOC 2 Type II. No PHI
  by design. Wants to be live in 6 weeks.
- **Decisive matrix rows.** "Regulatory regime: SOC 2 only" → Y
  everywhere. "Residency: single region, vendor-chosen" → Y
  everywhere. "Update cadence: continuous, vendor-driven" → Y for
  SaaS/VPC only. "Cost model: subscription, no infra" → Y for
  SaaS/VPC only. "Model-provider constraint: hosted API only" →
  Y for SaaS/VPC only.
- **Mode.** **SaaS.** No row eliminates it; VPC is strictly more
  expensive and buys nothing the customer asked for.
- **Topology.** §2.3.1. Multi-tenant with per-tenant retrieval
  namespace and per-tenant encryption key.
- **Shared responsibility.** Vendor Responsible+Accountable for
  Measure and most Manage; customer Responsible for Govern and
  Map (their data classification, their user access). Matrix:
  mod-108 exercise-01 §2.5.
- **Watch items.** When the customer graduates from pilot to
  enterprise expansion, check whether a second region / BYOK is
  needed. If yes, migration path is SaaS → VPC (see §2.7).

#### U-02 — EU-residency single-tenant VPC

- **Profile.** EU-headquartered insurer. GDPR + Schrems II posture.
  Wants EU-only data and sub-processor transparency. Accepts
  continuous vendor-driven updates but requires 30-day
  sub-processor-change notice.
- **Decisive matrix rows.** "Residency: EU-only" (*) → SaaS is
  Conditional (requires contractual region-pinning + possibly
  Transfer Impact Assessment); VPC is Y. "Model-provider constraint:
  open-weight / self-hosted required" → N (customer accepts hosted
  API if region-pinned). "Observability: vendor sees prod traffic
  / evals" → Y with aggregation. "Regulatory regime: FedRAMP High"
  → not applicable.
- **Mode.** **VPC.** SaaS could be stretched to fit with contractual
  controls, but the sub-processor transparency obligation (listing
  the model provider, change-notice obligations, region-pinning
  of model endpoints) is cleaner in a single-tenant deployment.
- **Topology.** §2.3.2. Dedicated vendor account in the EU region
  of choice; model-provider endpoint pinned to the same region
  (confirm in the model vendor's own data-residency documentation;
  not every provider exposes every region).
- **Shared responsibility.** Vendor still operates the control
  plane; customer dictates residency, sub-processor list changes,
  and holds keys (BYOK if negotiated).
- **Watch items.** Document the chain if the model vendor processes
  outside the EU for any reason (e.g., a specific feature). If any
  prompt/response ever leaves the region, the mode promise is
  broken; treat it as an incident.

#### U-03 — Air-gapped federal / defense

- **Profile.** US federal / defense customer. Target boundary is
  FedRAMP High / DoD IL5+. Classified-adjacent data; CUI at
  minimum. No outbound network from the deployment enclave.
  Update windows measured in months; eval reruns required per
  model version. FedRAMP baselines are maintained by the FedRAMP
  PMO (<https://www.fedramp.gov/>); DoD Impact Levels (IL2/IL4/
  IL5/IL6) are defined by the DoD Cloud Computing SRG
  (<https://public.cyber.mil/dccs/>); confirm the controls-catalog
  revision and SRG version in effect at pilot signoff.
- **Decisive matrix rows.** "Network reachability: fully air-gapped"
  (*) → only air-gapped is Y. "Regulatory regime: FedRAMP High /
  IL5+" → N for SaaS; only on-prem / air-gapped remain. "Model-
  provider constraint: open-weight / self-hosted required" → Y
  because closed-API providers require outbound traffic. "Update
  cadence: customer gates every change" → only on-prem / air-gapped.
- **Mode.** **Air-gapped.** The gating row decides it unambiguously.
- **Topology.** §2.3.4. Local open-weight model, local retrieval,
  local SIEM; signed media for all artifact ingress.
- **Shared responsibility.** Customer owns operation end-to-end.
  Vendor delivers signed artifacts, SBOM/MLBOM, offline eval sets,
  model cards, and a documented break-glass update ritual.
- **Watch items.** Confirm the eval suite runs with no network.
  Confirm the model license permits the air-gapped deployment and
  the customer's user population. Plan for a version-pinning
  interval (6–12 months) and a reaccreditation runbook per model
  change.

### 2.6 NIST AI RMF function mapping by mode

The RMF's four functions do not move; the **owner** moves. Keep
this table as `07-rmf-ownership-by-mode.csv` in the evidence packet
so mod-108 exercise-01 can import it directly.

| RMF function | SaaS | VPC | On-prem | Air-gapped |
|---|---|---|---|---|
| **Govern** (policies, accountability) | Customer owns their org; vendor owns their org; split clear | Same as SaaS, with sub-processor transparency obligations on vendor | Customer owns full deployment governance; vendor governs artifacts | Customer owns everything; vendor governs artifact release only |
| **Map** (context, intended use, risk framing) | Shared — vendor provides product context, customer provides deployment context | Shared with customer-specific use-case documentation | Customer-led; vendor supplies product mapping | Customer-led; vendor supplies artifact mapping |
| **Measure** (evals, metrics, red team) | Vendor runs product-level; customer runs use-case-level | Vendor runs tenant-level; customer validates | Customer runs end-to-end; vendor supplies eval sets | Customer runs all evals locally; vendor supplies offline eval kit |
| **Manage** (ongoing risk management, response) | Vendor-led, customer notified | Vendor-led, customer co-decides material changes | Customer-led, vendor supports | Customer-led entirely |

Reference: <https://www.nist.gov/itl/ai-risk-management-framework>.
The split is a design artifact — write it into the contract and
the evidence packet, not just the slide deck.

### 2.7 Migration paths between modes

Pilots graduate; constraints change. Document reasonable transitions
up front so the customer is not told "you have to resign" later.

- **SaaS → VPC.** Common when a pilot in one region expands to a
  regulated geography. Data export from multi-tenant store to the
  new single-tenant store; retrieval index rebuild; residency
  recut. Expect weeks, not days.
- **SaaS → on-prem.** Rare and expensive; typically a different
  product SKU. Requires the vendor to actually ship installable
  artifacts (many SaaS vendors do not). If offered, scope it as a
  separate engagement.
- **VPC → on-prem.** More feasible than SaaS → on-prem because
  the VPC was already single-tenant. The missing piece is
  packaging the control plane for customer operation. Timeline
  is quarters.
- **On-prem → air-gapped.** Primarily a change in the update
  path and telemetry path, not the runtime. If on-prem was built
  with opt-in telemetry and signed artifacts from day one,
  tightening to air-gapped is weeks; otherwise it is months.
- **Right-to-left in the matrix (air-gapped → on-prem → VPC → SaaS)**
  is unusual but happens when a customer declassifies a use case or
  accepts a hosted model after a trial. Treat it as a new pilot
  with a new data contract.

## 3. Validation steps

Before the decision document is signed:

1. **Every "Y" / "N" / "Conditional" in the decision matrix is
   traced to a stated customer constraint**, not vendor preference.
   Walk the rows aloud with the customer; disagreements here are
   cheap, disagreements after signing are not.
2. **The gating rows (*) have been checked explicitly.** Residency
   and network reachability dominate; make sure they were not
   overridden by cost or speed arguments.
3. **A single reference topology is agreed per mode.** The customer
   reviews the §2.3 diagram for the chosen mode and marks any
   element they operate differently.
4. **The shared-responsibility matrix is signed on both sides**
   (RASCI per control). Air-gapped and on-prem pilots especially
   require this; moving left shifts most operations to the customer.
5. **The update path is written out, not assumed.** Who cuts a
   release? What is the artifact? How does it enter the environment?
   Who gates it? Cross-check against exercise-02 (feature flags
   governing per-release pins) and exercise-04 (TenantRelease
   promotion and rollback).
6. **The telemetry path is written out, not assumed.** What
   metrics / logs / evals leave the customer boundary, under what
   contract clause, in what form? For air-gapped, the answer is
   "none unless customer-initiated." Document it.
7. **The model-provider list is real.** Confirm the chosen model
   vendor supports the chosen region (VPC) or ships weights on
   permissive terms (on-prem / air-gapped). Do not promise a
   region or a license that the model vendor does not actually
   deliver.
8. **The evidence packet is referenced** (mod-108 exercise-01).
   Each mode points at the artifacts the customer's security team
   will ask for; nothing is produced here that lives only in this
   doc.
9. **The pilot-to-prod migration path is noted**, even if the
   answer is "same mode at scale." Surprising a customer with a
   mode change at renewal is a loss event.
10. **Air-gap claims are verified**, not asserted. If the mode is
    air-gapped, every component has been confirmed to run with no
    outbound calls, including telemetry SDKs, eval tools, model
    runtimes, license-check calls, and crash reporters. See §5 on
    "air-gap theater."
11. **The decision is dated and signed** with the current product
    and model version. If the product adds a feature that requires
    outbound calls, the decision reopens.

## 4. Rubric / review checklist

Score 0–2 per dimension. 12/16 passes before customer signoff.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Applicability triage (mode chosen from constraints) | Vendor-preferred default | Partial trace to constraints | Every row of the matrix traces to a stated constraint |
| Residency honored | Not addressed | Named region, no mechanism | Region + model-provider endpoint + logs + evals all pinned |
| Shared-responsibility matrix | Narrative only | Table, unsigned | RASCI per control, signed both sides |
| Update / rollback path per mode | Implicit | Written at high level | Written with artifact, gate, approver, and timeline |
| Observability / telemetry path per mode | Implicit | Enumerated | Enumerated with contract clause and data types per mode |
| Air-gap specifics (if applicable) | Not addressed | Signed artifacts mentioned | Signed artifacts + SBOM/MLBOM + offline evals + break-glass ritual |
| Cost model | Not addressed | Subscription vs infra named | TCO including support uplift and model licensing |
| Migration path between modes | Not addressed | Possibility noted | Named path with timeline and triggers |

## 5. Common mistakes

- **"SaaS by default because we built it first."** The matrix must
  pick the mode, not the vendor's current SKU. If only SaaS is
  shippable, the honest answer is "we can't fit this pilot," not
  "SaaS is fine."
- **"Offer every mode for every pilot."** Four modes mean four
  topologies, four update paths, four support models, and four
  compliance packets. Pick the two or three the business can
  actually operate and say no to the rest.
- **Air-gap theater.** Claiming air-gapped while the product calls
  home for licensing, telemetry, crash reporting, or model updates
  is worse than not offering air-gapped at all — the claim fails
  inspection and the pilot is lost. Verify every outbound call,
  including those from third-party libraries.
- **Confusing on-prem with air-gapped.** On-prem allows outbound
  traffic (telemetry, hosted-API proxy, model updates); air-gapped
  does not. Many "on-prem" deployments are actually "VPC in the
  customer's cloud account." Use the §2.1 table to disambiguate.
- **Promising a region the model vendor does not serve.** The
  deployment can be in-region while the model API is still routed
  globally. Check the model provider's data-residency
  documentation and contract explicitly, every time.
- **Leaving sub-processors off the list because the mode "contains"
  them.** Even in air-gapped, the vendor's build infrastructure
  processes artifacts before shipping. Document it. Cross-reference
  mod-108 exercise-04 (data contract) and exercise-01 (evidence
  packet).
- **Designing the update path for only the first model.** The
  update path should accommodate n model versions and n prompt
  versions concurrently (customers rarely all migrate at once).
  See exercise-03 (canary / shadow / A-B rollouts).
- **Treating observability as a vendor feature rather than a
  customer deliverable.** In on-prem / air-gapped the customer
  owns observability; the vendor emits well-structured signals
  and nothing more. Document which signals, in what format. See
  mod-110.
- **One-size-fits-all RASCI.** A hosted SaaS pilot and an
  air-gapped pilot have inverted RASCIs. Keep a per-mode template
  and a per-pilot copy.
- **Pricing identically across modes.** Air-gapped and on-prem
  carry support uplift (no shell access, slower issue reproduction,
  customer-owned telemetry). Price them accordingly or lose money
  on support.
- **No decision date.** If the decision is undated, the product's
  future changes (e.g., a new feature that adds an outbound call)
  silently break the mode. Date it and re-review on material
  change.

## 6. References

- **NIST AI Risk Management Framework.** The baseline framework used
  for the Govern / Map / Measure / Manage split per mode in §2.6.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **NIST SP 800-53 Rev. 5.** Authorization boundary and system
  interconnection concepts used in the mode definitions and
  shared-responsibility split.
  <https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final>
- **FedRAMP.** Baseline for Moderate / High controls referenced in
  the decision matrix. <https://www.fedramp.gov/>
- **OWASP Machine Learning Security Top 10.** Reference for
  deployment-mode-specific threats (model theft, data poisoning,
  supply chain) factored into the mode-level controls.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Threat techniques considered in the topology
  review (e.g., ML supply chain compromise in air-gapped updates).
  <https://atlas.mitre.org/>
- **SLSA — Supply-chain Levels for Software Artifacts.** Signed
  artifact bundle standard referenced in the air-gapped update
  path. <https://slsa.dev/>
- **in-toto.** Attestation framework used for model and dataset
  provenance across the air-gap. <https://in-toto.io/>
- **Sigstore / cosign.** Signing standard for container and OCI
  artifacts used in on-prem / air-gapped delivery.
  <https://www.sigstore.dev/>
- **Kubernetes documentation — air-gapped considerations.**
  Reference for cluster bootstrap and image pre-staging in
  disconnected environments.
  <https://kubernetes.io/docs/>
- **OpenTelemetry.** Reference for vendor-emitted telemetry signals
  that work equally in SaaS, VPC, on-prem, and (customer-initiated)
  air-gapped contexts. <https://opentelemetry.io/docs/>
- **VeriSwarm deployment-mode pattern** (practitioner implementation
  example only, not a source of facts): <https://veriswarm.ai/>
- Companion exercises in mod-109: exercise-02 (feature-flag
  strategy with LaunchDarkly / Statsig / Unleash — the flag plane
  that shape-shifts across modes), exercise-03 (canary / shadow /
  A-B rollouts for LLM features — the rollout mechanics the mode
  constrains), exercise-04 (per-tenant versioning and replay
  workflow — the audit path each mode must honor), exercise-05
  (customer-side admin dashboards and SME training — the
  customer-facing surface that varies by mode).
- Companion modules: mod-104 (LLM application and gateway controls
  that run inside the chosen mode), mod-105 (grounding / retrieval
  topology that varies by mode), mod-106 (agentic HITL permissions
  per mode), mod-107 (eval harness — note the offline-eval
  requirement for air-gapped), mod-108 exercise-01 (evidence
  packet), mod-108 exercise-04 (data contract: zero retention /
  BYOK / residency), mod-108 exercise-05 (supply-chain provenance:
  MLBOM / SLSA / modelscan), mod-110 (observability / on-call /
  audit retention per mode), mod-111 (field-to-product loop; mode
  mix informs product roadmap).

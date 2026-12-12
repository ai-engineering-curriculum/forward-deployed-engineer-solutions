# exercise-04 — Negotiate the Data Contract (Zero Retention, BYOK, Residency) · Reference Solution

## 1. Solution overview

The deliverable is a **negotiated data contract** — the clauses that
govern what the vendor does and does not do with customer data —
backed by a **written walk-away list** that the FDE and vendor Legal
agree *before* entering the customer's redline.

The data contract is where three things either succeed or fail the
pilot:

1. **Zero data retention (ZDR)** — the vendor (and any model /
   evaluator / embedding provider in the chain) does not log, train
   on, or otherwise persist customer prompts, completions,
   retrieval content, or tool-call payloads beyond the period
   required to return the response.
2. **Bring-your-own-key (BYOK)** — customer-managed keys (CMK) in a
   KMS the customer controls encrypt customer data at rest (and,
   where feasible, derive wrap/unwrap for in-flight secrets). The
   customer retains revocation power.
3. **Data residency** — customer data stays within the committed
   region(s). "Processed in region" implies where the compute
   runs, where the logs sit, where the backups replicate, and
   where the sub-processors' infrastructure sits.

Three principles separate a defensible negotiation from a
copy-paste DPA addendum:

1. **The data contract flows from the pilot, not the template.**
   A ZDR clause in a template is a promise against a data flow
   that may not exist yet. Build the data-flow diagram first,
   then write clauses against it.
2. **Every clause is backed by a built control.** A commitment the
   security evidence packet (exercise-01) cannot prove is a
   liability.
3. **Model and evaluator providers are sub-processors.** The
   vendor's ZDR is only as strong as the weakest link in the
   model / embedding / judge-LLM chain. Enumerate every
   sub-processor explicitly.

> This exercise builds the **data contract**. It does not answer
> the security questionnaire (exercise-01), build the regulatory
> matrix (exercise-02), model threats (exercise-03), or package
> the supply chain (exercise-05). The DPA cites those artifacts
> as evidence rather than reproducing them.

Authoritative references used throughout:

- **NIST AI RMF** — Govern / Manage functions back the governance
  and incident clauses.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **NIST AI 600-1 — Generative AI Profile** — informs the
  "no customer data in training / fine-tuning" and "no customer
  data in memory" clauses for GenAI-specific risk.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- **OWASP Machine Learning Security Top 10** — informs training-data
  leakage and supply-chain clauses.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — informs adversarial clauses (e.g.,
  model-manipulation disclosure, incident categories).
  <https://atlas.mitre.org/>

GDPR and sector-specific regimes (HIPAA, FedRAMP, EU AI Act, state
laws) are mapped via exercise-02; this document reflects the
contractual clauses that implement them.

## 2. Worked contract, negotiation, and implementation

### 2.1 Pilot context the contract is written against

Reuse the archetypes:

- **U-01** Contract-intake triage — US regulated customer; PII
  minimal; SaaS multi-tenant on vendor cloud.
- **U-02** SOC 2 evidence collection — EU-residency customer;
  EU personal data likely; SCCs module 2 applies.
- **U-03** On-call triage copilot — air-gapped customer; vendor
  has limited visibility into customer data; contract scoped to
  shipped artifacts and support interactions.

The worked contract below is drafted for **U-02** (hardest case —
EU personal data + residency + GDPR DPA + EU AI Act obligations);
notes flag where U-01 and U-03 diverge.

### 2.2 Data flow — the input to the contract

Draw and attach a data-flow diagram covering every path customer
data takes:

```
Customer users
     │
     ▼
Customer SSO ── [bearer + principal] ──► Vendor gateway (region: EU-west)
                                              │
                                              ├──► Prompt store (ZDR: not persisted)
                                              │
                                              ├──► Retrieval service
                                              │     └─► Customer-indexed content store (region: EU-west)
                                              │
                                              ├──► Model API provider (sub-processor)
                                              │     ├─ Region: EU
                                              │     └─ ZDR enabled (per-tenant, written confirmation)
                                              │
                                              ├──► Evaluator-LLM provider (sub-processor, if different)
                                              │
                                              └──► Audit sink (region: EU-west)
                                                    └─► Customer SIEM export
```

Every box becomes a row in the sub-processor list and a target for
ZDR / residency / BYOK clauses.

### 2.3 Zero-retention clause (worked, with rationale)

#### 2.3.1 Clause

> **"Zero Data Retention."** Except as expressly permitted by
> subsections (i) and (ii) below (the Controller-Indexed Retrieval
> Store and Audit Records carve-outs), Processor shall not retain,
> log, store, cache, train upon, fine-tune upon, embed into any
> persistent representation, or otherwise persist (a) Prompts,
> (b) Completions, (c) Retrieval Content returned to the model,
> (d) Tool-Call Payloads, or (e) System Messages that contain
> Controller-Submitted Content, beyond the shortest technical period
> necessary to return the Processor's response to Controller
> ("Transient Processing"). For the avoidance of doubt, the
> Controller-Indexed Retrieval Store defined in §2.2 and the
> persistent embeddings and retrieval indices governed by §2.4
> are permitted under, and bounded by, subsection (i).
> Transient Processing shall not exceed [N] days and shall be
> capped at [M] hours for abuse-detection buffers where the
> Processor demonstrates that such buffering is both minimized and
> encrypted with Controller's keys where applicable.
>
> Processor shall procure equivalent Zero Data Retention commitments
> from each Sub-Processor listed in **Annex B — Sub-Processors**,
> including Model API Providers, Embedding Providers, and
> Evaluator-LLM Providers. Processor shall deliver to Controller
> written confirmation (or vendor dashboard screenshot) that each
> such Sub-Processor has ZDR enabled for Controller's tenancy
> within [X] business days of the Effective Date.
>
> The following are limited, enumerated exceptions to this clause:
>
> (i) **Controller-Indexed Retrieval Store.** Processor may
> maintain a persistent retrieval index derived from Controller-
> Submitted Content solely for the purpose of serving retrieval
> results into Controller's deployment (as scoped in **Annex A —
> Service Scope**), provided that the index and any associated
> vector embeddings are (a) tenant-isolated to Controller, (b)
> encrypted with Controller-managed keys per the Bring-Your-Own-
> Key clause (§2.4), (c) never used for training, fine-tuning, or
> evaluation of models serving any other tenant, and (d) purged
> within the Annex A time-to-destroy window upon Controller key
> revocation, deletion request, or contract termination.
>
> (ii) **Audit Records** required by this DPA; retention of Audit
> Records is governed by **Annex C — Logging and Audit**.

#### 2.3.2 Rationale

- **Why explicit enumeration of a–e**: "prompts" alone is
  ambiguous — model vendors may argue that retrieval content
  returned to the model is "model input" not "prompt," and that
  tool-call payloads are "control plane" not "data plane." Name
  each.
- **Why name Sub-Processors by category**: Model vendors publish
  ZDR controls at the tenancy level, not the DPA level. The DPA
  must point at the operational setting.
- **Why "written confirmation (or dashboard screenshot)"**: ZDR at
  the provider is a *per-project / per-API-key* setting, not a
  marketing claim. The screenshot is the evidence packet row.
- **Why the abuse-detection carve-out**: Providers typically keep a
  short abuse-detection buffer; denying this creates a false
  promise. Minimize and bound it in the contract instead.
- **Why the Controller-Indexed Retrieval Store is excepted**:
  §2.2's data-flow diagram includes a persistent customer-indexed
  content store, and §2.4 requires BYOK protection for persistent
  embeddings and retrieval indices. Without this carve-out, the
  ZDR clause would prohibit the very artifact the architecture
  depends on. The exception is tightly scoped (tenant-isolated,
  BYOK-encrypted, not used for training, purged on revocation) so
  that the retrieval index cannot be the hole ZDR was meant to
  close.
- **Why audit records are excepted**: Audit records are the
  controller's evidence against breach/dispute; retaining them is
  the controller's right under the DPA, not a violation of ZDR.

#### 2.3.3 Walk-away vs trade-space

- **Walk-away**: a model vendor whose ZDR cannot be enabled
  per-tenant or whose ZDR excludes abuse-detection buffering past
  30 days and is not rotatable by the customer.
- **Trade-space**: the exact N (transient window) and M
  (buffering). Typical pilots agree ≤ a handful of days for
  Transient Processing and a short hours-to-day buffer for abuse
  detection; confirm the vendor-dependent numbers from provider
  docs at signoff.
  <!-- pilot-signoff reminder: cite the ZDR window and abuse-detection buffer length from each named model vendor's enterprise agreement and trust center at pilot signoff. Numbers vary by vendor and by tenant tier. -->

### 2.4 BYOK clause (worked, with rationale)

#### 2.4.1 Clause

> **"Bring-Your-Own-Key."** Processor shall encrypt
> Controller-Submitted Content and any Processor-generated artifacts
> derived therefrom (including vector embeddings, retrieval
> indices, audit records, and backups) at rest using keys held in
> a Key Management Service designated by Controller ("Controller
> KMS"). Processor shall:
>
> (a) Support Controller-managed encryption keys via envelope
> encryption using AWS KMS / Google Cloud KMS / Azure Key Vault
> (or FIPS-validated equivalent) as elected in **Annex D — BYOK
> Configuration**;
> (b) Permit Controller to rotate and, upon written notice, revoke
> the key material at any time. Upon revocation, Processor's
> ability to decrypt the affected data shall cease within the
> time commitments defined in Annex D;
> (c) Support key caching at Processor only to the extent required
> for performance, with TTLs no greater than the value defined
> in Annex D and purgeable on revocation;
> (d) Provide KMS access audit on request;
> (e) Not use Controller KMS keys to decrypt data outside the
> service boundary defined in Annex A ("Service Scope").
>
> For hosted model inference, Processor shall use providers that
> support customer-managed keys for storage of any intermediate
> artifacts. Where a Sub-Processor does not support BYOK, Processor
> shall (i) ensure no persistent artifact is created by that Sub-
> Processor (per the Zero Data Retention clause) and (ii) note the
> exception in Annex B.

#### 2.4.2 Rationale

- **Why name all derived artifacts**: embeddings are the common
  leak. A ZDR promise that does not include vector indices is a
  promise against prompts only.
- **Why permit key caching with TTL**: performance; a strict
  zero-cache rule kills latency without security gain if TTLs
  are short and revocation purges the cache.
- **Why "revocation ceases decryption within <time>"**: BYOK's
  value is revocation. Without a committed cutoff, the customer
  holds a key they cannot operationally use to deny.
- **Why the carve-out for Sub-Processors without BYOK**: Model API
  providers typically do not expose BYOK for the inference path;
  the mitigation is ZDR (no persistent artifact). The DPA makes
  the compensating control explicit rather than silently
  accepting the gap.

#### 2.4.3 Walk-away vs trade-space

- **Walk-away**: BYOK revocation cannot cut off decryption within
  the customer's incident-response window; or KMS audit cannot be
  shared.
- **Trade-space**: TTL on cached keys; which KMS providers are
  supported; whether the vendor uses a hold-your-own-key (HYOK)
  derivative for specific artifacts.

### 2.5 Residency clause (worked, with rationale)

#### 2.5.1 Clause

> **"Data Residency."** Processor shall process, store, and
> replicate Controller-Submitted Content and derived artifacts
> solely within the region(s) designated in **Annex E — Residency
> Commitments**. "Process" includes inference, retrieval, embedding,
> evaluation, logging, and backup. "Region" means the geographic
> area as defined by Processor's underlying cloud provider(s) and
> enumerated in Annex E.
>
> Processor shall procure equivalent residency commitments from
> each Sub-Processor. Where a Sub-Processor's region topology does
> not match Controller's designated region, Processor shall either
> (a) substitute a compliant Sub-Processor, or (b) obtain
> Controller's prior written consent to the alternative region
> accompanied by any required transfer safeguards (e.g., EU
> Standard Contractual Clauses, UK IDTA, and a Transfer Impact
> Assessment ("TIA")).
>
> Operational metadata (identifiers, counts, timestamps) necessary
> for billing, authentication, and abuse detection may traverse
> outside the designated region subject to the minimization
> principles of GDPR Article 5(1)(c), the standard contractual
> safeguards of GDPR Chapter V, and the specific list in Annex E.
>
> Processor shall provide Controller a quarterly Residency
> Attestation listing (i) regions actually used, (ii) regions of
> each Sub-Processor, and (iii) any data traversals outside the
> designated region during the period.

#### 2.5.2 Rationale

- **Why enumerate every processing activity**: "Processed in EU"
  is routinely interpreted as "inference in EU" while logs sit in
  US-east. Enumerate so the ambiguity goes away.
- **Why operational metadata is called out**: pretending metadata
  never leaves is false and makes the clause unenforceable.
  Minimize, list, and safeguard instead.
- **Why the quarterly attestation**: residency drift is typical as
  providers add regions and change defaults. Attestation is the
  deterrent and the paper trail.

#### 2.5.3 Walk-away vs trade-space

- **Walk-away**: the vendor cannot guarantee residency for the
  retrieval index or the audit sink; or there is no Sub-Processor
  with the required region.
- **Trade-space**: the operational-metadata allowlist; the
  attestation cadence; the acceptable transfer safeguards for
  specific cross-region operational flows.

### 2.6 Sub-processor annex (Annex B) — the clause that carries the pilot

Every row includes **name, purpose, data types, region, ZDR
status, BYOK status, SOC 2 Type II date, DPA link, TIA link if
non-adequacy destination**. A representative row:

| Sub-Processor | Purpose | Data Types | Region | ZDR | BYOK | Last SOC 2 Type II | DPA / SCCs | TIA |
|---|---|---|---|---|---|---|---|---|
| Model API Provider X | LLM inference | Prompts, Retrieval Content, Completions | EU | Enabled (per tenant, screenshot attached) | Not supported for inference path; ZDR compensates | YYYY-MM-DD | DPA link; SCCs module 2 | Link |
| Embedding Provider Y | Vector embeddings | Chunks of Retrieval Content | EU | Enabled | Supported for persisted index | YYYY-MM-DD | DPA link; SCCs module 2 | Link |
| Evaluator-LLM Provider Z | Judge-as-LLM at online eval | Prompts, Completions (sampled) | EU | Enabled | — | YYYY-MM-DD | DPA link | Link |
| Audit sink Q | Audit storage | Audit Records (no payload content) | EU | n/a (retention per Annex C) | Supported | YYYY-MM-DD | DPA link | n/a |
| Customer-side identity provider | SSO | Identity assertions | Customer region | n/a | n/a | n/a | — | n/a |

Annex B is updated on every change; changes trigger notice to
Controller and a 30-day objection window per GDPR Article 28.

<!-- pilot-signoff reminder: confirm each named model / embedding / judge provider's current ZDR, region, and BYOK posture from their trust center at pilot signoff. Vendor postures evolve. -->

### 2.7 Other clauses the pilot needs (one line each; longer in the DPA)

- **Purpose limitation** — Processor may use Controller-Submitted
  Content only to provide the Service and perform the obligations
  under the DPA; no training, model improvement, telemetry
  aggregation, or research use. (NIST AI 600-1-informed.)
- **No training on Controller data** — a direct restatement of
  the above specific to model training, fine-tuning, RLHF, or
  reward-modeling.
- **Deletion on termination** — delete or return all Controller
  data within a short committed window; deletion applies to
  backups within a longer committed window with encrypted-key
  destruction as a compensating control until physical deletion.
- **Data subject rights** — assist Controller with access,
  rectification, erasure, restriction, portability, and
  objection requests within committed SLAs.
- **DPIA assistance** — provide information reasonably required
  for Controller's DPIA under GDPR Article 35, including the
  AI appendix (exercise-01 §2.4) crosswalks.
- **Incident notification** — Processor notifies Controller of a
  Personal Data Breach without undue delay and in any event
  within the SLA (hours, not days); notification includes
  categories, approximate numbers, likely consequences, and
  measures taken.
- **Security measures (Annex F)** — references exercise-01's
  evidence packet and exercise-03's threat matrix as the
  current Technical and Organizational Measures ("TOMs").
- **Audit right** — Controller may audit Processor's compliance
  no more than annually (plus post-incident), with reasonable
  notice; the SOC 2 Type II report + responses to a customer
  questionnaire count as fulfillment for most audits.
- **Insurance** — maintain cyber liability and E&O coverage at
  the levels in Annex G.
- **Confidentiality** — survives termination.
- **AI-specific carve-out** — no human review of
  Controller-Submitted Content for model improvement; where
  human review is required for safety or abuse, the content is
  redacted and scoped per Annex F.

### 2.8 Deprovisioning / offboarding mechanics

A clause is only worth as much as the operational mechanics behind
it. The DPA references:

- SCIM-driven user offboarding; invalidation of in-flight
  sessions and approver pools within SLA.
- Key revocation flow (Annex D); operational drill cadence.
- Sub-Processor removal flow; notice window; objection right.
- End-of-pilot deletion flow; certificate of deletion.

### 2.9 Commercial clauses that touch data (not Legal-only)

- **Service credits / SLA remedies** tied to ZDR / residency /
  BYOK breaches, not only uptime.
- **Export of audit records** on termination; format commitments
  (e.g., JSON lines, OCSF).
- **Change-of-control** — notice + Controller's right to review
  Sub-Processor stack.
- **Model-version pinning** — vendor commits not to silently
  upgrade a model version mid-pilot without notice (ties to
  exercise-03 T10 / L10).

### 2.10 Negotiation sheet (what to walk in with)

Before the first redline, write the Vendor's internal walk-in
positions. Keep this document internal; share only the clauses
you submit.

| Topic | Walk-in | Give | Walk-away |
|---|---|---|---|
| ZDR window (Transient Processing) | ≤ a few days | Up to the shorter end of the model-vendor's standard | Beyond the vendor's standard without BYOK compensating |
| Abuse-detection buffer | Short hours-to-day | Up to vendor default | Buffer not encrypted with CMK or not rotatable |
| BYOK storage | Required for all persisted artifacts | TTL on KMS cache | Revocation cannot cut off decryption |
| BYOK inference path | Best-effort via provider ZDR | ZDR compensating, documented in Annex B | Model vendor keeps prompts post-response without opt-out |
| Residency | Strict for inference, storage, backups, audit | Operational metadata allowlist | No EU region for the retrieval index |
| Sub-Processor notice | 30 days | 14 days for low-risk additions | No objection right |
| Deletion on termination | Within a tight committed window | Backup residual tied to encrypted-key destruction | Indefinite backup residency |
| Breach notification | Short committed window (hours) | Clarify "when confirmed" vs "when suspected" | No notification commitment |
| No training on data | Absolute | Aggregate, de-identified usage metrics | Any training / improvement opt-in by default |
| Audit right | Annual + post-incident | SOC 2 Type II + questionnaire counts | No audit substitute accepted |
| Insurance | Market standard for pilot size | Flexible layers | Below market |
| Model-version pinning | Required with notice | Minor patch non-material | Silent upgrades allowed |

### 2.11 Shared-responsibility matrix for the data contract

Who owns what, for the clauses above. Rows reuse the RASCI columns
from exercise-01 §2.5.

| Area | Vendor | Customer |
|---|---|---|
| Enabling ZDR with model vendor | Responsible / Accountable | Informed; receives confirmation |
| Rotating / revoking CMK | Consulted | Responsible / Accountable |
| Residency topology | Responsible / Accountable | Consulted |
| Approving Sub-Processor additions | Responsible for notice | Accountable for objection |
| Data subject rights intake | Support | Responsible / Accountable |
| DPIA | Support | Responsible / Accountable |
| Incident detection within vendor boundary | Responsible / Accountable | Informed |
| Incident declaration | Responsible / Accountable | Consulted |
| Deletion on termination | Responsible / Accountable | Verifies |

### 2.12 Clause-to-evidence crosswalk

Each clause must point at a piece of the evidence packet
(exercise-01) so audit teams can replay the claim:

| Clause | Evidence (path in exercise-01 packet) |
|---|---|
| ZDR | `05-data-contract/zero-retention-statement.md` + Annex B screenshots |
| BYOK | `04-crypto/byok-support.md` + KMS audit excerpt |
| Residency | `05-data-contract/residency-statement.md` + quarterly attestation |
| Sub-Processors | `05-data-contract/sub-processors.csv` |
| Deletion | Deletion runbook + prior certificate-of-deletion samples |
| Breach notification | IR policy + SLA excerpt from DPA |
| Security measures / TOMs | exercise-01 §1 packet + exercise-03 matrix |
| Model-version pinning | mod-104 ex-02 gateway config |
| Audit records | mod-110 observability |

## 3. Validation steps

Before the contract is signed:

1. **The data-flow diagram exists and is dated.** Every box in
   the diagram has a row in Annex B.
2. **Every clause maps to a built control.** Grep each Annex
   cross-reference against the evidence packet; a missing path
   is a blocker.
3. **The Sub-Processor list includes every model / embedding /
   evaluator provider.** Omitting one is the single most common
   finding.
4. **ZDR is confirmed at the Sub-Processor level**, not at the
   DPA level alone. Screenshots of the provider dashboard setting
   are attached.
5. **BYOK revocation has been tested end-to-end in staging.**
   Revoke → the in-flight artifacts become unreadable within the
   committed window.
6. **Residency attestation template exists** and is scheduled.
7. **Breach notification SLA aligns with the regime matrix**
   (exercise-02): GDPR 72 hours to the authority is the
   authority's clock, not the controller-to-vendor clock.
   <!-- pilot-signoff reminder: confirm that GDPR Article 33 remains unchanged for breach notification timing at pilot signoff. -->
8. **No clause contradicts the AI appendix.** If the DPA says
   "no training on Controller data" and the model vendor keeps a
   30-day abuse-detection buffer used to tune abuse detectors,
   the gap is disclosed or resolved.
9. **Walk-away list is written and internal.** The negotiator
   has a floor.
10. **Legal has final word.** The FDE drafts; Legal signs. The
    walk-away list is advisory for Legal, not a cap.

## 4. Rubric / review checklist

Score 0–2 per dimension. 22/30 passes before signature.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Data-flow diagram attached | None | Partial | Dated, covers every path, boxes map to Annex B |
| ZDR clause enumerates prompts, completions, retrieval, tool payloads, system messages | Omits categories | Mentions prompts only | Every category named |
| ZDR confirmed at Sub-Processor level | Narrative only | Confirmation pending | Dashboard screenshots attached |
| Abuse-detection buffer bounded | Unbounded | Hours bounded only | Bounded, encrypted, rotatable |
| BYOK scope covers derived artifacts (embeddings, indices, audit, backups) | Prompts only | Partial | All named |
| BYOK revocation tested | Not tested | Tested in dev | Tested in staging, time-boxed |
| Residency enumerates processing activities | "Processed in EU" | Processing + storage | Processing + storage + backup + audit + Sub-Processors |
| Operational-metadata allowlist | Pretends none | Narrative | Enumerated + safeguards |
| Sub-Processor list complete | Missing model vendor | Present but stale | Present, dated, includes model / embedding / evaluator |
| Model-version pinning | Silent upgrade allowed | Notice only | Notice + rollback right |
| Deletion on termination | Indefinite | Short commit for primaries only | Primaries + backup with encrypted-key destruction |
| Breach notification SLA | Days | Within SLA, generic | Within SLA, aligned with GDPR Art. 33 clock |
| DPIA assistance clause | None | Boilerplate | Points at AI appendix crosswalks |
| Audit right | None | Annual only | Annual + post-incident + SOC 2 substitute |
| Clause-to-evidence crosswalk filled | None | Partial | 100% |

## 5. Common mistakes

- **"ZDR" without naming the model vendor's per-tenant setting.**
  A DPA ZDR clause does not propagate to the model vendor's
  console; the setting does.
- **Forgetting embeddings and vector indices.** The ZDR / BYOK
  scope that stops at "prompts" misses the artifact that
  typically leaks training-data-grade content.
- **Promising BYOK on the inference path.** Most model vendors
  don't support it today; promise ZDR + residency + no-training
  instead, and mark the gap in Annex B.
- **Residency commits that cover inference but not logs.** The
  logs end up in the vendor's default region; the audit sink is
  often the leak.
- **No Sub-Processor notice window.** GDPR Art. 28 contemplates
  Controller's right to object; a DPA that doesn't give one is
  not compliant.
- **No deletion mechanics for backups.** "We'll delete it" is not
  a deletion plan; encrypted-key destruction is the usual
  compensating control.
- **Breach notification SLAs in days, not hours.** The 72-hour
  authority clock means the controller must learn well before
  that from the processor. Pick a short committed window.
- **No model-version pinning clause.** Silent upgrades invalidate
  the threat model (exercise-03 L8 / T10). Pin, with notice.
- **Walk-away list never written.** Without a floor, negotiators
  give the floor away.
- **Letting Legal write the data-flow diagram.** The diagram is
  the engineer's artifact; Legal cannot write what they cannot
  see.

## 6. References

- **NIST AI Risk Management Framework** — Govern / Manage
  functions back governance and incident clauses.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **NIST AI 600-1 — Generative AI Profile** — informs
  no-training and GenAI-specific memory / telemetry clauses.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- **OWASP Machine Learning Security Top 10** — training-data
  leakage, supply-chain, and output-handling clauses.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — adversarial-capability vocabulary for the
  incident-category list in the notification clause.
  <https://atlas.mitre.org/>
- **GDPR — Regulation (EU) 2016/679** (Article 28 Processor
  obligations, Chapter V international transfers, Article 32
  security, Article 33 breach notification).
  <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- **EDPB — SCCs and Transfer Impact Assessment guidance**.
  <https://www.edpb.europa.eu/>
- **EU AI Act — Regulation (EU) 2024/1689** — where applicable
  for GPAI provider / deployer documentation obligations that
  feed Annex F.
  <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- **VeriSwarm Trust Center** (practitioner implementation example
  of how a vendor hosts the ZDR / BYOK / residency statements
  and the sub-processor list):
  <https://veriswarm.ai/trust>.
- Companion exercises: exercise-01 (evidence packet the clauses
  cite), exercise-02 (regime matrix driving the DPA scope),
  exercise-03 (threat matrix that backs the security-measures
  annex), exercise-05 (supply chain clauses — MLBOM / SLSA /
  modelscan).
- Companion modules: mod-104 ex-02 (gateway controls and
  model-version pinning), mod-105 (retrieval ACLs feeding Annex
  B), mod-106 (agent surfaces governed by this DPA), mod-110
  (observability and audit retention).

# exercise-01 — Answer a SOC 2 / SIG Security Questionnaire and Assemble the Per-Pilot Evidence Packet · Reference Solution

## 1. Solution overview

The deliverable has two parts:

1. A **completed questionnaire response** — the customer's SOC 2 /
   SIG (or vendor-specific derivative) returned with each question
   answered, with every answer pointing at a specific piece of
   evidence.
2. A **per-pilot evidence packet** — the assembled artifacts the
   questionnaire points at, bundled in a repeatable folder structure
   so the next pilot does not start from zero.

Three principles separate a defensible packet from "we filled out
the form":

1. **Every answer cites an artifact.** "Yes we encrypt in transit"
   is not an answer. "Yes; TLS 1.2+ enforced, see `04-crypto/tls-config.md`
   and the SOC 2 Type II report §CC6.7" is.
2. **The packet is the source of truth; the questionnaire is a
   view onto it.** The same evidence answers SOC 2, SIG Lite, SIG
   Core, HECVAT, CAIQ, and the customer's bespoke form. Rebuild the
   view; never rebuild the evidence.
3. **The AI-specific controls are additive.** Standard SOC 2 / SIG
   do not fully cover model, data, and agent surfaces. The packet
   extends the baseline with an **AI control appendix** mapped to
   NIST AI RMF and (where generative models are in scope) NIST AI
   600-1.

> This exercise builds the **security-and-compliance artifact bundle**
> the customer's procurement/security reviewer reads. It is distinct
> from the data contract (exercise-04), the threat model
> (exercise-03), the vertical compliance matrix (exercise-02), and
> the supply-chain provenance package (exercise-05). The packet
> *links* to those artifacts; it does not duplicate them.

SOC 2 is governed by the AICPA Trust Services Criteria (TSC).
Security (the "Common Criteria," CC-series) is required in every
SOC 2; Availability, Processing Integrity, Confidentiality, and
Privacy are optional categories the customer may require. See the
AICPA TSC: <https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services>.

SIG is the Shared Assessments Standardized Information Gathering
questionnaire, with **SIG Lite** and **SIG Core** tiers. See
<https://sharedassessments.org/sig/>.

<!-- pilot-signoff reminder: SIG is versioned annually; confirm the exact current naming of SIG tiers and the latest release year at pilot signoff. -->

## 2. Worked answer and implementation

### 2.1 Pilot context (concrete scenario the packet answers for)

Reuse the pilot archetypes from prior modules so the evidence choices
are grounded:

- **U-01** Contract-intake triage — mid-sized regulated US customer
  (Archetype A). SOC 2 Type II required; SIG Lite expected; no PHI
  by design.
- **U-02** SOC 2 evidence collection — EU-residency customer
  (Archetype B). SOC 2 Type II + GDPR DPA + EU data residency
  required; sub-processor transparency required.
- **U-03** On-call triage copilot — air-gapped customer (Archetype
  C). No SOC 2 Type II delivery possible for the agent runtime
  (customer runs the control plane); vendor SOC 2 of the SDK /
  model gateway still in scope.

The packet below is written for **U-02** (the hardest typical case);
footnotes note where U-01 and U-03 diverge.

### 2.2 Evidence packet folder structure (repeatable across pilots)

```
evidence-packet/
├── 00-index/
│   ├── README.md                      # this document; map of the packet
│   ├── cover-letter.md                # pilot-specific cover note
│   └── crosswalk.csv                  # question_id → artifact_path for every form
├── 01-reports/
│   ├── soc2-type2-YYYY.pdf            # under NDA, redacted if public share
│   ├── soc3-YYYY.pdf                  # if public share needed
│   ├── pen-test-summary-YYYY.pdf      # third-party, recent (≤12 months)
│   └── bridge-letter.pdf              # if audit period doesn't cover now
├── 02-policies/
│   ├── information-security-policy.md
│   ├── acceptable-use-policy.md
│   ├── access-control-policy.md
│   ├── change-management-policy.md
│   ├── incident-response-policy.md
│   ├── business-continuity-dr-plan.md
│   ├── vendor-risk-management-policy.md
│   ├── secure-sdlc-policy.md
│   └── data-classification-handling-policy.md
├── 03-controls-evidence/
│   ├── identity-mfa-config-screenshots/
│   ├── logging-retention-example.json
│   ├── backup-restore-test-report.md
│   ├── change-tickets-sample.csv
│   └── access-review-last-quarter.csv
├── 04-crypto/
│   ├── tls-config.md
│   ├── at-rest-encryption-matrix.csv
│   ├── key-management-overview.md
│   └── byok-support.md                # points at exercise-04
├── 05-data-contract/
│   ├── zero-retention-statement.md    # points at exercise-04
│   ├── residency-statement.md         # points at exercise-04
│   ├── sub-processors.csv             # name, purpose, region, data types
│   ├── dpa-template.pdf
│   └── scc-annex-eu.pdf
├── 06-ai-appendix/
│   ├── nist-ai-rmf-crosswalk.csv      # Govern/Map/Measure/Manage per control
│   ├── nist-ai-600-1-crosswalk.csv    # GenAI profile mapping
│   ├── owasp-ml-top-10-mapping.csv    # points at exercise-03
│   ├── model-cards/                   # for each model / version served
│   ├── prompt-and-system-controls.md
│   ├── eval-and-red-team-summary.md   # points at mod-107
│   ├── human-in-the-loop-design.md    # points at mod-106
│   └── supply-chain-package/          # points at exercise-05 (MLBOM, SLSA)
├── 07-shared-responsibility/
│   ├── rasci.md                       # who owns what, across vendor/customer
│   └── diagram.png
└── 08-trust-center/
    └── links.md                       # public trust page; redactable artifacts
```

Each top-level folder has a one-page README that lists its contents
and the questionnaire questions it answers.

### 2.3 Worked questionnaire responses (illustrative)

The structure below is the template to reuse per question.

Format per answer: **Q-ID → short response → evidence pointers →
caveats**.

#### SOC 2 Security (CC-series) representative answers

- **CC1 Control Environment / Governance**
  `02-policies/information-security-policy.md`;
  signed policy register with annual review dates;
  the SOC 2 Type II report §CC1 in `01-reports/`.
- **CC2 Communication and Information** — org-chart role list; policy
  distribution record in HRIS; onboarding completion log in
  `03-controls-evidence/`.
- **CC3 Risk Assessment** — annual risk assessment memo plus
  per-pilot risk register (the deliverable from mod-102 exercise-02);
  AI-specific risks pulled from `06-ai-appendix/nist-ai-rmf-crosswalk.csv`.
- **CC4 Monitoring Activities** — internal audit calendar; last
  quarter's control-testing record; vulnerability-management SLA
  evidence.
- **CC5 Control Activities** — change-management ticket sample;
  branch-protection screenshot; code-review policy.
- **CC6 Logical / Physical Access**
  - CC6.1 SSO + MFA → `03-controls-evidence/identity-mfa-config-screenshots/`
  - CC6.2 Access provisioning → SCIM workflow evidence
  - CC6.3 Least privilege → `exercise-04-negotiate-the-data-contract-zero-retention-byok-residency/` + mod-106 exercise-04 permission matrix
  - CC6.6 Logical boundary → network diagram + tenant-isolation note
  - CC6.7 Transmission encryption → `04-crypto/tls-config.md`
  - CC6.8 Prevention/detection of malicious code → EDR/AV scope note
- **CC7 System Operations** — monitoring, incident handling,
  vulnerability management evidence; cite mod-110 oncall and
  observability artifacts.
- **CC8 Change Management** — segregation of duties, pre-prod
  gating; SDLC policy; sample promoted-change ticket.
- **CC9 Risk Mitigation** — vendor risk management policy +
  sub-processor list (`05-data-contract/sub-processors.csv`);
  insurance summary if contractually required.

Each answer is short (3–6 lines) and points at the evidence rather
than restating it.

#### Optional TSCs the customer may enable

- **Availability**: uptime targets, backup/restore test results
  (`03-controls-evidence/backup-restore-test-report.md`), DR tabletop
  summary, RTO/RPO values signed off.
- **Processing Integrity**: for an AI product this includes **eval
  coverage** and **model-output integrity checks** — cite mod-107
  eval-gated CI/CD and the exit-eval report.
- **Confidentiality**: data classification and handling policy;
  data-retention and deletion evidence; encryption key scope.
- **Privacy**: GDPR DPA + SCCs if EU data; data-subject-rights
  workflow; DPO contact (if appointed).

#### SIG Core / Lite representative mappings

SIG questions reuse the same evidence as SOC 2. Keep the mapping in
`00-index/crosswalk.csv` so the vendor answers one evidence set and
regenerates the questionnaire view mechanically.

Category examples:

- **Enterprise Risk Management** → CC3 answers.
- **Security Policy** → policy register + annual review record.
- **Access Control** → CC6 bundle.
- **Application Security** → secure-SDLC policy + SAST/SCA output
  summary + supply-chain package (`06-ai-appendix/supply-chain-package/`,
  which points at exercise-05 MLBOM/SLSA).
- **Cryptography / Key Management** → `04-crypto/` bundle +
  BYOK statement (exercise-04).
- **Incident Event / Communications Management** → IR policy, last
  exercise summary, notification SLAs from DPA.
- **Supplier / Third-Party / Nth-Party** → `05-data-contract/sub-processors.csv`
  including the model/API provider.
- **Server Security / Endpoint Security** → hardened baseline +
  EDR coverage; for air-gapped (U-03) pilots, customer-owned
  endpoint posture is shared-responsibility — see the RASCI.
- **Privacy** → DPA, SCCs, retention/deletion, DSAR workflow.
- **Artificial Intelligence** → `06-ai-appendix/` (see §2.4).

<!-- pilot-signoff reminder: SIG's AI-specific domain naming has evolved; confirm the current SIG category label for AI/ML controls at pilot signoff against https://sharedassessments.org/sig/. -->

### 2.4 The AI control appendix (what's new vs standard SOC 2 / SIG)

Standard SOC 2 / SIG do not cover model, prompt, retrieval, agent,
or eval surfaces. The appendix fills the gap and is **mapped
line-by-line to NIST AI RMF and NIST AI 600-1** so the customer's
security team can place the claims on a standards basis they trust.

Required contents:

- **NIST AI RMF crosswalk** (`06-ai-appendix/nist-ai-rmf-crosswalk.csv`).
  Columns: `rmf_function` (Govern / Map / Measure / Manage),
  `rmf_subcategory_id`, `control_description`, `pilot_evidence_path`,
  `owner`, `status`. One row per applicable subcategory.
  Source: <https://www.nist.gov/itl/ai-risk-management-framework>.
- **NIST AI 600-1 (Generative AI Profile) crosswalk**
  (`06-ai-appendix/nist-ai-600-1-crosswalk.csv`) for pilots that
  use generative models. Maps each GAI risk the profile enumerates
  to a control in this packet, a mitigation in the pilot design, or
  an accepted residual risk. Source:
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>.
- **OWASP Machine Learning Security Top 10 mapping**
  (`06-ai-appendix/owasp-ml-top-10-mapping.csv`) — each of the
  official project's top-10 categories mapped to a mitigation or
  marked Not Applicable with a reason. Source:
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  <!-- pilot-signoff reminder: cite the exact top-10 list version in effect at pilot signoff; the project versions its list and item numbering has changed over time. -->
- **Model cards** per served model (vendor-supplied); include
  version, intended use, evaluation summary, and known
  limitations.
- **Prompt and system-prompt controls** — version-pinned system
  prompts in a signed store; change ledger; incident-triggered
  review. Links out to mod-104 and mod-106 exercise-02 artifacts.
- **Eval and red-team summary** — references mod-107 exit-eval and
  this module's exercise-03 OWASP LLM/agentic threat model.
- **Human-in-the-loop design** — references mod-106 exercise-03 HITL
  tiers.
- **Supply chain package** — references this module's exercise-05
  (MLBOM, SLSA, model scan). Procurement will ask.

### 2.5 Shared-responsibility matrix (`07-shared-responsibility/rasci.md`)

Every pilot has controls the customer owns, not the vendor. A
shared-responsibility matrix prevents answer drift. Minimum columns:
`control`, `vendor_role`, `customer_role`, `evidence_location`.
Roles use **RASCI** semantics (Responsible / Accountable / Support
/ Consulted / Informed). Representative rows:

| Control | Vendor | Customer | Evidence |
|---|---|---|---|
| Pilot-user provisioning in customer SSO | Consulted | Responsible / Accountable | Customer IAM runbook |
| Vendor service account lifecycle | Responsible / Accountable | Informed | `03-controls-evidence/access-review-last-quarter.csv` |
| Model API key custody (non-BYOK) | Responsible / Accountable | Informed | `04-crypto/key-management-overview.md` |
| Model API key custody (BYOK) | Consulted | Responsible / Accountable | `04-crypto/byok-support.md` → exercise-04 |
| Production data in prompts | Support | Responsible / Accountable | Customer DLP policy; mod-105 retriever ACLs |
| Agent-initiated write actions in customer systems | Support | Responsible / Accountable | mod-106 exercise-03 HITL design |
| Audit log retention of agent calls | Responsible for emission | Accountable for retention and SIEM ingest | mod-110 observability |

For the air-gapped U-03 customer, most control ownership shifts
left to the customer; the vendor's claim is "evidence packet for
the shipped artifacts (SDK, model wrappers, build provenance)
only."

### 2.6 Trust center and NDA handling

- The **public trust center** (e.g., a Trust / Security page)
  hosts the artifacts that can be shared without NDA (policies'
  titles, SOC 3, high-level architecture, sub-processor list).
  As a practitioner implementation example, see the VeriSwarm
  Trust Center at <https://veriswarm.ai/trust>.
- **Under NDA**: the SOC 2 Type II report (full), pen test full
  report, DR test report, detailed network diagram. Flag each
  NDA-gated artifact in `00-index/README.md`.
- **Watermark and expire**: NDA PDFs carry a per-recipient
  watermark and a view expiry. Customer sign-off records are the
  IR evidence if a leak is later alleged.

### 2.7 Lifecycle — keeping the packet green

The packet is not a one-time snapshot.

- **Re-cut per pilot**: `00-index/cover-letter.md` is pilot-specific;
  everything else is reused.
- **Update triggers**: SOC 2 audit rolled; new sub-processor; model
  vendor change; policy revision; new vertical scope; incident
  retrospective.
- **Freshness ceilings**: SOC 2 Type II within audit period + bridge
  letter; pen test within 12 months; policies within annual review;
  AI appendix refreshed with each model version shipped.
- **Ownership**: Security (Accountable); Legal (DPA, SCCs); FDE
  (AI appendix per pilot); Compliance (audit cadence).

## 3. Validation steps

Before the packet is customer-ready:

1. **Every questionnaire answer points at a path in the packet.**
   `grep` the responses — any answer without a path is a gap.
2. **Every path in the packet is referenced by at least one
   answer.** Orphans either get retired or get referenced.
3. **Shared-responsibility matrix is signed on both sides.** No
   "we'll figure it out at kickoff."
4. **Dates are captured.** SOC 2 Type II audit period, pen test
   date, policies' last-review dates, model cards' versions.
5. **AI appendix is not empty.** Crosswalks exist for NIST AI RMF
   and (if GenAI) NIST AI 600-1; empty crosswalks are the common
   failure.
6. **Sub-processor list includes the model/API provider and any
   evaluator-as-LLM provider.** Missing the model vendor from the
   sub-processor list is a frequent oversight.
7. **Trust center vs NDA split is explicit.** Nothing NDA-only
   is linked from the public trust page.
8. **The packet rebuilds mechanically.** A script (or at minimum
   a Makefile) regenerates `00-index/crosswalk.csv` from the per-folder
   READMEs so reviewers can replay the view.
9. **Residual risks have owners.** Any question answered "No" or
   "Compensating control" has an owner and a review date in the
   risk register.
10. **Form variants reuse the evidence**, not the answers. Running
    the HECVAT or CAIQ against the same packet should require only
    a different `crosswalk.csv`.

## 4. Rubric / review checklist

Score 0–2 per dimension. 20/28 passes before customer delivery.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Every answer cites an artifact | <50% cite | Most cite, some don't | 100% cite with paths |
| Evidence packet exists as a repeatable folder structure | Files in email | Folder but ad-hoc | Templated, version-controlled |
| SOC 2 Trust Services Criteria coverage | Security partial | Security complete | Security + customer-required optional TSCs |
| SIG crosswalk | Hand-filled | Partial automation | Generated from `crosswalk.csv` |
| AI appendix — NIST AI RMF mapping | None | Partial | Govern / Map / Measure / Manage covered |
| AI appendix — NIST AI 600-1 mapping (GenAI pilots) | None | Partial | Each GAI risk mapped |
| OWASP ML Top 10 mapping | None | Unversioned | Versioned at signoff |
| Sub-processor list | Missing model vendor | Present but stale | Present, dated, includes AI providers |
| Shared-responsibility matrix | None | Narrative only | RASCI matrix signed |
| Pen test + bridge letter freshness | >12 months | 7–12 months | ≤12 months + bridge if needed |
| Policies current | Undated | Within 18 months | Within 12 months + review date |
| Trust center / NDA split | Confused | Separated | Signed access + watermark + expiry |
| Sales → security review re-use | Rebuild each time | Partial template | Same packet, swap `crosswalk.csv` |
| Lifecycle triggers defined | None | Named | Calendared + owner |

## 5. Common mistakes

- **Writing answers before assembling evidence.** The answer is
  the view; the evidence is the source. Reverse this and every
  pilot rewrites every answer.
- **Conflating SOC 2 and ISO 27001.** They overlap but are not the
  same evidence; customers who ask for both are not asking twice.
  Keep separate (but linked) crosswalks.
- **Skipping the Processing Integrity criterion for AI products.**
  For a model-producing product, output integrity (evals, red
  team, HITL) belongs in Processing Integrity, not hand-waved
  into Security.
- **Omitting the model vendor from sub-processors.** The model API
  is a sub-processor under GDPR; omitting it is a data-contract
  issue (exercise-04), not a mere paperwork oversight.
- **"We follow NIST AI RMF" with no crosswalk.** A claim without a
  crosswalk is marketing. Customers' security teams know.
- **Letting the SOC 2 Type II lapse past the bridge letter window.**
  Bridge letters cover gaps up to a stated date; past that, your
  claim becomes "Type II historical plus unaudited current."
- **Treating the public trust page as the packet.** The public
  page is the invitation; the packet is the review.
- **One-size-fits-all RASCI.** A hosted SaaS pilot and an air-gapped
  on-prem pilot have different splits. Keep a template plus a
  per-pilot copy.
- **AI appendix is a single paragraph.** "We follow OWASP and NIST"
  is not an appendix. Named controls per subcategory with evidence
  paths is an appendix.
- **No change ledger.** Policy edits without a dated change ledger
  break the audit assertion that policies are reviewed and owned.

## 6. References

- **AICPA — SOC Suite / Trust Services Criteria.** Authoritative
  source for the SOC 2 TSC (Security / Availability / Processing
  Integrity / Confidentiality / Privacy) and the Common Criteria
  numbering used in §2.3.
  <https://www.aicpa-cima.com/resources/landing/system-and-organization-controls-soc-suite-of-services>
- **Shared Assessments — SIG (Standardized Information Gathering).**
  Authoritative source for SIG Lite / SIG Core and the SIG
  domain structure cited in §2.3.
  <https://sharedassessments.org/sig/>
- **NIST AI Risk Management Framework.** The baseline for the AI
  appendix crosswalk; Govern / Map / Measure / Manage are the
  four functions mapped in `06-ai-appendix/nist-ai-rmf-crosswalk.csv`.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **NIST AI 600-1 — Generative AI Profile.** The GenAI-specific
  extension to the AI RMF, used for the `nist-ai-600-1-crosswalk.csv`.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- **OWASP Machine Learning Security Top 10.** The current list
  pinned at signoff for `owasp-ml-top-10-mapping.csv`.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Threat techniques referenced by the AI
  appendix for red-team and threat-model contents (see
  exercise-03).
  <https://atlas.mitre.org/>
- **VeriSwarm Trust Center** (practitioner implementation example
  of a public trust page with downloadable artifacts under NDA):
  <https://veriswarm.ai/trust>.
- Companion exercises: exercise-02 (vertical compliance matrix —
  HIPAA / FedRAMP / EU AI Act), exercise-03 (OWASP LLM / agentic
  threat model), exercise-04 (data contract — zero retention /
  BYOK / residency), exercise-05 (AI supply chain — MLBOM / SLSA /
  modelscan).
- Companion modules: mod-102 exercise-02 (pilot risk register
  this packet pulls AI risks from); mod-104 (gateway and model
  controls evidence); mod-105 (retriever ACLs and grounding);
  mod-106 (agentic HITL and permission matrix); mod-107
  (eval-gated CI/CD and exit-eval); mod-110 (observability /
  on-call / audit retention).

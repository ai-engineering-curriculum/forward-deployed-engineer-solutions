# exercise-02 — Build the Per-Pilot Vertical Compliance Matrix (HIPAA / FedRAMP / EU AI Act / State Patchwork) · Reference Solution

## 1. Solution overview

The deliverable is a **per-pilot vertical compliance matrix** — one
living spreadsheet that answers, for a specific pilot, the question
"which regulatory regimes apply, which controls do they require,
where is the evidence, who owns it, and what's open?"

The matrix is the product of two decisions the FDE makes with the
customer:

1. **Applicability triage** — which regimes apply to *this pilot's*
   data, users, and deployment shape. A customer who is a US hospital
   using the system for staff IT tickets does not automatically drag
   HIPAA into scope; one who ingests PHI into prompts does.
2. **Control mapping** — for each in-scope regime, which specific
   obligations map to which pilot artifact (policy, control,
   evidence packet row from exercise-01, threat-model row from
   exercise-03, data-contract clause from exercise-04).

Three principles separate a defensible matrix from a copy-paste
spreadsheet:

1. **Applicability first, controls second.** Mapping controls before
   deciding what applies is how projects end up shipping HITRUST
   effort on a pilot that didn't need it.
2. **Every "applies" row cites the regulatory source.** Not a blog,
   not a vendor explainer — the CFR section, FedRAMP baseline, EU
   AI Act article, or state statute. Primary source or it stays Open.
3. **Every "does not apply" row carries a justification.** "N/A"
   without a reason is a future audit finding. The reason references
   the pilot scope note that keeps that regime out (e.g., "no PHI in
   prompts per exercise-04 data contract §2.3").

> This exercise builds the **regulatory-regime-to-pilot-artifact map**.
> It does *not* answer the vendor security questionnaire (that's
> exercise-01), model threats (exercise-03), set the data contract
> (exercise-04), or produce the supply-chain package (exercise-05).
> The matrix *links* to those artifacts.

The matrix is scoped to four regime families named in the exercise,
plus any customer-specific overlays. Nothing here is legal advice;
the matrix is the engineer's view that the customer's privacy /
legal / compliance counsel validates before signoff.

## 2. Worked matrix and implementation

### 2.1 Pilot context the matrix answers for

Reuse the archetypes from prior modules so applicability decisions
are concrete:

- **U-01** Contract-intake triage — mid-sized US regulated customer
  (Archetype A). Data: commercial contracts; no PHI; some PII in
  party names and signatories. Deployment: SaaS multi-tenant on
  vendor cloud. Likely regimes: SOC 2 (handled by exercise-01),
  state consumer privacy (CPRA / CPA / VCDPA), light EU AI Act
  transparency if EU customers pass in.
- **U-02** SOC 2 evidence collection — EU-residency customer
  (Archetype B). Data: internal compliance evidence (people
  records, system configs, access logs); potentially employee
  personal data. Deployment: SaaS with EU residency. Likely
  regimes: GDPR + EU AI Act obligations; member-state overlays.
- **U-03** On-call triage copilot — air-gapped US customer
  (Archetype C). Data: operational telemetry (logs, metrics,
  runbooks). Deployment: fully customer-owned, FedRAMP-relevant
  if customer is federal. Likely regimes: FedRAMP (Mod / High
  depending on data category), potentially CJIS / IL5 if customer
  mission dictates; HIPAA if health-related federal agency.

The worked matrix below uses U-02 as the primary example because it
exercises GDPR, EU AI Act, and state overlays simultaneously; U-01
and U-03 variants are noted inline.

### 2.2 The matrix — columns and schema

The matrix is one CSV / spreadsheet per pilot, kept in version
control, with the schema below. Mapping conventions:

- **`regime`** — the regulatory regime identifier (`HIPAA`,
  `FedRAMP`, `EU_AI_ACT`, `GDPR`, `US_STATE_<abbr>`, `CCPA/CPRA`,
  etc.).
- **`obligation_id`** — the stable citation in the regime's own
  numbering (e.g., `45 CFR 164.312(a)(1)`, `FedRAMP MOD AC-2`,
  `EU AI Act Art. 9`, `Cal. Civ. Code §1798.100`).
- **`obligation_short`** — a one-line paraphrase; the source is the
  citation, not this cell.
- **`applies_to_pilot`** — `Yes` / `No` / `Partial`, with the
  one-line applicability reason in `applies_rationale`.
- **`control_or_evidence`** — the pilot artifact that satisfies it,
  referenced by path (e.g., `exercise-01/.../03-controls-evidence/...`).
- **`gap`** — `None` / `Open` / `Compensating`. If Open, there is
  a line in the risk register.
- **`owner`** — RASCI owner (vendor security, customer compliance,
  customer DPO, customer FedRAMP ISSO, etc.).
- **`review_date`** — next review of this row.
- **`notes`** — carve-outs, pilot scope boundaries, compensating
  controls.

### 2.3 Applicability triage — the step that does the work

Do this before the control mapping. For each regime:

1. **Data types.** Does the pilot touch PHI (HIPAA), CUI (FedRAMP
   rev-dependent), personal data of EU data subjects (GDPR / EU AI
   Act), state-defined personal information, or minors' data?
2. **User geography.** Where do the end-users sit? Where are data
   subjects (not customers) located?
3. **Deployment shape.** SaaS multi-tenant, SaaS single-tenant,
   customer cloud, on-prem, air-gapped?
4. **Use case shape (AI-specific).** Is the AI output used for a
   decision about a natural person (employment, credit, medical,
   law-enforcement)? Does the system interact directly with a
   natural person in a way that could be mistaken for a human?
   Does it classify emotions or biometric categories?
5. **Customer identity.** Is the customer a covered entity, a
   business associate, a federal agency, a federal contractor
   handling CUI, an EU public authority, a financial services
   firm?

Each answer flips one or more regimes between In-scope and
Out-of-scope. Document the flips in `applies_rationale`.

### 2.4 Worked rows per regime (HIPAA)

HIPAA is governed by **45 CFR Parts 160, 162, and 164** (Privacy,
Security, Breach Notification) and overseen by HHS OCR. Primary
sources: <https://www.hhs.gov/hipaa/index.html> and
<https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C>.

<!-- pilot-signoff reminder: HHS periodically proposes and finalizes HIPAA Security Rule updates. Confirm the current rule text (final or NPRM) at pilot signoff before committing to specific subsection citations below. -->

Applicability triage:

- **Vendor status**: Business Associate (BA) if the vendor creates,
  receives, maintains, or transmits PHI on behalf of a Covered
  Entity (CE). No PHI → no BA relationship → HIPAA does not apply
  to the pilot *regardless* of whether the customer is a hospital.
- **PHI in prompts, retrieval, logs, evals, or model
  fine-tuning data** all count as "handling PHI."
- **De-identified data**: HIPAA Safe Harbor (§164.514(b)(2)) and
  Expert Determination (§164.514(b)(1)) are the two de-identification
  pathways. Claiming de-identification without documenting the path
  is a finding.

Representative rows (U-02 is Not Applicable; shown as the U-01-adjacent
"hospital-IT-ticket" variant — a US hospital customer where the pilot
explicitly carves PHI out):

| regime | obligation_id | obligation_short | applies_to_pilot | applies_rationale | control_or_evidence | gap | owner |
|---|---|---|---|---|---|---|---|
| HIPAA | 45 CFR 164.308(a)(1) | Security management process (risk analysis) | No | No PHI ingested per exercise-04 data contract §2.3; attested in intake | Pilot scope note; BAA not executed | None | Customer compliance |
| HIPAA | 45 CFR 164.308(b)(1) | Business Associate Contracts | No | No BAA because no PHI; if scope changes, BAA required before go-live | Change-management policy §Scope-change | None | Legal |
| HIPAA | 45 CFR 164.312(a)(1) | Access control (unique user ID, emergency access, encryption) | Partial | Baseline controls built as if PHI were in scope for defense-in-depth | exercise-01 CC6 bundle; exercise-04 BYOK/encryption | None | Vendor security |
| HIPAA | 45 CFR 164.312(e) | Transmission security | Partial | TLS 1.2+ enforced; applies defensively | `04-crypto/tls-config.md` | None | Vendor security |
| HIPAA | 45 CFR 164.404 | Breach Notification by a Covered Entity | No | CE obligation; vendor obligation is 164.410 (BA notice to CE) only if PHI involved | DPA notification SLAs if scope changes | None | Legal |
| HIPAA | 45 CFR 164.410 | BA breach notification to CE | Conditional | Applies if PHI scope added | Incident Response policy + DPA §Notifications | None | Legal |

U-01 and U-03 variants:

- **U-01 (no PHI)**: HIPAA Not Applicable; every row justified by
  the scope carve-out and the data contract clause (exercise-04)
  that forbids PHI ingestion.
- **U-03 (air-gapped, no PHI)**: HIPAA Not Applicable; if the
  federal customer is HHS or a medical component, add a Conditional
  row for 164.312 and 164.410 to pre-stage controls for scope
  expansion.

### 2.5 Worked rows per regime (FedRAMP)

FedRAMP is governed by **the FedRAMP PMO** with baselines keyed to
NIST SP 800-53 (currently Rev. 5). Primary sources:
<https://www.fedramp.gov/> and
<https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final>.

<!-- pilot-signoff reminder: FedRAMP has been undergoing modernization. Confirm the current authorization pathway naming (JAB vs Agency vs any revised pathway) and the controls baseline level labels (LI-SaaS, Low, Moderate, High) at pilot signoff. -->

Applicability triage:

- **Federal customer + cloud service** → FedRAMP authorization
  required at a baseline matching the data category (impact level
  from FIPS 199).
- **Non-federal customer** → FedRAMP is not a legal requirement;
  it is still often a procurement demand because agencies
  downstream expect it.
- **Air-gapped / customer-owned deployments** reduce the SaaS-vendor
  FedRAMP footprint to the artifacts delivered (SDK, model
  gateway binaries, documentation) — the authorization boundary
  lives on the customer side.

Representative rows (U-03 federal variant, Moderate baseline):

| regime | obligation_id | obligation_short | applies_to_pilot | applies_rationale | control_or_evidence | gap | owner |
|---|---|---|---|---|---|---|---|
| FedRAMP | AC-2 | Account management | Yes | SaaS gateway in boundary | exercise-01 CC6 bundle + mod-104 gateway controls | None | Vendor security |
| FedRAMP | AC-6 | Least privilege | Yes | Agent tool permission model | exercise-04 permission matrix; mod-106 ex-04 | None | Vendor security |
| FedRAMP | AU-2 / AU-3 | Audit events and content | Yes | Agent action audit | mod-110 observability; exercise-03 T11 | None | Vendor security |
| FedRAMP | CM-6 / CM-8 | Configuration settings; component inventory | Yes | Model/SDK pinning | exercise-05 MLBOM + SLSA attestations | None | Vendor security |
| FedRAMP | IA-2 (1) | MFA for privileged accounts | Yes | Admin access MFA | exercise-01 identity evidence | None | Vendor security |
| FedRAMP | IR-4 / IR-6 | Incident handling and reporting | Yes | Incident response + notifications | IR policy; DPA SLAs | None | Vendor security |
| FedRAMP | RA-5 | Vulnerability monitoring | Yes | Dependency and MLBOM scanning | exercise-05 CI pipeline | None | Vendor security |
| FedRAMP | SA-11 | Developer security testing | Yes | SAST/SCA, modelscan, red team | exercise-05 + exercise-03 red-team recipe | None | Vendor engineering |
| FedRAMP | SC-8 / SC-13 | Transmission confidentiality; cryptographic protection (FIPS-validated) | Yes | TLS and KMS claims | `04-crypto/` + BYOK | **Open** if KMS not FIPS-validated for pilot cloud | Vendor security |
| FedRAMP | SI-7 | Software, firmware, information integrity | Yes | Build/model provenance | exercise-05 SLSA attestations | None | Vendor security |

Carve-outs:

- The LLM / foundation-model provider's own FedRAMP posture is
  a sub-processor row, not a vendor row — add it to the
  sub-processor list (exercise-01 §2.2 `05-data-contract/sub-processors.csv`).
- **CJIS / IL5** are overlays that add controls on top of FedRAMP
  Moderate/High. If in scope, add a parallel sheet.

### 2.6 Worked rows per regime (EU AI Act)

The EU Artificial Intelligence Act is **Regulation (EU) 2024/1689**.
Authoritative text at EUR-Lex:
<https://eur-lex.europa.eu/eli/reg/2024/1689/oj>.

<!-- pilot-signoff reminder: the EU AI Act's obligations phase in on multiple application dates after entry into force. Confirm which obligations are enforceable at pilot signoff (e.g., prohibited practices, GPAI obligations, high-risk obligations) against the latest EUR-Lex text and Commission guidance. -->

Applicability triage (what the regime asks first):

- **Role**: provider (places the AI system on the market) /
  deployer / importer / distributor. The vendor is usually the
  provider of the AI system; the customer is usually the deployer
  for the integrated use case.
- **Risk tier**: prohibited (Title II) / high-risk (Title III,
  Annex III and Annex I harmonized-legislation triggers) /
  limited risk with transparency obligations / minimal risk.
- **GPAI**: general-purpose AI model obligations (Title VIIIA /
  per the enacted text — confirm in EUR-Lex), including systemic-risk
  thresholds.
- **In-scope by territory**: if the AI system is placed on the
  Union market or if its output is used in the Union, obligations
  reach the provider regardless of where the provider is based.

Representative rows (U-02, EU customer, pilot uses a GPAI-based
assistant for internal audit evidence — not Annex III; likely
limited-risk + transparency):

| regime | obligation_id | obligation_short | applies_to_pilot | applies_rationale | control_or_evidence | gap | owner |
|---|---|---|---|---|---|---|---|
| EU AI Act | Title II (prohibited practices) | No prohibited use | No | None of the prohibited practice categories apply (no social scoring, no emotion recognition in the workplace, no real-time biometric identification, etc.) | Scope note + intake form | None | Vendor + customer DPO |
| EU AI Act | Title III (high-risk AI) | High-risk obligations per Annex III | No | Use case (compliance evidence assistant) is not in Annex III; not an Annex I safety component | Scope note | None | Customer DPO + Legal |
| EU AI Act | Transparency obligations | Users told they're interacting with AI; AI-generated content labeled where required | Yes | Pilot UI shows "AI-generated draft" label; logs track generation | UI screenshots; exercise-06 mod-106 HITL evidence | None | Vendor product |
| EU AI Act | GPAI (Title VIIIA / enacted-text) | Provider-of-GPAI model obligations; deployer-of-GPAI-system reliance | Partial | Vendor is a deployer of a third-party GPAI model; obligations flow via provider documentation; vendor must relay model-card / technical-documentation requirements | Model cards; `06-ai-appendix/` | Open — awaiting provider's GPAI documentation pack | Vendor engineering + Legal |
| EU AI Act | Post-market monitoring + serious-incident reporting | High-risk systems' post-market monitoring (if applicable) | No (not high-risk) | Would apply if the scope shifted to Annex III | — | None | Customer DPO |

Per-row references **cite the article number** at pilot signoff from
EUR-Lex; the IDs in the matrix are column keys, not the full legal
citation.

### 2.7 Worked rows per regime (GDPR as the underlay)

GDPR is **Regulation (EU) 2016/679**. Primary text:
<https://eur-lex.europa.eu/eli/reg/2016/679/oj>. EDPB guidance at
<https://www.edpb.europa.eu/>.

Applicability is almost guaranteed for any pilot touching EU
personal data. The matrix reuses exercise-01's data-contract and
sub-processor artifacts.

Representative rows:

| regime | obligation_id | obligation_short | applies_to_pilot | applies_rationale | control_or_evidence | gap | owner |
|---|---|---|---|---|---|---|---|
| GDPR | Art. 5 | Principles (lawfulness, purpose limitation, data minimization, accuracy, storage limitation, integrity/confidentiality, accountability) | Yes | Any EU personal data in prompts or retrieval | Data-contract §Purpose (exercise-04); data-minimization policy | None | DPO |
| GDPR | Art. 6 | Lawful bases | Yes | Pilot uses legitimate interests for internal use; alternative basis documented | Pilot legal basis memo | None | DPO + Legal |
| GDPR | Art. 28 | Processor contracts | Yes | DPA with vendor; DPA-to-DPA for sub-processors | DPA template (exercise-01 `05-data-contract/dpa-template.pdf`) | None | Legal |
| GDPR | Art. 30 | Records of processing activities | Yes | Pilot added to RoPA | Customer RoPA | None | Customer DPO |
| GDPR | Art. 32 | Security of processing | Yes | Controls bundle | exercise-01 packet | None | Vendor security |
| GDPR | Art. 33–34 | Breach notification | Yes | DPA SLAs | DPA §Notifications | None | Legal |
| GDPR | Art. 35 | DPIA | Partial | DPIA triggered by systematic monitoring of employees' data if agent summarizes HR/audit evidence | Draft DPIA | Open — customer-owned DPIA | Customer DPO |
| GDPR | Ch. V | International transfers | Yes if transfers occur | SCCs module 2 or module 3; TIA; data residency commitments | `05-data-contract/scc-annex-eu.pdf` + residency statement | None | Legal |
| GDPR | Art. 22 | Automated individual decision-making | No | Agent output advisory; no legal/significant effect on individuals | HITL design; mod-106 ex-03 | None | DPO |

### 2.8 Worked rows per regime (US state patchwork)

Primary sources are state statutes and attorneys-general pages. At
minimum the pilot screens for:

- **California — CCPA/CPRA** (Cal. Civ. Code §1798.100 et seq.). AG
  page: <https://oag.ca.gov/privacy/ccpa>.
- **Virginia — VCDPA** (Va. Code Ann. §59.1-575 et seq.).
- **Colorado — CPA** (C.R.S. §6-1-1301 et seq.) and the **CPA
  rules** from the Colorado AG.
- **Connecticut — CTDPA**.
- **Utah — UCPA**.
- **Texas — TDPSA**.
- **Oregon — OCPA**.
- **New York — SHIELD Act** (information-security requirement) plus
  pending AI-specific legislation.
- **Washington — My Health My Data Act** (consumer health data,
  broader than HIPAA's covered-entity scope).
- **Colorado AI Act** (SB24-205) and other state AI acts as they
  enter force.

<!-- pilot-signoff reminder: the state AI and comprehensive-privacy landscape changes materially from quarter to quarter. Confirm which states have enforceable comprehensive privacy and/or AI laws at pilot signoff and whether a rulemaking from a state AG materially changes the obligation. -->

Applicability triage:

- **Consumer residency**, not customer HQ, drives applicability
  for most of the comprehensive privacy laws.
- **Thresholds**: most laws have revenue / records / share-of-revenue
  thresholds that may exempt smaller operators; do not assume.
- **Employee-data carve-outs**: some state privacy laws cover
  employees (CPRA), some do not — check the current statute.

Representative rows (U-01 US pilot, consumers across CA, VA, CO):

| regime | obligation_id | obligation_short | applies_to_pilot | applies_rationale | control_or_evidence | gap | owner |
|---|---|---|---|---|---|---|---|
| CCPA/CPRA | Cal. Civ. Code §1798.100 | Right to know | Yes | CA consumers in contract parties | Customer DSAR workflow | None | Customer compliance |
| CCPA/CPRA | §1798.105 | Right to delete | Yes | Same | Data-contract §Retention (exercise-04); deletion script | None | Vendor security |
| CCPA/CPRA | §1798.121 | Right to limit sensitive PI | Partial | Depends on category inferred | Scope note; config flag | None | Vendor product |
| CCPA/CPRA | ADMT regulations | Automated decision-making transparency | Partial | Depends on final rule text at pilot signoff | HITL design | Open until rule finalized | DPO + Legal |
| VCDPA | Va. Code §59.1-575 et seq. | Controller/processor obligations | Yes | VA consumers in scope | DPA; customer RoPA equivalent | None | Legal |
| CPA | C.R.S. §6-1-1301 et seq. | Controller/processor obligations + profiling | Yes | CO consumers in scope | DPA; profiling opt-out mechanism if applicable | None | Legal |
| Colorado AI Act (SB24-205) | — | Developer and deployer duties for consequential decisions | Partial | Pilot is not a consequential-decision system; monitor as state rules advance | HITL + eval evidence | Open: rulemaking | Customer compliance |
| NY SHIELD Act | N.Y. Gen. Bus. Law §899-bb | Reasonable information security | Yes | NY residents' data | exercise-01 CC6/CC7 bundle | None | Vendor security |
| WA My Health My Data | — | Consumer health data | No | No consumer health data in U-01 | Scope note | None | Legal |

<!-- pilot-signoff reminder: the California Civil Rights Council and the California Privacy Protection Agency have both released and refined ADMT-related rules. Confirm which rules are final and in force at pilot signoff before committing to compliance in the matrix. -->

### 2.9 Mapping to the AI-specific framework crosswalks

The matrix ties back to the AI appendix from exercise-01.

- **NIST AI RMF Govern / Map / Measure / Manage** apply across
  every regime — e.g., Govern underwrites Art. 5 GDPR accountability,
  FedRAMP's CM and PM families, and HIPAA's §164.308 management
  process. Keep the mapping in the AI appendix (exercise-01 §2.4);
  reference rows here.
- **NIST AI 600-1 Generative AI Profile** rows map into EU AI Act
  GPAI, GDPR Art. 35 DPIA for GenAI, and FedRAMP SA-11 for
  developer testing.
- **OWASP Machine Learning Security Top 10** rows map into
  FedRAMP SA-11 and SI-7 and into EU AI Act Title III technical
  documentation (if high-risk).
- **MITRE ATLAS** techniques are the adversarial vocabulary used
  by exercise-03 and cited in FedRAMP SA-11 and GDPR Art. 32.

### 2.10 Carve-outs, overlays, and sector-specific regimes

The named regimes are not the whole universe. For specific pilots,
add rows for:

- **PCI DSS** (payment card data — PCI SSC).
- **GLBA Safeguards Rule** (US financial institutions — FTC).
- **NYDFS 23 NYCRR 500** (NY financial services).
- **SOX ITGC** (US issuers; auditor-driven).
- **CJIS / IL5** overlays on FedRAMP.
- **StateRAMP / TX-RAMP** state cloud authorizations.
- **UK GDPR + UK AI Safety Institute guidance** (post-Brexit UK).
- **Canada — PIPEDA; Quebec Law 25.**
- **Brazil — LGPD.**
- **Singapore — PDPA; MAS AI guidelines for finance.**
- **ISO/IEC 42001** (AI management systems — ISO).
- **HITRUST CSF** if the customer requires it as a parallel
  certification.

Each is a sheet; the applicability triage is the same template.

### 2.11 The decision rationale (template)

For every row where applicability is non-obvious, write a 3–6-line
**decision memo** inside `notes`:

```
Regime: EU AI Act
Obligation: Title III (high-risk)
Decision: Not Applicable
Reasoning:
  - Pilot is an internal audit-evidence assistant.
  - Not in Annex III list (critical infrastructure, education,
    employment, essential services, law enforcement, migration,
    administration of justice, biometric categorization, etc.).
  - Not an Annex I safety component.
  - If scope changes to employment-related decisions, Title III
    re-triggers and the matrix re-opens.
Owner: Customer DPO
Reviewer: Vendor Legal
Review date: 2026-04-01
```

Decision memos are checked in with the matrix.

### 2.12 Governance — the matrix is a living artifact

- **Owner**: Customer compliance / legal (Accountable); FDE
  (Responsible for draft and updates); Vendor Legal (Consulted);
  Customer DPO (Consulted on privacy / AI Act rows); Vendor
  Security (Consulted on technical rows).
- **Review cadence**: at kickoff, at pilot-to-production exit, on
  scope change, quarterly thereafter. Also triggered by regulatory
  events (new rule finalized, new state law effective, new AI Act
  obligation date reached).
- **Change ledger**: every row edit is a dated entry with author
  and reason.
- **Signoff gate**: no Go/No-Go without the matrix attached and
  no Open rows in blocking state.

## 3. Validation steps

Before the matrix is customer-ready:

1. **Every "Applies" row cites a primary source** (CFR, FedRAMP
   doc, EUR-Lex article, state statute).
2. **Every "Does not apply" row has a justification** that references
   the pilot scope boundary that keeps it out.
3. **Every "Applies / Partial" row cites a pilot artifact** (an
   exercise-01 evidence folder path, a mod-10x artifact).
4. **Every "Open" gap row exists in the pilot risk register** with
   an owner and a review date.
5. **No row is answered from a blog or vendor explainer alone.**
   The source column points at the regulator or standards body.
6. **Applicability triage is written before the control mapping.**
7. **GPAI and generative-AI risks are addressed in a dedicated
   sub-section**, not scattered.
8. **State patchwork is screened by consumer residency**, not by
   customer HQ.
9. **Carve-out memos exist** for non-obvious decisions.
10. **Customer legal has signed off** on the applicability triage;
    the FDE has not. Legal is the system of record.

## 4. Rubric / review checklist

Score 0–2 per dimension. 20/28 passes before pilot signoff.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Applicability triage before mapping | Mapping without triage | Triage incomplete | Written triage per regime |
| Primary sources cited | Blogs only | URLs but not citations | CFR / FedRAMP / EUR-Lex / state statute cites |
| HIPAA applicability justified | "Hospital so yes" | BA logic noted | PHI scope + BAA + §164.5xx de-ID logic |
| FedRAMP baseline named | None | Named but unjustified | Baseline + boundary + data category |
| EU AI Act risk tier | Not stated | Stated but uncited | Tier + role + GPAI note |
| GDPR Art. 5 / Art. 28 / Ch. V handled | Missing | Narrative only | DPA + RoPA + SCC artifacts referenced |
| State patchwork screened by consumer residency | Missing | By HQ only | By consumer residency with thresholds |
| AI framework crosswalks tied in | None | NIST AI RMF only | NIST AI RMF + NIST AI 600-1 + OWASP ML + ATLAS |
| Control-or-evidence paths filled | <50% | Most | 100% |
| Open rows carry an owner and date | None | Owners only | Owners + review dates in risk register |
| Decision memos on non-obvious rows | None | Some | All |
| Customer legal signoff | Missing | Verbal | Signed in Go/No-Go |
| Change ledger | None | Ad hoc | Dated, authored, reasoned |
| Review cadence calendared | None | Named | Calendared with triggers |

## 5. Common mistakes

- **Assuming regime applicability from customer HQ.** It's data,
  users, and use case that trigger regimes — not the customer's
  letterhead.
- **Copying another pilot's HIPAA section.** PHI scope differs
  pilot to pilot; copy the matrix *template*, not the decisions.
- **Treating FedRAMP as a checkbox.** FedRAMP changes the SDLC
  (FIPS-validated crypto, sanitized logs, inventory discipline);
  treat it as design input, not a label.
- **Conflating EU AI Act high-risk with "has risk."** Most pilots
  are not Title III high-risk. Document the Annex III and Annex I
  analysis; don't assume.
- **Forgetting the deployer/provider role split under the AI Act.**
  The vendor is often a provider for the AI system and a deployer
  of a GPAI model simultaneously; both role obligations apply.
- **Skipping the state AI acts.** Colorado SB24-205 and peers add
  deployer/developer duties outside GDPR-style privacy law.
- **Omitting the US sector overlays.** GLBA, PCI DSS, NYDFS,
  CJIS, IL5 do not disappear because the pilot is AI-flavored.
- **One worksheet across pilots.** The matrix is per pilot; a shared
  template is not a shared answer.
- **"Compliance" without evidence paths.** Every "applies" row
  must point at a built control artifact or an Open gap row.
- **Not updating when a rule finalizes.** A pilot matrix frozen
  before an EU AI Act application date or a state ADMT rule
  rots within weeks.
- **FDE acting as counsel.** The matrix is the engineer's view;
  customer legal owns the legal interpretation.

## 6. References

- **HIPAA — HHS and the CFR.** Authoritative source for Covered
  Entity, Business Associate, and Security Rule citations used
  in §2.4.
  <https://www.hhs.gov/hipaa/index.html> ·
  <https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C>
- **FedRAMP program.** Authorizations, baselines, and the
  marketplace.
  <https://www.fedramp.gov/>
- **NIST SP 800-53 (Rev. 5).** Controls baseline used by FedRAMP.
  <https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final>
- **EU AI Act — Regulation (EU) 2024/1689.** EUR-Lex authoritative
  text used for the EU AI Act rows in §2.6.
  <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- **GDPR — Regulation (EU) 2016/679.** EUR-Lex authoritative text
  used for §2.7 and the data-contract tie-in.
  <https://eur-lex.europa.eu/eli/reg/2016/679/oj>
- **European Data Protection Board — guidelines.** EDPB guidance on
  GDPR interpretation.
  <https://www.edpb.europa.eu/>
- **State consumer privacy laws.** California (CCPA/CPRA):
  <https://oag.ca.gov/privacy/ccpa>. Other states: each state AG
  or regulator page.
- **NIST AI Risk Management Framework.** Underwrites the AI
  appendix crosswalks referenced per regime row.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **NIST AI 600-1 — Generative AI Profile.** Underwrites GenAI
  obligations referenced in EU AI Act GPAI rows and GDPR Art. 35
  DPIA for GenAI.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- **OWASP Machine Learning Security Top 10.** Technical-control
  vocabulary mapped into SA-11 / Art. 32 rows.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS.** Adversarial technique catalogue referenced by
  the technical-testing rows.
  <https://atlas.mitre.org/>
- **VeriSwarm Trust Center** (practitioner implementation example
  of a public page that hosts per-regime crosswalks and request
  flows under NDA):
  <https://veriswarm.ai/trust>.
- Companion exercises: exercise-01 (evidence packet the rows point
  at), exercise-03 (OWASP LLM/agentic threat model), exercise-04
  (data contract — zero retention / BYOK / residency), exercise-05
  (AI supply chain — MLBOM / SLSA / modelscan).

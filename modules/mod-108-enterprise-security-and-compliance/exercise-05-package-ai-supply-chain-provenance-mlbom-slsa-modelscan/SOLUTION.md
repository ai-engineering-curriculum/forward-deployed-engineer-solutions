# exercise-05 — Package the AI Supply Chain: MLBOM, SLSA, modelscan · Reference Solution

## 1. Solution overview

The deliverable is a **signed supply-chain package** attached to
every release of the pilot's AI components — model artifacts,
prompt templates, retrieval indices, agent tool-code, and the SDK
that stitches them together. The package has three artifacts, each
with a specific job:

1. **MLBOM** — a Machine Learning Bill of Materials (an SBOM
   extended with model, dataset, and ML-pipeline components)
   emitted in **CycloneDX** format. It answers "what is in this
   build?"
2. **SLSA provenance attestation** — an **in-toto** statement
   emitted by the build system that answers "how was this build
   produced, by whom, from which source, with which steps?"
   Attested per **SLSA** levels.
3. **modelscan report** — a scan of each model file for unsafe
   serialized code (pickle gadgets, Keras lambda layers, etc.)
   that answers "does the model artifact execute arbitrary code
   on load?"

Three principles separate a defensible package from a checkbox:

1. **Provenance is a verification, not a claim.** The build
   emits attestations; the deploy and the runtime *verify* them.
   An attestation that is never verified is a sticker.
2. **Models are software.** They have a source (training code +
   data), a build (training run), a format with known hazards
   (pickle, joblib, safetensors), and a lifecycle. An MLBOM
   that treats a model file as an opaque blob is not an MLBOM.
3. **The package is a gate, not a receipt.** CI must fail the
   build when MLBOM is incomplete, when SLSA provenance is
   missing, when modelscan reports high-severity findings, and
   when signatures do not verify.

> This exercise builds the **supply-chain package** the evidence
> packet (exercise-01) references under
> `06-ai-appendix/supply-chain-package/`, the regime matrix
> (exercise-02) cites for FedRAMP CM-8 / SI-7 / SA-11 and EU AI
> Act Title III technical documentation, the threat model
> (exercise-03) cites for L4 / A14, and the data contract
> (exercise-04) cites for the "no unverified model artifact in
> production" clause.

Primary references:

- **CycloneDX** specification (including the ML-BOM extensions
  owned by the OWASP CycloneDX project).
  <https://cyclonedx.org/> ·
  <https://cyclonedx.org/capabilities/mlbom/>
- **SLSA** — Supply-chain Levels for Software Artifacts (an
  OpenSSF project).
  <https://slsa.dev/>
- **in-toto** attestations — the signed statement format SLSA
  provenance uses.
  <https://in-toto.io/> ·
  <https://github.com/in-toto/attestation>
- **Sigstore** — keyless signing and transparency log used to
  sign attestations and artifacts.
  <https://www.sigstore.dev/>
- **Protect AI modelscan** — open-source scanner for unsafe
  model files; used as a practitioner-grade implementation
  example.
  <https://github.com/protectai/modelscan>
- **NIST AI RMF Govern/Manage** underpins the governance and
  response side of the supply chain.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — "AI Supply Chain
  Attacks" category informs the threat vocabulary.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

<!-- pilot-signoff reminder: confirm the current latest stable versions of CycloneDX (spec and ML-BOM extensions), SLSA (framework version and provenance schema version), in-toto attestation layout version, Sigstore client, and modelscan at pilot signoff. The spec revisions below are placeholders. -->

## 2. Worked package and implementation

### 2.1 Scope — what is inside the supply-chain boundary

Everything that runs or is loaded at inference time:

- **Model artifacts** (weights, tokenizers, adapters). Includes
  third-party models downloaded from a hub.
- **Source code of the SDK, orchestrator, agent, tools, and
  retriever** — the Python / Go / TypeScript packages plus any
  compiled binaries.
- **Prompt templates and system prompts** — versioned text files.
- **Retrieval indices and embedding datasets** — vector stores,
  tokenizer vocabularies, chunking configurations.
- **Container images** that package the above.
- **Build-time tooling** — training code, eval harnesses, red-team
  corpora (because they run in CI and can be poisoned).
- **Infrastructure-as-code** — Terraform / Pulumi modules that
  define the runtime boundary.

Out of scope for *this* package (but handled elsewhere):

- The foundation-model provider's own build (handled by the
  provider; captured in model card + vendor attestations).
- Customer-side infrastructure (handled by customer under
  shared responsibility — exercise-01 §2.5).

### 2.2 Package layout

```
supply-chain-package/
├── README.md                        # this document in the pilot
├── mlbom/
│   ├── mlbom.cdx.json               # CycloneDX ML-BOM
│   ├── mlbom.sig                    # Sigstore signature
│   └── diff-from-last-release.md
├── slsa/
│   ├── provenance-predicate.json    # SLSA v1 predicate (input to cosign attest)
│   ├── provenance.intoto.jsonl      # signed in-toto Statement emitted by cosign
│   ├── provenance.sig
│   └── verifier-config.md
├── modelscan/
│   ├── report.json                  # modelscan report (--reporting-format json)
│   ├── summary.txt                  # modelscan console render
│   └── accepted-exceptions.yaml     # dated, owner-signed exceptions
├── signatures/
│   ├── cosign-public-key.pem        # or OIDC issuer policy
│   ├── rekor-entry-ids.txt          # transparency log entries
│   └── verification.sh              # idempotent verifier
├── sbom-container/
│   ├── sbom.cdx.json                # container image SBOM
│   └── vuln-scan.json               # dependency vulnerability scan
├── vex/
│   └── vex.openvex.json             # VEX statements for suppressions
├── model-cards/
│   └── <model>-<version>.md
└── CHANGELOG.md
```

### 2.3 MLBOM — the CycloneDX ML-BOM

CycloneDX supports ML-specific component types. Treat every model,
dataset, pipeline step, and training run as a component with a
`type`, `name`, `version`, cryptographic hash, and optional
`mlModel` or `data` metadata.

**Worked excerpt** (abbreviated; the real file is machine-generated
by the build):

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "version": 1,
  "serialNumber": "urn:uuid:5c0c9c74-...",
  "metadata": {
    "timestamp": "2026-11-01T00:00:00Z",
    "tools": [
      {"vendor": "fde-pilot", "name": "mlbom-gen", "version": "0.3.1"}
    ],
    "component": {
      "type": "application",
      "bom-ref": "pkg:oci/agent-runtime@sha256:...",
      "name": "agent-runtime",
      "version": "1.2.0"
    }
  },
  "components": [
    {
      "type": "machine-learning-model",
      "bom-ref": "model:foundation-llm@2026-10-release",
      "name": "foundation-llm",
      "version": "2026-10-release",
      "supplier": {"name": "Model Provider X"},
      "hashes": [
        {"alg": "SHA-256", "content": "..."},
        {"alg": "SHA-512", "content": "..."}
      ],
      "properties": [
        {"name": "ml:format", "value": "safetensors"},
        {"name": "ml:source-url", "value": "https://.../model/..."},
        {"name": "ml:license", "value": "..."},
        {"name": "ml:hosted-inference", "value": "true"}
      ],
      "modelCard": {
        "modelParameters": {
          "approach": {"type": "unsupervised"},
          "task": "text-generation"
        }
      }
    },
    {
      "type": "machine-learning-model",
      "bom-ref": "model:embedder@3.0",
      "name": "embedder",
      "version": "3.0",
      "supplier": {"name": "Embedding Provider Y"},
      "hashes": [{"alg": "SHA-256", "content": "..."}],
      "properties": [
        {"name": "ml:format", "value": "safetensors"},
        {"name": "ml:hosted-inference", "value": "true"}
      ]
    },
    {
      "type": "data",
      "bom-ref": "data:retrieval-index@2026-11-01",
      "name": "retrieval-index",
      "version": "2026-11-01",
      "hashes": [{"alg": "SHA-256", "content": "..."}],
      "properties": [
        {"name": "data:source", "value": "customer-confluence"},
        {"name": "data:residency", "value": "eu-west"},
        {"name": "data:record-count", "value": "..."}
      ]
    },
    {
      "type": "library",
      "bom-ref": "pkg:pypi/transformers@4.x.y",
      "name": "transformers",
      "version": "4.x.y",
      "purl": "pkg:pypi/transformers@4.x.y",
      "hashes": [{"alg": "SHA-256", "content": "..."}]
    }
  ],
  "dependencies": [
    {
      "ref": "pkg:oci/agent-runtime@sha256:...",
      "dependsOn": [
        "model:foundation-llm@2026-10-release",
        "model:embedder@3.0",
        "data:retrieval-index@2026-11-01",
        "pkg:pypi/transformers@4.x.y"
      ]
    }
  ]
}
```

Notes:

- **Hashes are required**, not optional. A hashless MLBOM is a
  list of names.
- **Model components carry format and source properties**.
  Format drives the modelscan rules (§2.5); source drives the
  attestation verification chain.
- **Retrieval indices are first-class components**. Poisoning
  (OWASP ML Top 10 — Data Poisoning) lands here.
- **License metadata** travels with every component; the build
  fails if a disallowed license appears (`AGPL-3.0`, `GPL-3.0` in
  SaaS code — pilot-specific allowlist).

**CycloneDX ML-BOM spec reference**:
<https://cyclonedx.org/capabilities/mlbom/>.

<!-- pilot-signoff reminder: confirm the exact CycloneDX spec version (e.g., 1.6) and the current ML-BOM property keys ("ml:format", "ml:source-url", etc.) at pilot signoff. -->

### 2.4 SLSA provenance — the in-toto attestation

Every build emits an **in-toto Statement** of `predicateType:
"https://slsa.dev/provenance/v1"` (or current-version equivalent).
The attestation is signed (keyless via Sigstore / Fulcio preferred;
cosign with a KMS-held key acceptable) and uploaded to the
transparency log.

The build persists the `predicate` sub-object alone to
`slsa/provenance-predicate.json`; `cosign attest --predicate ...
--type slsaprovenance` wraps that predicate in the in-toto
Statement at sign time (using the image digest as the subject) and
emits the complete, signed Statement shown below.

**Worked excerpt** (abbreviated — this is cosign's output, not the
file passed to `--predicate`):

```json
{
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [
    {
      "name": "agent-runtime",
      "digest": {"sha256": "..."}
    }
  ],
  "predicateType": "https://slsa.dev/provenance/v1",
  "predicate": {
    "buildDefinition": {
      "buildType": "https://.../gha/v1",
      "externalParameters": {
        "workflow": {
          "ref": "refs/tags/v1.2.0",
          "repository": "https://github.com/<org>/<repo>",
          "path": ".github/workflows/release.yml"
        }
      },
      "internalParameters": {
        "github_run_id": "...",
        "github_runner": "ubuntu-24.04"
      },
      "resolvedDependencies": [
        {
          "uri": "git+https://github.com/<org>/<repo>@refs/tags/v1.2.0",
          "digest": {"gitCommit": "..."}
        },
        {
          "uri": "model:foundation-llm@2026-10-release",
          "digest": {"sha256": "..."}
        }
      ]
    },
    "runDetails": {
      "builder": {
        "id": "https://github.com/actions/runner",
        "version": {"tag": "..."}
      },
      "metadata": {
        "invocationId": "...",
        "startedOn": "2026-11-01T00:00:00Z",
        "finishedOn": "2026-11-01T00:30:00Z"
      },
      "byproducts": [
        {"name": "mlbom", "uri": "...", "digest": {"sha256": "..."}},
        {"name": "modelscan", "uri": "...", "digest": {"sha256": "..."}}
      ]
    }
  }
}
```

Target level:

- **SLSA Build Level 2** is the minimum for pilot — hosted,
  signed provenance from a build service the vendor does not
  trivially compromise.
- **SLSA Build Level 3** — isolated, source-provenanced build;
  target this before go-live with federal / regulated customers.
- **Source** and **Deployment** tracks (if the SLSA version in
  force exposes them) are the next horizon.

<!-- pilot-signoff reminder: confirm the current SLSA framework version and provenance predicate type at pilot signoff. SLSA v1.0 introduced the current tracks and levels; later revisions may change naming. -->

### 2.5 Model scanning with modelscan

Protect AI's open-source `modelscan` detects unsafe serialization
patterns in common model formats. Scope:

- **Pickle / joblib** — scan for `__reduce__` and `GLOBAL`
  opcodes that execute code on load. This is the primary risk.
- **Keras / HDF5** — scan for lambda layers and custom-object
  arbitrary code.
- **PyTorch .pt / .pth** — pickle-backed; same risk surface as
  pickle.
- **Safetensors** — no code execution; treat as low risk and
  prefer this format when possible.
- **TensorFlow SavedModel** — scan for custom ops.

**Build-time invocation (illustrative)**:

```bash
pip install modelscan
modelscan --path ./models/ --reporting-format json \
  --output-file modelscan/report.json
modelscan --path ./models/ --reporting-format console \
  > modelscan/summary.txt
```

Upstream modelscan exposes `--reporting-format` with choices
`console`, `json`, and `custom` (see the project's `modelscan/cli.py`);
there is no `--format` flag and no `text` option. JSON is the
machine-readable artifact that the gate rule below consumes; the
console render is attached for human review.

**Gate rule**:

- Any *high-severity* finding fails the build.
- Any *medium-severity* finding requires a dated, owner-signed
  exception in `modelscan/accepted-exceptions.yaml` with a
  compensating control.
- *Low-severity* findings are reported but do not block.

**Exception file (worked)**:

```yaml
exceptions:
  - id: 2026-11-01-001
    finding: "Pickle GLOBAL in third-party tokenizer"
    file: "tokenizer_v1.pkl"
    severity: medium
    accepted_by: "security-lead@customer"
    reason: >
      Vendor source confirmed; hash pinned; scanned on download.
      Replacement with safetensors tokenizer tracked in TKT-1234.
    compensating_controls:
      - "Hash pin in MLBOM"
      - "Sandboxed load in agent runtime"
    review_date: 2027-02-01
```

**Format-first mitigation**: migrate pickle-backed artifacts to
**safetensors** wherever possible. This is the single highest-
leverage control.

<!-- pilot-signoff reminder: confirm modelscan's current severity levels and format coverage at pilot signoff; the tool and its taxonomy evolve. -->

### 2.6 Sigstore / cosign — signing and verification

Every artifact — container image, MLBOM, SLSA attestation,
modelscan report — is signed using **Sigstore** (keyless via
Fulcio with GitHub OIDC preferred; cosign with a KMS-held key
acceptable for air-gapped deployments). Every signature lands in
the **Rekor** transparency log; the Rekor entry IDs are recorded
in `signatures/rekor-entry-ids.txt`.

**Build-time signing (illustrative)**:

```bash
# container image
cosign sign --yes ghcr.io/<org>/agent-runtime@sha256:...

# MLBOM as an attestation
cosign attest --yes \
  --predicate mlbom/mlbom.cdx.json \
  --type cyclonedx \
  ghcr.io/<org>/agent-runtime@sha256:...

# SLSA provenance — sign the v1 predicate only. cosign wraps it in
# the in-toto Statement at sign time using the image subject; passing
# a complete Statement here would nest predicateType inside predicate.
cosign attest --yes \
  --predicate slsa/provenance-predicate.json \
  --type slsaprovenance \
  ghcr.io/<org>/agent-runtime@sha256:...
```

**Verification (idempotent, in `signatures/verification.sh`)**:

```bash
set -euo pipefail

IMAGE=ghcr.io/<org>/agent-runtime@sha256:...
ISSUER=https://token.actions.githubusercontent.com
IDENTITY=https://github.com/<org>/<repo>/.github/workflows/release.yml@refs/tags/v1.2.0

# 1. Verify the image signature
cosign verify \
  --certificate-identity "$IDENTITY" \
  --certificate-oidc-issuer "$ISSUER" \
  "$IMAGE"

# 2. Verify the MLBOM attestation
cosign verify-attestation \
  --type cyclonedx \
  --certificate-identity "$IDENTITY" \
  --certificate-oidc-issuer "$ISSUER" \
  "$IMAGE"

# 3. Verify the SLSA provenance attestation
cosign verify-attestation \
  --type slsaprovenance \
  --certificate-identity "$IDENTITY" \
  --certificate-oidc-issuer "$ISSUER" \
  "$IMAGE"

echo "All verifications passed."
```

Verification runs at deploy time and at runtime boot. A missing
or mismatched attestation refuses the deploy.

### 2.7 VEX statements — handling noisy findings honestly

A vulnerability or modelscan finding is not always exploitable.
**OpenVEX** (or equivalent) statements let the vendor publish
machine-readable "not affected / under investigation / affected /
fixed" judgments against specific CVEs or scan findings. The
purpose is not to suppress — it is to make the suppression
auditable.

**Example (abbreviated)**:

```json
{
  "@context": "https://openvex.dev/ns/v0.2.0",
  "@id": "...",
  "author": "security@vendor",
  "role": "Product Security",
  "timestamp": "2026-11-01T00:00:00Z",
  "statements": [
    {
      "vulnerability": {"name": "CVE-2026-xxxxx"},
      "products": [{"@id": "pkg:oci/agent-runtime@sha256:..."}],
      "status": "not_affected",
      "justification": "vulnerable_code_not_in_execute_path"
    }
  ]
}
```

### 2.8 CI pipeline (end-to-end sketch)

```
                ┌──────────────────────────────────────────┐
  git push ─►   │ CI build (hosted, isolated, provenanced) │
                │                                          │
                │  1. Checkout at pinned ref               │
                │  2. Install deps (pinned, SBOM'd)        │
                │  3. Run unit + eval gate (mod-107)       │
                │  4. Pull model artifacts (hash-pinned)   │
                │  5. Run modelscan ─► block on high       │
                │  6. Build container                      │
                │  7. Generate container SBOM (CycloneDX)  │
                │  8. Generate MLBOM (CycloneDX ML-BOM)    │
                │  9. Vulnerability scan on container SBOM │
                │ 10. Emit SLSA provenance (in-toto)       │
                │ 11. Sign image + attestations (Sigstore) │
                │ 12. Upload to registry + Rekor           │
                └───────────────┬──────────────────────────┘
                                │
                                ▼
                 ┌────────────────────────────────┐
                 │ Verify-and-deploy gate         │
                 │  - cosign verify (image)       │
                 │  - verify-attestation × N       │
                 │  - policy: MLBOM license allow │
                 │  - policy: SLSA level ≥ 2      │
                 │  - policy: modelscan: no high  │
                 │  - policy: VEX honored         │
                 │  - rollback plan recorded      │
                 └────────────────────────────────┘
```

CI job fails closed on any stage's failure.

### 2.9 Runtime enforcement

- Admission controller (Kubernetes) or runtime check verifies
  signatures on every image at pod start.
- Model-load code refuses to load an artifact whose hash is not
  listed in the MLBOM.
- Agent runtime refuses to call a tool whose package is not in
  the signed SBOM.
- Agent runtime refuses to use a prompt template whose hash is
  not in the signed prompt-template manifest.

### 2.10 Incident response for a supply-chain event

When a provenance verification fails, a signature mismatches, a
new high-severity modelscan finding appears post-release, or a
dependency CVE is published:

1. Freeze the deploy pipeline; freeze model promotion.
2. Rotate signing identity if compromise is suspected.
3. Identify every release that depends on the affected
   component (query the MLBOM/SBOM chain).
4. Decide rollback vs patch; record the decision.
5. File VEX statements for findings proven non-exploitable.
6. Notify customers per data-contract (exercise-04) breach SLAs
   if customer data is exposed.
7. Add a regression test to the eval gate (mod-107) so the
   class of failure fails CI next time.

### 2.11 Governance

- **Owner**: vendor platform / security (Accountable for
  package quality); vendor engineering (Responsible for
  emitting attestations); customer security (Consulted for
  verifying attestations).
- **Review cadence**: at kickoff, at every release, on every
  dependency bump, on every modelscan taxonomy update, on every
  SLSA / CycloneDX spec revision.
- **Change ledger**: every bump recorded with the diff-from-
  previous MLBOM in `mlbom/diff-from-last-release.md`.

## 3. Validation steps

Before the package ships with a release:

1. **MLBOM covers every model, dataset, prompt, library,
   container, and tool code.** Grep the package vs the data-flow
   diagram (exercise-04 §2.2) — a missing entry is a blocker.
2. **Every MLBOM component has a cryptographic hash.** Hashless
   components are not inventory.
3. **SLSA provenance is signed and verifiable** against the
   expected OIDC identity / key.
4. **Verification script is idempotent** and non-interactive
   (runnable in CI and air-gapped pipelines).
5. **modelscan returns zero high-severity findings** and all
   medium exceptions are dated, owner-signed, with compensating
   controls and a review date.
6. **Container SBOM + vuln scan** are included; any high CVE
   is fixed, mitigated by a VEX statement, or blocked.
7. **License allowlist is enforced** in CI.
8. **Verification runs at deploy time**, not only at build time.
9. **Runtime enforcement is present** — hash pin on model load,
   signature check at admission.
10. **Rollback plan exists** and points at the prior signed
    release.
11. **Incident response for a supply-chain event has been
    rehearsed** (even tabletop).
12. **The package is referenced from** exercise-01 §2.4
    (`06-ai-appendix/supply-chain-package/`), exercise-02 FedRAMP
    SI-7 / SA-11 / CM-8 rows, exercise-03 L4 / A-adjacent rows,
    and exercise-04 Annex B (Sub-Processor side).

## 4. Rubric / review checklist

Score 0–2 per dimension. 22/30 passes before customer release.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| MLBOM format valid | Not CycloneDX | Valid but incomplete | Valid CycloneDX ML-BOM with ML components typed |
| MLBOM coverage | Libraries only | Libraries + models | Libraries + models + datasets + prompts + containers |
| Hashes present on every component | Absent | Some | All (SHA-256 minimum) |
| SLSA provenance emitted | None | SLSA-0 / unsigned | ≥ Build Level 2, signed, verifiable |
| Attestations signed with Sigstore (or cosign+KMS) | Not signed | Signed, no transparency | Signed, Rekor entries recorded |
| modelscan runs in CI | Not run | Runs but doesn't gate | Gates with severity tiers + exception file |
| Exceptions dated with owners + compensating controls | None | Dated only | Dated + owner + compensating controls + review date |
| Container SBOM + vuln scan | Missing | SBOM only | SBOM + vuln scan + VEX for suppressions |
| License allowlist enforced | None | Advisory | Blocking in CI |
| Runtime verification at admission | None | Image signature only | Image + attestations + hash-pin model load |
| Verification script idempotent | None | Manual | Idempotent, air-gap safe |
| Rollback plan | None | Named | Signed prior release pinned + tested |
| Incident-response rehearsed | Never | Tabletop | Tabletop + drill |
| Governance cadence calendared | None | Named | Calendared with triggers (spec bump, taxonomy update) |

## 5. Common mistakes

- **MLBOM as rename of SBOM.** An MLBOM without model and data
  components typed with ML metadata is an SBOM in disguise.
- **Skipping dataset and retrieval-index rows.** The most common
  AI supply-chain attack vector is data poisoning (OWASP ML
  Top 10). If the retrieval index isn't an MLBOM component,
  it isn't inventory.
- **Hashless components.** SHA-256 at minimum; anything less
  reduces the MLBOM to a vocabulary list.
- **Attestations generated but not verified.** A provenance
  attestation never consumed by the deploy gate is paperwork.
- **Signing only container images, not attestations.** An
  unsigned MLBOM can be swapped post-build.
- **Trusting pickle on third-party models.** Pickle-based model
  files execute arbitrary code on load. Prefer safetensors
  where available; otherwise sandbox and scan.
- **Modelscan gate at "warn" level.** Warnings in build logs
  don't survive the next PR. Gate at high; owner-signed
  exceptions for medium.
- **No VEX.** Without VEX, vulnerability scanners generate
  perpetual noise; teams learn to ignore the scanner, and the
  one real finding gets ignored too.
- **No runtime enforcement.** Build-time controls assume the
  build artifact reaches runtime unchanged. The admission
  controller plus hash-pin on load is what makes that
  assumption testable.
- **One-shot governance.** SLSA versions revise; CycloneDX ML
  extensions revise; modelscan taxonomy revises. Without a
  calendar, the pipeline rots.
- **Forgetting air-gapped verification.** For U-03 (air-gapped),
  the verifier must work offline — pre-stage Sigstore roots,
  Rekor snapshots, and a cached OIDC policy.

## 6. References

- **CycloneDX** specification and the ML-BOM extensions (OWASP
  CycloneDX project).
  <https://cyclonedx.org/> ·
  <https://cyclonedx.org/capabilities/mlbom/>
- **SLSA — Supply-chain Levels for Software Artifacts** (OpenSSF).
  <https://slsa.dev/>
- **in-toto Attestation Framework.**
  <https://in-toto.io/> ·
  <https://github.com/in-toto/attestation>
- **Sigstore / cosign / Rekor / Fulcio.**
  <https://www.sigstore.dev/> ·
  <https://docs.sigstore.dev/>
- **Protect AI modelscan** (practitioner implementation example of
  an open-source model-file safety scanner).
  <https://github.com/protectai/modelscan>
- **OpenVEX** (machine-readable "Vulnerability Exploitability
  eXchange" statements).
  <https://github.com/openvex/spec>
- **NIST SP 800-218 (SSDF)** and **NIST SP 800-161** inform the
  broader software-supply-chain controls referenced in the
  FedRAMP SA-11 / SI-7 rows of exercise-02.
- **NIST AI Risk Management Framework.** Govern / Manage back
  the governance clauses.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **NIST AI 600-1 — Generative AI Profile.** Informs the data /
  model provenance obligations for GenAI pilots.
  <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>
- **OWASP Machine Learning Security Top 10** — "AI Supply Chain
  Attacks" is the direct vocabulary for this package.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — supply-chain-adjacent techniques referenced
  by the incident-response categories.
  <https://atlas.mitre.org/>
- **VeriSwarm Trust Center** (practitioner implementation example
  of how a vendor publishes signed MLBOM, SLSA, and modelscan
  summaries alongside its trust-center artifacts):
  <https://veriswarm.ai/trust>.
- Companion exercises: exercise-01
  (`06-ai-appendix/supply-chain-package/` points here),
  exercise-02 (FedRAMP SA-11 / SI-7 /
  CM-8, EU AI Act Title III technical documentation),
  exercise-03 (L4 Supply chain and A-adjacent rows), exercise-04
  (data contract — "no unverified model in production" clause
  and Sub-Processor annex).
- Companion modules: mod-104 (gateway and model-version pinning
  consumes the signed artifacts), mod-107 (eval gate in CI
  sits alongside the modelscan gate), mod-110 (observability
  of verification failures and rollbacks).

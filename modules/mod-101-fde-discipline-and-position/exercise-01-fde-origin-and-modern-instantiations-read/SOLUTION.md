# exercise-01 — FDE Origin and Modern Instantiations: A Structured Read · Reference Solution

## 1. Solution overview

This is a **structured-read** exercise. The deliverable is not code; it is
a short synthesis — roughly 2–3 pages — that extracts from primary sources
what the Forward Deployed Engineer (FDE) discipline actually *is*, where
it came from, and how it is instantiated across employers today. The
synthesis is the artifact the trainee carries forward; mod-101's later
exercises (scope diagram, adjacent-roles contrast, deliverables
walkthrough, escalation drill) all depend on this baseline being sharp.

Three properties separate a good structured read from a book report:

1. **Primary sources over commentary.** The trainee pulls from the hiring
   pages, engineering blogs, and talks published by the firms that run the
   role, plus the public remarks of the people who built it. Hacker News
   threads and secondhand summaries are at best pointers; they are not the
   citation.
2. **Common invariants, not an averaged job description.** The point is to
   find what *every* instantiation shares (the discipline) and separate
   that from what each employer adds on top (the company's instantiation).
   A one-paragraph "the FDE does X, Y, Z" composite misses the point.
3. **Standards-grounded framing.** FDE work in 2025–2026 sits inside risk
   envelopes that customers' security and compliance teams enforce — NIST
   AI RMF, OWASP ML Top 10, MITRE ATLAS. A structured read that does not
   place the role inside those envelopes will produce an FDE who is
   technically strong but compliance-illiterate.

The common trainee failure mode is to romanticize the role as "startup
founder with a laptop at a customer site." The discipline is more
constrained than that and more interesting because of it.

> This exercise establishes the vocabulary used by exercise-02 (scope and
> deferral), exercise-03 (adjacent roles), exercise-04 (engagement
> deliverables), and exercise-05 (generalist-vs-escalate). If a term
> appears here it should mean the same thing in those exercises.

## 2. Implementation — the structured synthesis

### 2.1 Reading list and reading order

Work from primary and institutional sources. Use VeriSwarm materials only
as a practitioner implementation example, not as a definition of the
discipline.

Primary (read first, in this order):

- **Palantir engineering writing on the Forward Deployed Engineer role**
  — the role's origin. Palantir publicly describes an FDE as an engineer
  who deploys to customer operations, writes code in the customer's
  environment, and translates workflow needs into product. The trainee
  should treat Palantir's own public materials as the canonical source:
  the current Forward Deployed Engineer role description on
  `palantir.com/careers`, the "Engineering" and "Impact" post categories
  on `blog.palantir.com` (which repeatedly describe deployment work),
  and public talks by Shyam Sankar and other Palantir leadership that
  frame the discipline. Cite the careers-page role description *plus*
  one engineering-blog post that describes a deployment; those two
  together give a cross-check rather than a single-source claim.
- **OpenAI "Forward Deployed Engineer" / "Solutions Engineer" postings**
  on `openai.com/careers`. OpenAI's instantiation emphasizes model-aware
  solution design and prototype-to-production inside customer orgs.
- **Anthropic applied / solutions roles** on `anthropic.com/careers` that
  carry FDE-shaped responsibilities (customer-embedded applied work,
  prototype to production). Where a posting uses a different title
  (Applied AI, Solutions Architect), compare the responsibilities, not
  the title.
- **Cursor, Harvey, Hebbia, Sierra, and similar AI-product FDE postings**
  as further contemporary instantiations. Treat these as datapoints, not
  as the definition.

Institutional / standards (read second):

- **NIST AI Risk Management Framework** — the Govern / Map / Measure /
  Manage functions you will be asked to deliver against inside customer
  compliance programs. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — the current project list
  for threats specific to ML/LLM systems. Mentioned here only to anchor
  where an FDE's security literacy baseline lives; later modules operate
  against it directly. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — adversarial tactics against ML and LLM systems; the
  adversarial-threat vocabulary FDEs use with customer security teams.
  <https://atlas.mitre.org/>

Practitioner examples (read third, labeled as such):

- **VeriSwarm engineering notes** on forward-deployed work in regulated
  and air-gapped environments — use as an example of one implementation,
  not as a definition.

### 2.2 The structured synthesis — fill in each field with a citation

Produce a document with these sections. The text in each section is
illustrative; the trainee's own synthesis is what gets graded.

#### Section A — Origin (one paragraph, one or two citations)

The Forward Deployed Engineer role originates at Palantir as a
customer-embedded engineering position designed to meet two realities
simultaneously: (1) the customer's operational workflow is the
authoritative source of truth about what the product must do, and (2)
the only way to get software that reflects that workflow is to put
engineers inside the customer's environment, with write access to code
and read access to the operation. The role is distinct from
"implementation engineer" (deploys a fixed product) and "solutions
architect" (produces reference architectures); it is a product-building
role that happens to produce artifacts inside customers.

#### Section B — Invariants of the discipline (list, each invariant with a citation)

The invariants are the properties every credible FDE posting carries.
Phrase each as a short rule, with the primary-source citation pinned.

1. **Customer-embedded by default.** Meaningful time is spent in the
   customer's environment, on the customer's workflow, under the
   customer's security model. Cite: Palantir role description.
2. **Writes product, not slides.** Ship code. The output is production
   software (or production-ready prototypes), not a Powerpoint handoff.
   Cite: Palantir / OpenAI role descriptions.
3. **Owns the round-trip: customer problem → product feature.** The FDE
   is the primary conduit between field learning and product roadmap.
   What they build and what the central product team ships should
   converge. Cite: Palantir / Anthropic role descriptions. This is the
   loop that exercise-04 (deliverables) and mod-111 (field-to-product
   loop) make operational.
4. **Generalist by design.** The FDE covers the span from data plumbing
   to UI polish, escalating to specialists only when the problem demands
   it. Generalism is a *discipline*, not an inability to specialize;
   exercise-05 is the drill for using it correctly.
5. **Operates inside a customer risk envelope.** Enterprise customers
   impose their security, compliance, and data-handling regimes on every
   artifact the FDE ships. Standards literacy (NIST AI RMF, OWASP ML Top
   10, MITRE ATLAS; plus vertical regimes like HIPAA, FFIEC, GDPR, the
   EU AI Act, FedRAMP) is a job requirement, not an optional elective.

#### Section C — Modern instantiations (small table)

Compare instantiations on a fixed set of columns. Fill cells with text
drawn from each firm's public materials; do not infer.

| Firm | Public title(s) | Customer segment (public) | Published emphasis |
|---|---|---|---|
| Palantir | Forward Deployed Engineer / Forward Deployed Software Engineer | Government, defense, large regulated enterprise | Deep customer embedding; building product inside customer workflows; `blog.palantir.com` posts on deployments. |
| OpenAI | Forward Deployed Engineer / Solutions Engineer | Large enterprise customers of frontier models | LLM-aware solution design, prototype-to-production in customer stacks; see `openai.com/careers`. |
| Anthropic | Applied AI / Solutions-shaped roles | Enterprise and public-sector adopters of Claude | Customer-side applied work on Claude deployments; see `anthropic.com/careers`. |
| Modern AI-product FDEs (Cursor, Harvey, Hebbia, Sierra, etc.) | FDE / Applied / Solutions Engineer | Vertical enterprise customers (legal, finance, support, dev tools) | Vertical product-building against a narrow workflow; see each firm's careers page. |
| VeriSwarm (practitioner example) | Forward Deployed AI Engineer | AI-native pilots in regulated and air-gapped environments | Implementation of the discipline inside AI infra and compliance-heavy customers. |

The comparison exists to show the trainee that the *invariants* survive
intact across the column while the *flavor* (customer segment, model
stack, vertical specialty) varies. If any invariant in Section B does
not hold in at least three columns, the trainee should re-read the
underlying postings; it is likely an over-generalization.

#### Section D — The FDE's standards baseline (small list)

A short, named list — what the FDE must be fluent in on day one:

- **NIST AI Risk Management Framework** functions (Govern / Map /
  Measure / Manage) as the spine for how a customer's risk team will
  consume FDE deliverables.
- **OWASP ML Top 10** project — the vocabulary for ML- and LLM-specific
  threats.
- **MITRE ATLAS** — adversarial-tactics vocabulary for ML and LLM
  systems; mapped onto the customer's SOC's existing ATT&CK muscle.

Later modules operate against these directly. Mod-108 and the OWASP-
Agentic Top 10 are the next layer.

#### Section E — What the role is not (short, explicit)

- Not a sales engineer. The FDE is not responsible for closing the deal
  or qualifying the opportunity.
- Not a customer-success manager. The FDE is not the account's renewal
  owner.
- Not a resident solutions architect who only produces reference
  architectures. The FDE writes production code.
- Not a "founder in residence" with unbounded scope. The FDE operates
  inside a role scope and defers deliberately (exercise-02).

Exercise-03 goes deep on this; name it here for the hand-off.

### 2.3 Open questions the trainee should flag

A good synthesis carries a short **open-questions** list, because the
role is still fluid at firms outside Palantir:

- Reporting line: FDEs at some firms report into product / engineering
  leadership; at others into a go-to-market organization. Confirm per
  firm before generalizing.
- Compensation / leveling: public ladders are inconsistent. Do not cite
  specific comp numbers from secondhand summaries; the trainee should
  flag this as "ask hiring manager" rather than invent an answer.
- Billability: at AI-product firms, FDE work is typically *not* billable
  (it is part of a design-partner or pilot commercial), unlike classical
  consulting. Confirm per firm.

Items flagged here are legitimately uncertain in public materials; the
trainee should tag them `needs-research` rather than fabricate.

## 3. Validation steps

Before the synthesis is considered done:

1. **Every invariant in Section B cites at least one primary source.**
   No citations → not graded. "Everyone knows" is not a citation.
2. **Every cell in Section C's table is drawn from the firm's own public
   materials.** No secondhand summaries; no "based on a Twitter thread."
3. **The three standards (NIST AI RMF, OWASP ML Top 10, MITRE ATLAS)
   are named, not alluded to, in Section D.**
4. **The "not-list" (Section E) has at least four entries, each one a
   distinct adjacent role.** Exercise-03 will deepen these; the baseline
   list must already exist.
5. **Open questions are tagged with `needs-research:` where sources are
   unclear or inconsistent.** Fabricated answers (invented comp
   numbers, invented reporting lines) fail the exercise.
6. **A peer or mentor can read the synthesis in 10 minutes and answer
   three questions:** (a) what is the role's origin; (b) what are its
   invariants; (c) how does it differ across modern instantiations.

## 4. Rubric / review checklist

Score 0–2 per row. 14/22 passes.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Primary-source citations present | None; blog-of-blogs | Mixed primary and secondhand | Primary-source citations for each invariant and each instantiation cell |
| Origin section correctly attributes to Palantir | Omitted or vague | Named but not cited | Named and cited to Palantir's own materials |
| Invariants are invariants, not idiosyncrasies | "At OpenAI..." masquerades as invariant | Mostly invariants, one firm-specific item | Five+ invariants, each one holds across ≥3 instantiations |
| Modern-instantiations table filled from firm pages | Blank or copied from one secondhand summary | Filled but shallow | Filled from each firm's careers / engineering pages; varies the column content accordingly |
| Standards baseline named (NIST AI RMF / OWASP ML Top 10 / MITRE ATLAS) | None | One mentioned | All three named with the trainee's own one-line gloss on why each matters to the FDE |
| "Not-list" is specific and non-redundant | 1–2 entries | 3 entries | ≥4 distinct adjacent roles, each with a one-line differentiator |
| Open questions tagged honestly | Fabrications ("comp is $X") | Mixed | All uncertain items tagged `needs-research:` rather than asserted |
| Synthesis is ≤3 pages and readable in 10 min | Dense, >5 pages | 3–5 pages, uneven | ≤3 pages, section headings, scannable |
| Hand-off to downstream exercises | None | Mentioned generically | Explicit hand-offs to ex-02 (scope), ex-03 (adjacent), ex-04 (deliverables), ex-05 (escalation) |
| VeriSwarm (if used) labeled as practitioner example, not definition | Cited as source of truth | Mixed | Explicitly labeled as practitioner example, separated from primary sources |
| No invented facts, metrics, or incidents | Fabricated numbers appear | One or two unsupported claims | All claims either cited or flagged `needs-research:` |

## 5. Common mistakes

- **Romanticizing the role.** "FDE = founder with a laptop" is the
  commonest misreading. The role is highly disciplined, operates inside
  someone else's security envelope, and defers to specialists on
  purpose. Enthusiasm is welcome; freelancing is not.
- **Averaging job descriptions into a composite.** A composite hides the
  invariants. Extract the invariants first, then describe the
  per-employer flavor as *additions* on top.
- **Secondhand sourcing.** Reading a tweet thread about Palantir FDEs is
  not the same as reading Palantir's own engineering writing. Distrust
  summaries; go to the source.
- **Confusing title with discipline.** Firms use "Solutions Engineer,"
  "Applied AI Engineer," "Forward Deployed Engineer," "Deployment
  Strategist," and other titles for FDE-shaped work. Read the
  responsibilities, not the title.
- **Ignoring the standards layer.** The modern FDE is a standards-
  literate role. A synthesis that omits NIST AI RMF, OWASP ML Top 10,
  and MITRE ATLAS is incomplete regardless of how beautifully it
  describes the work.
- **Over-citing VeriSwarm.** VeriSwarm materials are a practitioner
  example of implementation choices, not a definition of the discipline.
  If VeriSwarm is cited more than the original-source firms, the
  synthesis is upside-down.
- **Fabricating numbers and incidents.** "The average FDE engagement is
  N weeks," "Firm X ran M pilots last year," "a customer at Firm Y
  had Z incident." If the number is not in the primary source, it is
  not in the synthesis. Tag `needs-research:` instead.
- **Treating the synthesis as a one-time artifact.** This document is
  the baseline for the rest of mod-101 and the vocabulary for later
  modules. It should be living: update the instantiations table when
  the firms update their careers pages.

## 6. References

- **NIST AI Risk Management Framework** — spine for how a customer's
  risk function consumes FDE deliverables. Named here as a baseline
  the trainee must be fluent in. <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — threat vocabulary
  specific to ML/LLM systems. <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — adversarial tactics against ML / LLM systems; the
  vocabulary FDEs use with customer SOCs. <https://atlas.mitre.org/>
- **Palantir engineering / careers materials** on the Forward Deployed
  Engineer role (primary source for the role's origin). `blog.palantir.com`
  and `palantir.com/careers`.
- **OpenAI careers — Forward Deployed Engineer / Solutions Engineer**
  (`openai.com/careers`).
- **Anthropic careers — Applied AI / Solutions-shaped roles**
  (`anthropic.com/careers`).
- **VeriSwarm engineering notes** on forward-deployed implementation
  in regulated / air-gapped environments — labeled as a practitioner
  example, not a definition of the discipline.

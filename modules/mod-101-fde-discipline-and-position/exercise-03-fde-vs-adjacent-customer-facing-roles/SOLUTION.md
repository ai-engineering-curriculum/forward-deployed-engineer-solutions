# exercise-03 — FDE vs. Adjacent Customer-Facing Roles · Reference Solution

## 1. Solution overview

The deliverable is a **comparison matrix** that places the Forward
Deployed Engineer alongside the customer-facing roles the FDE is most
often confused with — then, for each pair, writes a sharp
*differentiator sentence* the trainee can deliver unprompted in a
30-second answer at a customer meeting.

Three design principles keep the exercise honest:

1. **Compare on durable axes, not on vibes.** The useful axes are:
   deliverable, DRI relationship to code, time horizon, success metric,
   commercial posture, and relationship to the central product roadmap.
   "FDE is more technical than SE" is a lazy differentiator; axes make
   it unlazy.
2. **Companies instantiate titles inconsistently; the discipline is
   consistent.** A "Solutions Architect" at firm X may do exactly the
   same work an "FDE" does at firm Y. Compare the *role shape*, not
   the title.
3. **Overlap is fine; ambiguity is not.** Two roles will overlap on
   several axes. What must be unambiguous is who is the DRI on each
   deliverable, inside this engagement, on this day. Exercise-02's
   role card is the operational consequence of this exercise.

The common trainee failure is to treat this as a seniority ladder ("SE
< FDE < Applied AI Engineer < Research Scientist"). That reading is
wrong and will make the trainee bad at collaborating. Each adjacent
role has its own center of gravity; the FDE's job is to know those
centers and to defer accordingly (see exercise-02 and -05).

> This exercise depends on exercise-01 (the FDE invariants) and feeds
> exercise-02 (the deferral contract). The axes used here are the same
> axes the CO-OWN and DEFER rows of the role card appeal to.

## 2. Implementation — the comparison matrix

### 2.1 The comparison axes

| Axis | What it captures |
|---|---|
| Primary deliverable | The physical artifact the role is accountable for shipping |
| Relationship to code | Writes production code / writes prototypes / writes reference designs / does not write code |
| Time horizon per engagement | Days, weeks, quarters, years |
| Success metric | What they are measured on inside their own org |
| Commercial posture | Billable / cost center / revenue-attached |
| Relationship to central product roadmap | Produces field feedback / consumes roadmap / orthogonal |
| Customer counterpart | Who at the customer owns the relationship on the other side |

### 2.2 The matrix

This is the comparison at a single, stable altitude — the discipline,
not any one firm's instantiation.

| Role | Primary deliverable | Code? | Horizon | Success metric | Commercial posture | Product-roadmap relationship | Customer counterpart |
|---|---|---|---|---|---|---|---|
| **Forward Deployed Engineer (FDE)** | A working, customer-specific pilot / product capability inside the customer environment, plus field feedback to the product org | Production code / production-ready prototypes | Weeks → one or two quarters per pilot phase | Pilot ships, meets success criteria, converts to deployment; field feedback incorporated into roadmap | Cost center at model/product firms; attached to design-partner or pilot commercial agreements | Primary upstream feeder (mod-111) | Pilot sponsor + technical owner |
| **Sales Engineer (SE) / Solutions Engineer (SE) — pre-sales** | Demo / discovery / technical qualification; proof of value | Demo-grade prototypes, scripts | Days → weeks per opportunity | Opportunity qualified or closed; technical objections cleared | Revenue-attached (quota or quota-adjacent) | Downstream consumer of product capabilities | Buyer + buyer's technical evaluator |
| **Solutions Architect (SA)** | Reference architecture, design docs, implementation guides | Occasionally reference implementations; rarely production code | Weeks → months | Architecture adopted; rollout de-risked | Billable at consulting shops; cost center at product firms | Translates roadmap into customer contexts | Customer architect / head of platform |
| **Customer Success Engineer / Technical Account Manager (CSE / TAM)** | Account health; adoption; expansion readiness | Occasional glue code; mostly runbook work | Months → years (steady state) | Retention, adoption depth, NPS/CSAT; expansion | Revenue-attached (retention / expansion) | Downstream consumer; feeds adoption signal to PM | Customer sponsor + end users |
| **Implementation / Professional Services engineer** | A deployed product instance configured to customer requirements | Configuration + integration code | Weeks → months per deployment | Deployment accepted; on-time, on-spec | Billable (project-based) | Downstream; customizes within roadmap | Customer project lead |
| **Applied AI Engineer / Research Engineer at the model firm** | Internal reusable capability (models, prompts, agents, evals) that ships into the product | Production code / research code | Months per capability | Capability lands in product; measurable quality or cost improvement | Cost center | Direct producer of roadmap capabilities | Internal (not customer-facing by default) |
| **ML / AI Researcher** | Novel method / model / paper / internal capability | Research-grade code | Quarters → years | Published / state-of-the-art / landed capability | Cost center | Feeds frontier roadmap items | Internal |
| **Consultant (traditional management / strategy consulting)** | Strategy document / operating-model recommendation / change plan | Rarely | Weeks → months per engagement | Recommendations adopted; measurable outcome against engagement goals | Billable (daily / project) | Orthogonal | Customer executive sponsor |
| **Developer Advocate / DevRel** | Educational content; community; sample code | Sample code, not production | Ongoing | Developer adoption, usage, retention | Cost center (marketing-adjacent) | Downstream amplifier of roadmap | Developer community |

### 2.3 Pairwise differentiator sentences

Each is the one-sentence answer the FDE should have memorized when a
customer asks "wait, how is this different from…?"

- **FDE vs. SE (pre-sales):** The SE's job is to clear technical
  objections so the deal closes; the FDE's job is to build the capability
  that justifies the deal after it closes. SE deliverables are
  demo-grade; FDE deliverables are production-grade.
- **FDE vs. Solutions Architect:** The SA produces a design on paper
  that the customer's team then implements; the FDE writes the
  implementation itself inside the customer's environment. SAs own
  reference architectures; FDEs own shipped artifacts.
- **FDE vs. Customer Success Engineer / TAM:** The CSE/TAM owns the
  relationship across years and measures adoption and renewal; the FDE
  owns the first working capability and measures pilot success. The
  CSE often takes the handoff *from* the FDE (exercise-04).
- **FDE vs. Implementation / Professional Services:** Implementation
  work configures an existing product to fit; FDE work builds a new
  capability where one does not yet exist off the shelf. The
  differentiator is whether the product the engagement installs
  already does what the customer needs — if yes, it's
  implementation; if no, it's FDE.
- **FDE vs. Applied AI / Research Engineer:** The applied AI engineer
  works on the central product's capabilities and is accountable for
  them shipping to all customers; the FDE works on *one* customer's
  capability and is accountable for shipping to that customer while
  feeding the applied AI team what the next version should include.
- **FDE vs. ML Researcher:** Researchers invent methods; FDEs select,
  compose, and operationalize existing methods inside a customer's
  constraints. "I tried a new method at a customer" is a smell unless
  the method already exists and is being adapted.
- **FDE vs. Consultant (strategy):** Consultants produce
  recommendations; FDEs produce running code. A deliverable that ends
  in "we recommend…" is consulting; one that ends in "we shipped…" is
  FDE.
- **FDE vs. DevRel:** DevRel teaches the community how to use the
  product in general; FDEs build with one customer in particular. No
  overlap on daily work; large overlap on *field signal* that both
  send back into product (mod-111).

### 2.4 Where overlap is legitimate (and how to resolve it)

Overlap is not a bug; it is expected. Resolve overlaps by making the
DRI explicit for this engagement, inside the role card (exercise-02).

- **FDE × SE during pre-sales technical dives:** SE drives; FDE sits in
  as technical depth. FDE does not quote dates or commercial terms.
- **FDE × SA on reference architecture questions:** FDE defers to the
  SA for the reference design; FDE's custom architecture for this
  customer is CO-OWN with the SA when the custom design diverges.
- **FDE × TAM/CSE on account relationship:** TAM owns relationship;
  FDE owns the technical pilot. At handoff, TAM's runbook subsumes the
  FDE's pilot operations plan.
- **FDE × Applied AI/Research on model-level choices:** Applied AI /
  research team owns the roadmap and the published primitives (models,
  patterns, SDKs); FDE owns which of those to use at this customer and
  with which parameters. Open a field-to-product issue (mod-111) when
  the FDE's choice would benefit others.
- **FDE × Implementation:** FDE builds; implementation deploys the
  result for subsequent customers. For engagement one, FDE owns both;
  by engagement three, implementation should have taken most of the
  deployment work.

### 2.5 Standards framing — all adjacent roles touch the same standards

A subtle point worth landing with the trainee: every role above
interacts with the same risk-management spine. The FDE is not the only
one who talks about NIST AI RMF or OWASP ML Top 10; the SA cites them
in architecture docs, the SE references them in objection handling,
the TAM tracks them for account health. The **differentiator** is not
"who knows the standards" but **who is delivering an artifact graded
against them**:

- NIST AI RMF **Govern/Map** — SA may draft governance mapping; FDE is
  accountable for the pilot's actual conformance.
- NIST AI RMF **Measure** — applied AI team builds general-purpose
  evals; FDE builds the customer-specific eval (mod-107).
- NIST AI RMF **Manage** — TAM tracks adoption; FDE's pilot runbook
  (mod-110) is how the Manage function is actually operationalized
  during pilot.
- OWASP ML Top 10 / MITRE ATLAS — AppSec at the customer drives the
  threat model; FDE is the primary technical responder for pilot-side
  mitigations (mod-108).

## 3. Validation steps

Before the matrix is customer-ready:

1. **Every pairwise differentiator sentence is ≤30 words** and spoken
   without notes. If it requires caveats, it's not sharp enough.
2. **Every cell cites an axis, not an adjective.** "More technical,"
   "more strategic," and "closer to the customer" are not axes.
3. **Every adjacent role has a customer counterpart named.** If the
   trainee cannot say who the FDE is talking *to* on the customer
   side when they play each role, the matrix is incomplete.
4. **Overlap resolution is tied back to exercise-02.** Every overlap
   row ("FDE × SA") resolves into a specific CO-OWN or DEFER cell in
   the role card.
5. **No role is positioned above or below the FDE in seniority.** If
   the trainee's matrix implies "FDE > SE" or "Applied AI >
   FDE," pause and rewrite — these are differently shaped roles,
   not rungs on a ladder.
6. **Trainee can handle three live questions:**
   - "Why can't my existing SE just do this?"
   - "Why isn't this a professional-services engagement?"
   - "Shouldn't a research engineer be doing this instead?"
   For each, a <30-second answer referencing the matrix.

## 4. Rubric / review checklist

Score 0–2 per row. 12/18 passes.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Comparison axes are durable (deliverable, code relationship, horizon, metric, commercial posture, roadmap, counterpart) | Axes are adjectives | Mostly concrete | All seven axes present and applied consistently |
| Adjacent roles cover the realistic confusables | ≤4 roles | 5–6 roles | 7+ roles, including SE / SA / TAM / Impl / Applied AI / Research / Consultant / DevRel |
| Pairwise differentiators ≤30 words | Verbose or missing | Mixed | Every pair has a crisp single-sentence differentiator |
| Legitimate overlaps named and resolved | None named | Named but not resolved | Named and tied to CO-OWN/DEFER rows in exercise-02 |
| Standards framing applied | Absent | Mentioned | NIST AI RMF, OWASP ML Top 10, MITRE ATLAS mapped to who delivers against each |
| No seniority ladder implied | Explicit ladder | Implicit ladder | Horizontal comparison; no "above/below" language |
| Role shape vs. title is explicit | Title-based | Mixed | Explicit: compare shape; note title inconsistency across firms |
| Customer counterpart named per role | Missing | Mixed | Named for every role |
| Trainee can defend live | Falls over | Handles with help | Handles the three stock questions unprompted |

## 5. Common mistakes

- **Making a seniority ladder.** The trainee lists roles in "order of
  technical depth." This is wrong. The roles differ in shape, not in
  rank. A ladder reading makes the trainee patronizing to SEs and
  deferential to researchers in ways that break collaboration.
- **Comparing titles instead of shapes.** "Firm X calls them Solutions
  Engineers" is noise. The shape (deliverable, code relationship,
  horizon, metric) is signal.
- **Missing the commercial-posture axis.** This axis is the single
  biggest predictor of behavior under pressure. An SE under quota
  behaves differently than an FDE under design-partner milestones; a
  consultant under daily rates behaves differently from both. Omitting
  commercial posture produces a technically accurate but politically
  naive matrix.
- **Over-sharpening to zero overlap.** Two roles that never overlap
  are usually not both needed. Overlap is normal; the fix is a clear
  DRI, not a cleaner diagram.
- **Ignoring Developer Advocacy.** DevRel is often dismissed as "not
  engineering," which misses that DevRel's field signal is one of the
  most useful roadmap inputs the FDE can read. Include it.
- **Treating "Applied AI Engineer" as a fancier FDE.** The applied AI
  engineer sits inside the model firm's central product team; the FDE
  sits inside the customer's workflow. Different accountability,
  different artifacts, different hours.
- **No customer counterpart.** The trainee lists roles but cannot say
  who at the customer they are talking to. Fix by filling in the
  "customer counterpart" column; the gaps tend to expose weak
  understanding of the role.
- **Standards as a bullet list.** The standards are not a bullet list;
  they are a spine that runs through every role's deliverables. If
  the matrix only mentions NIST AI RMF once (next to "FDE"), that is
  the mistake.
- **No overlap-resolution hand-off to exercise-02.** This exercise is
  the vocabulary that lets exercise-02 be short. If the overlaps here
  don't appear as CO-OWN/DEFER cells in the role card, something was
  dropped.

## 6. References

- **NIST AI Risk Management Framework** — spine against which each
  adjacent role ships artifacts. Use the Govern / Map / Measure /
  Manage functions as the comparison frame for "who delivers against
  which function." <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — threat vocabulary for
  role comparisons that involve customer AppSec partners.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — adversarial-tactics vocabulary; useful when
  explaining why model-firm research/applied AI roles stay upstream
  while FDEs operate inside the customer's security envelope.
  <https://atlas.mitre.org/>
- **Primary-source role descriptions** (per exercise-01): Palantir,
  OpenAI, Anthropic careers pages for FDE and adjacent titles. Compare
  responsibilities, not titles.
- Cross-references: exercise-01 (invariants that anchor the FDE
  column), exercise-02 (overlap resolution feeds CO-OWN / DEFER),
  exercise-04 (role transitions across engagement phases), mod-111
  (field-to-product edge that distinguishes FDE from downstream
  roles).

# exercise-05 — Generalist-vs-Escalate Decision Drill · Reference Solution

## 1. Solution overview

The drill forces the trainee to stop asking *"can I figure this out?"*
(answer: usually "yes, eventually") and start asking *"should I spend
pilot hours figuring this out, versus pulling in a named specialist and
unblocking the whole engagement?"* It is a **gating judgment** that sits
between the role card (exercise-02) and the engagement's weekly rhythm
(exercise-04).

The deliverable is a **decision table** that classifies each candidate
situation the FDE faces during an engagement into one of four buckets:

- **G — Stay generalist, do it now.** Default for most situations. The
  FDE's leverage comes from owning the round-trip; pulling in a
  specialist for small items fragments the engagement.
- **G+ — Stay generalist, but open a time-boxed research spike.** The
  item is solvable by the FDE with a few hours of focused study. Set a
  deadline; if the spike exceeds the budget, escalate.
- **E — Escalate to a named specialist now.** The item is outside the
  FDE's safe-operating envelope *for this customer* — not necessarily
  outside the FDE's capability in the abstract.
- **E! — Stop work and escalate immediately.** The item has the
  properties that make FDE self-help dangerous: irreversible side
  effects, customer legal/compliance exposure, or security incidents
  in flight.

A good trainee makes **more E and E! decisions than feels comfortable**.
New FDEs systematically pick G because generalism is the celebrated
behavior and asking for help feels like admitting weakness. Senior FDEs
pick E and E! more and ship pilots that survive audit, incident, and
hand-off intact.

> This exercise depends on exercise-02 (the role card's CO-OWN and
> DEFER rows define who is "the named specialist" for each item) and
> exercise-03 (adjacent roles supply the specialist bench). It feeds
> exercise-04 by naming the escalations that must appear in the weekly
> status memo.

## 2. Implementation — the drill

### 2.1 The seven gating questions

For each situation the FDE faces, answer all seven. The answers map to
buckets via the rules in §2.2.

| # | Question | Why it matters |
|---|---|---|
| 1 | **Is the action reversible?** (Can the FDE back it out within one working day, with no customer-side cleanup required beyond log rotation?) | Irreversible actions amplify judgment errors. "Rm -rf" and "upsert to customer prod DB" share a shape even though they feel different. |
| 2 | **Is the blast radius inside the pilot's change envelope?** (If this breaks, does it only affect the pilot's resources, or does it touch shared customer infrastructure?) | The pilot has an agreed-change envelope (exercise-04, Phase 5). Changes outside it belong to the customer, period. |
| 3 | **Is the item on the OWN row of the role card?** (Exercise-02) | OWN items are the FDE's. Items on CO-OWN require a counterpart; items on DEFER have an external owner who must be looped in. |
| 4 | **Is there a named specialist with capacity today?** (Not "someone on the team in general" — a specific person reachable now.) | A specialist with no capacity is equivalent to no specialist. If the named person is on PTO, the item escalates to their backup or re-opens the research-spike option. |
| 5 | **Does the item involve customer PII, credentials, production data, legal exposure, or a security-incident indicator?** | Any yes on this question tips the item toward E! regardless of the other answers. |
| 6 | **Is the item within the FDE's demonstrated safe-operating envelope *at this customer*?** (Not in the abstract — at this customer, with this stack, this week.) | FDEs have transferable skills; those skills do not transfer silently across customers. A pattern you know at Customer A is unknown here. |
| 7 | **Is a time-boxed spike cheaper than the escalation hop?** (Specialist's setup cost + context transfer vs. the FDE's learning curve.) | Escalation has a non-zero cost. For small items the FDE's own spike is more efficient; for medium items the specialist is; for large items it is always the specialist. |

### 2.2 The classification rules

Apply the rules in order; first match wins.

1. **Any yes on Q5 or any "irreversible / outside envelope" answer on
   Q1 and Q2 combined → E!** Stop, escalate, write it down.
2. **Role-card DEFER row (Q3 = defer) → E.** You do not own this; the
   escalation is to the deferral row's named owner.
3. **Role-card CO-OWN row with specialist available today
   (Q3 = co-own, Q4 = yes) → E.** Loop the counterpart in before
   starting; CO-OWN items without the counterpart in the room drift.
4. **Role-card OWN row, inside the FDE's safe-operating envelope at
   this customer (Q3 = own, Q6 = yes) → G.** Do the work now; do not
   over-engineer the escalation call.
5. **Role-card OWN row, outside the envelope but reversible and
   bounded (Q3 = own, Q6 = no, Q1 = yes, Q2 = yes) → G+ with a time
   budget.** Set a spike deadline (half a day, one day, two days —
   see §2.4) and the fallback is E.
6. **Anything else → E.** Default to specialist. The FDE's ability to
   figure something out in the abstract is irrelevant if the pilot
   needs the right answer by Friday.

### 2.3 Worked classification — 12 common situations

Each row is a realistic situation an FDE hits in the field. Fill in
your own customer specifics; the point is the decision shape.

| ID | Situation | Q1 Rev? | Q2 In envelope? | Q3 Role-card row | Q4 Specialist today? | Q5 PII / legal / incident? | Q6 In FDE envelope? | Q7 Spike cheaper? | **Bucket** | Rationale |
|---|---|---|---|---|---|---|---|---|---|---|
| S-01 | Add a new eval case to the pilot eval set | Yes | Yes | OWN | n/a | No | Yes | n/a | **G** | Classic generalist work; the FDE owns the eval set per mod-107 |
| S-02 | Pick between pgvector, pinecone-managed, and a managed vector service in the customer's cloud for the pilot | Yes | Yes | OWN | n/a | No | Yes | Spike cheaper | **G or G+** | FDE owns the pilot's retrieval stack (mod-105 ex-01). G if the FDE has shipped this stack before at a similar customer; G+ if not, time-boxed to one day |
| S-03 | Add a new column to a customer production table to carry a derived field | Yes-ish | **No** (shared schema) | **DEFER** (customer DBA) | Yes | Potentially | No | — | **E** | Customer schema, not pilot schema; escalate to DBA per role card |
| S-04 | Grant the pilot service a new OAuth scope on the customer's SSO | Yes | No (customer-side change) | **DEFER** (customer IAM) | Yes | Potentially | No | — | **E** | Identity changes escalate; FDE can draft the request but does not execute |
| S-05 | Investigate a suspected prompt-injection attempt observed in logs | Varies | Depends | **CO-OWN** (customer AppSec) | Yes | **Yes** | Partially | — | **E!** | Q5 = yes; stop solo investigation, bring AppSec in, preserve evidence |
| S-06 | Decide between LoRA fine-tune and better retrieval for a quality gap | Yes | Yes | OWN | n/a | No | Yes | Spike cheaper for quality comparison | **G+** | Defer to mod-104 ex-05 decision drill; time-box the experiment |
| S-07 | Choose the privacy-redaction library for the ingest pipeline | Yes | Yes | OWN (with customer security sign-off at end) | n/a | No (library eval, no live PII yet) | Yes if FDE has shipped this before | — | **G** or **G+** | G if familiar; G+ with a two-day spike otherwise; final selection reviewed by customer AppSec |
| S-08 | Red-team the model on the customer's sensitive prompts | Varies | Yes | **CO-OWN** (customer AppSec) | Yes | **Yes** | Partially | — | **E** | Exercise ATLAS-level threats with the customer's red team, not alone |
| S-09 | Decide the EU AI Act Annex III classification for the pilot's use case | Yes (reversible on paper) | n/a | **DEFER** (customer legal / compliance) | Yes | **Yes** (legal exposure) | No | — | **E** | Legal classification is lawyer work; FDE drafts; lawyer decides |
| S-10 | Refactor the pilot's retrieval code to improve latency | Yes | Yes | OWN | n/a | No | Yes | Spike cheaper | **G or G+** | Standard pilot engineering; time-box the refactor if the latency gap is small |
| S-11 | Production deploy of the pilot into the customer's cluster | Partially (rollback exists) | Yes | **CO-OWN** (customer SRE) | Yes | Potentially | Yes with SRE | — | **E** | Deployment is CO-OWN per role card; execute together, do not deploy solo |
| S-12 | A 02:00 page about the pilot's observability service alerting on upstream latency | Yes | Yes | OWN (during FDE oncall) | n/a | Potentially (incident) | Yes | — | **G**, with an **E!** fallback | Standard oncall triage, but if the error indicates a customer production system is involved, escalate immediately to customer SRE |

### 2.4 Time budgets for G+ spikes

G+ decisions require explicit time budgets or they silently become G
decisions that bleed the week. Use these defaults, then adapt:

- **≤ 2 hours** — "quick lookup" spike. Documented in chat; no
  separate artifact; roll back to the next action.
- **≤ 1 day** — "small question" spike. One-paragraph writeup
  committed to the pilot repo; names the alternatives considered.
- **≤ 2 days** — "medium decision" spike. One-page writeup; shared
  with the technical owner; names the fallback (E path) if the spike
  overruns.
- **> 2 days** — stop; this is not a G+ item. Re-classify as E and
  pull in a specialist.

### 2.5 The specialist bench

Every E and E! call lands on a named person. Keep a one-page bench
inside the engagement repo, mirroring the role card:

| Domain | Primary specialist | Backup | SLA for first response |
|---|---|---|---|
| Customer IAM | <name> | <name> | 1 business day |
| Customer DBA / Data | <name> | <name> | 1 business day |
| Customer AppSec / red team | <name> | <name> | Same day for suspected incidents |
| Customer SRE / platform | <name> | <name> | Same day |
| Customer legal / compliance | <name> | <name> | 2 business days |
| Customer DPO (residency) | <name> | <name> | 2 business days |
| Customer change-advisory board | <name> | <name> | Per change calendar |
| Internal: applied AI / research | <name> | <name> | 2 business days |
| Internal: SA / implementation | <name> | <name> | 2 business days |
| Internal: TAM / CSE | <name> | <name> | 1 business day |

The bench is not the role card; it is the operational companion to
the role card. Both live at the top of the pilot repo.

### 2.6 What escalation actually looks like

An escalation that works has three properties:

1. **Written.** In the pilot's channel or ticketing system, not a
   verbal "hey can you look at this." Future-you will need to re-find
   it; the customer's audit will need to see it.
2. **Framed with the question and the three alternatives the FDE
   considered.** Specialists hate being asked "what should we do?"
   with no context; they warm up to "here are the three options I
   see, here's the one I lean toward, what am I missing?"
3. **Carries the standards hook.** "This is a NIST AI RMF **Govern**
   item (vendor-risk paperwork)" tells the specialist why their
   function is on the hook, and gives the customer's compliance
   function a line in their audit trail.

## 3. Validation steps

Before shipping the decision table to the trainee's mentor:

1. **The seven questions are answered per situation.** No ambient
   gut calls.
2. **Every E and E! names a specific specialist with capacity
   today.** A specialist with no capacity is a hobby escalation;
   promote to the backup or to a time-boxed spike.
3. **Every G+ has a time budget and a fallback E path.** Open-ended
   spikes are G decisions in disguise.
4. **No situation involving PII, credentials, production data, or a
   security-incident signal is G or G+.** Q5 is the hardest gate;
   enforce it.
5. **Every escalation has the standards anchor named.** NIST AI RMF
   function (Govern / Map / Measure / Manage) plus, where relevant,
   OWASP ML Top 10 / MITRE ATLAS / vertical regime.
6. **The specialist bench is filled in with names, not roles.**
   Empty cells are the top of the pilot's risk register.
7. **The weekly status memo (exercise-04) reflects escalations
   opened and closed this week.** Escalations that do not show up in
   the memo are not escalations; they are the FDE quietly carrying
   extra work.

## 4. Rubric / review checklist

Score 0–2 per row. 14/22 passes.

| Dimension | 0 — Missing | 1 — Partial | 2 — Strong |
|---|---|---|---|
| Buckets defined (G, G+, E, E!) | <4 buckets | 4 buckets, fuzzy | 4 buckets with explicit gating criteria |
| Seven gating questions applied per situation | None | Some | All seven, per situation |
| Reversibility and blast-radius weighted heavily | Not weighted | Mentioned | Drives bucket in the worked table |
| Role-card tie-in | Absent | Mentioned | Every situation references the role-card row |
| PII / security / legal items always E or E! | Missed | Mixed | Enforced by Q5 rule |
| G+ has time budget and fallback E | None | Time budget only | Time budget + named fallback |
| Specialist bench filled in | Role names only | Partial names | Names + backups + SLAs |
| Escalations are written and framed | Verbal only | Written but unframed | Written, three-alternative framing, standards anchor |
| Escalations appear in weekly memo | Not tracked | Mentioned | Weekly memo lists opened/closed escalations |
| Standards anchor per escalation | None | Some | NIST AI RMF function named on each |
| Worked situations cover reversibility, security, legal, SRE, and model-level cases | ≤3 types | Mixed | ≥10 situations spanning all five categories |

## 5. Common mistakes

- **Treating generalism as a virtue, not a tool.** Generalism exists
  so the FDE can own the round-trip. When a task is outside the safe
  envelope, generalism becomes a liability. Senior FDEs escalate more
  than junior ones, not less.
- **"I'll do it quickly" on irreversible actions.** An irreversible
  action done quickly is still irreversible. Q1 is a hard gate.
- **Confusing "I can do this" with "I should do this now."** Capability
  in the abstract is not a license to act at this customer this week.
  Q6 is a per-customer gate.
- **Asking "should I escalate?" in the moment.** Decide the drill at
  engagement start, before the heat is on. In the heat, apply the
  table; do not re-derive it.
- **Escalating without framing.** A bare "please help" burns specialist
  capacity. Frame the question, the three alternatives, the lean, and
  the standards hook.
- **Using "the team" instead of a name.** Teams have no capacity; people
  do. Fill in the bench.
- **Open-ended G+ spikes.** A spike without a deadline is a tax on the
  whole engagement. Set the clock; enforce the clock.
- **Skipping the standards anchor.** Standards hooks are not bureaucracy;
  they are how the specialist's work turns into the customer's audit
  evidence. Attach them.
- **Carrying silent escalations.** The FDE quietly does what should be
  CO-OWN or DEFER work because it's faster today. It hollows out the
  customer's own ownership and poisons the hand-off at Phase 5
  (exercise-04). Surface in the weekly memo.
- **Treating oncall pages as "always G."** Pages are G by default
  during FDE oncall, but a page that signals customer production is
  involved flips to E! and the customer's SRE becomes primary.
- **Forgetting Q5 under time pressure.** The PII/security/legal gate
  is the one most often skipped when the FDE is tired. Keep the
  seven questions physically visible in the pilot's working repo.

## 6. References

- **NIST AI Risk Management Framework** — Govern, Map, Measure,
  Manage functions used as the standards anchor on each escalation.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- **OWASP Machine Learning Security Top 10** — threat vocabulary
  invoked on Q5 security-related escalations.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- **MITRE ATLAS** — adversarial-tactics vocabulary for incident-
  escalation framing when a suspected model-level attack is involved.
  <https://atlas.mitre.org/>
- Cross-references: exercise-01 (invariants; "operates inside a
  customer risk envelope" is the discipline underneath Q5),
  exercise-02 (role-card rows drive Q3), exercise-03 (adjacent-role
  bench is the specialist pool), exercise-04 (escalations surface in
  the weekly memo; Phase 3 and Phase 5 depend on this drill),
  mod-104 ex-05 (fine-tune-vs-not drill parallels this pattern at
  the technical layer), mod-108 (customer security and compliance),
  mod-110 (observability and oncall drills).

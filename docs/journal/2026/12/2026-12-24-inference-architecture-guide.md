# Inference Architecture Technical Guide

Date: 2026-12-24
Status: source draft authored; static correspondence checked; native validation, rendering and human review pending

A new Document Project,
`src/main/smartdox/technical-guide/inference/textus-cncf-inference-architecture.dox/`,
describes the inference side of the Textus/CNCF knowledge architecture. It has a
shared Core, Japanese and English Documents, a bilingual SmartDox manuscript and
three figures.

## Direction given by the user

- Connect RDF-based inference, the rule engine and generative AI, and keep data,
  derived facts and AI output separate.
- Place terms (BoK), Entities and Information under one abstract
  model, named Idea (it was called Knowledge in earlier drafts). The
  knowledge-side guide defines that part and this guide refers to it.
- Generate the fact model in advance, retrieve it through MCP, and also infer
  dynamically. Integrate the fact model with the security model.
- Keep the rule engine separate from the state machine and from middleware
  functions owned by CNCF.

- `textus-semantic-integration-engine` (SIE) builds IdeaSpace, the whole formed
  by connecting terms, Entities and Information as Ideas. This replaces the
  earlier role in which SIE also derived and held facts.
- `textus-fact-lens`, a provisional name for a component yet to be created,
  builds FactSpace internally by applying criteria common to everyone, and cuts
  out a fact model by the user's context and interests. The result is available
  through MCP. It publishes no update operations. Workbench does not publish MCP.
- The guide opens with the core flow: Ideas are the input, facts are built from
  them, and the facts are the basis of generative AI's reasoning. Idea covers
  terms, Entities and Information; a fact is an object or a triple.
- Tacit and explicit knowledge follow the definitions published on
  SimpleModeling.org: people and organizations, and AI, each hold both. Textus
  prepares shared explicit knowledge as Ideas and facts, generative AI computes
  with AI tacit knowledge, and its output is AI explicit knowledge. The
  knowledge-side guide covers the spiral.
- A fact is the basic unit of meaning handled by the rule engine. Fact is an
  abstraction. Its basic form is an object, as in Drools, because CNCF is based
  on objects. An RDF triple is another form, written term/predicate/term. The
  connecting part is called a predicate, not a fact as in term/fact. This
  replaces the earlier proposals of a subject, predicate and value and of a
  subject in the CNCF `Fact`.
- Conclusions of generative AI are not facts. They are called unconfirmed AI
  explicit knowledge. Facts have two classes, data and derived.
- FactSpace keeps statements, and they are assembled into objects by subject.
  Each item keeps its class and grounds, and conclusions return as statements.
  The current CNCF `Fact` can carry a Record, but expressions in the built-in
  evaluator cannot refer to its attributes.
- The structure has three stages: IdeaSpace, FactSpace and the fact model. The
  latter two are above IdeaSpace and not part of it. `textus-fact-lens` remains
  a provisional name, and the name fact model is awaiting confirmation.

## Choices made while drafting, awaiting review

- Unconfirmed AI explicit knowledge is not a rule premise. A person confirms
  it and it returns as data through knowledge-side registration.
- FactSpace is a rebuildable derivative held by version in KnowledgeWorkingSet
  form, outside approved Knowledge storage. A DataStore is added when several
  runtimes share it. Its version includes the reference time for validity
  periods, so questions about a past date use a separate version.
- textus-fact-lens directs the inference that derives facts. It calls RDF-based
  inference in SIE and rule evaluation in CNCF. Whether SIE or textus-fact-lens
  derives facts is awaiting confirmation. SIE has no RDF inference operation yet.
- One rule engine in CNCF is shared, with separate RuleSets for business
  decisions in Operations and derivation in textus-fact-lens. It handles facts,
  a stage above IdeaSpace, so SIE does not use it. SIE matches Ideas by
  identifiers and the RDF graph engine. This division is awaiting confirmation.
- Each RuleSet declares advance, dynamic or both. Dynamic inference uses only
  admitted RuleSets and declared conditions, and is not written back.
- A derived fact is returned only when its subject and all premises are readable,
  unless disclosure of the conclusion alone is explicitly permitted.
- Operation names `getFactNetwork`, `getFact`, `explainFact` and `inferFacts` are
  provisional.
- Letting generative AI call MCP in new applications requires a revision of the
  Textus AI Phase 7 policy.
- An application registers unconfirmed AI explicit
  knowledge as a Candidate through a public
  Workbench Operation. Registration, editing and approval are not published
  through MCP.
- The Operation called fixes the purpose. Client input supplies only targets,
  terms and conditions and cannot widen the readable scope.
- A fact model is reused only when its context and FactSpace version are all the
  same, with readability checked again.
- Following the 2026-11-15 plan, Workbench owns the Candidate and Information
  lifecycle and CNCF owns persistence. Workbench covers operations on
  Information, not rules, terms or Entities. The user plans to correct the current
  Workbench implementation. The structure is closed within Textus; upper-level
  applications are external systems that use public Operations.
- Each owner of a canonical source builds its part of Idea and passes it to
  SIE: textus-bok for terms and CNCF for Information. The user approved this
  Idea-centered architecture. It keeps the existing dependency from textus-bok
  to SIE. SIE connects the parts, makes correspondences across sources and
  manages the whole. Who builds the Idea for Entities is open. IdeaSpace is not
  edited directly but rebuilt from its canonical sources; this rule is a
  proposal. The knowledge-side guide defines Idea and its normalization rules.
- The standard rule model is the object form of the CML rule descriptions. The
  guide reads this as including expressions and default tables. Components
  manage it; the CNCF rule engine loads and executes it and records the version
  used. Where external expressions and tables are governed is open.
- RDF-based inference runs before rule evaluation. textus-fact-lens repeats the sequence
  only when a RuleSet declares that its conclusions add types or relationships,
  and does not publish a FactSpace that reaches the limit.
- textus-fact-lens asks a CNCF-defined interface whether the user can read a
  source object and limits facts accordingly. SIE does not handle permission.

## Sources and limits

Specifications and source of goldenport-cncf were read at 30ebaf5 (PR 6 head,
awaiting review), textus-bok at 4cbe674, textus-semantic-integration-engine at
984d8a4, textus-knowledge-workbench at b3127fb and textus-ai-core at c149884. The design was not executed. JSON structure, Core references,
Core pattern roles, bilingual correspondence and local links were checked with a
script. Cozy, HTML and PDF generation were not run.

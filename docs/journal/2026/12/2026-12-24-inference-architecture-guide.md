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
- Place terms (BoK), Entities and Information under an abstract Knowledge. The
  knowledge-side guide defines that part and this guide refers to it.
- Generate the fact model in advance, retrieve it through MCP, and also infer
  dynamically. Integrate the fact model with the security model.
- Keep the rule engine separate from the state machine and from middleware
  functions owned by CNCF.

- `textus-semantic-integration-engine` (SIE) operates and provides the fact
  model. CNCF connects to it through an SPI. Section 2.3 organizes the
  connections among Workbench, SIE and CNCF around MCP.

## Choices made while drafting, awaiting review

- AI opinions are not rule premises. A person confirms them and they return as
  data through knowledge-side registration.
- The generated fact model is a rebuildable derivative held by version in
  KnowledgeWorkingSet form, outside approved Knowledge storage. A DataStore is
  added when several runtimes share it.
- Each RuleSet declares advance, dynamic or both. Dynamic inference uses only
  admitted RuleSets and declared conditions, and is not written back.
- A derived fact is returned only when its subject and all premises are readable,
  unless disclosure of the conclusion alone is explicitly permitted.
- Operation names `getFactNetwork`, `getFact`, `explainFact` and `inferFacts` are
  provisional.
- Letting generative AI call MCP in new applications requires a revision of the
  Textus AI Phase 7 policy.
- CNCF's `/mcp` publishes the Operations of SIE, textus-bok and Workbench. Of
  Workbench, only `registerProposal` is proposed for publication. Editing,
  approval and admission stay with the human interface. The current Workbench
  specification publishes no Candidate Operation.
- The user stated that no route from Workbench to KnowledgeHub should exist. The
  guide follows the 2026-11-15 plan: Workbench owns the Candidate and Information
  lifecycle and CNCF owns persistence. Workbench at b3127fb still calls
  KnowledgeHub's `admitInformation` and semantic formation Operations. The user
  plans to correct that implementation.
- The user stated that KnowledgeHub is a framework separate from Textus and not a
  Textus basic function. It absorbs the requests of upper-level applications and
  selects Textus components. The guide closes the structure within Textus and
  shows KnowledgeHub only as an example of an external system.
- SIE asks a CNCF-defined interface whether the user can read a source object.

## Sources and limits

Specifications and source of goldenport-cncf were read at 30ebaf5 (PR 6 head,
awaiting review), textus-bok at 4cbe674, textus-semantic-integration-engine at
984d8a4, textus-knowledge-workbench at b3127fb and textus-ai-core at c149884. KnowledgeHub drafts 01-12 were read; its
source was not. The design was not executed. JSON structure, Core references,
Core pattern roles, bilingual correspondence and local links were checked with a
script. Cozy, HTML and PDF generation were not run.

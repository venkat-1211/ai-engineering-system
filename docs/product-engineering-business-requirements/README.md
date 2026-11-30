
# Product Engineering & Business Requirements

## 1. Purpose

This directory contains the product engineering and business requirements standards for the AI Engineering System.

It defines a consistent approach to discovering product opportunities, understanding business problems, gathering requirements, planning product scope, prioritizing work, measuring outcomes, and continuously improving products.

These standards connect business objectives and user needs with architecture, software engineering, testing, security, release management, and production operations.

## 2. Objectives

The objectives of this documentation are to:

1. Establish a standardized product engineering lifecycle.
2. Improve product discovery and problem validation.
3. Define stakeholder responsibilities and decision ownership.
4. Establish reliable user research and evidence management.
5. Standardize personas, user journeys, and workflows.
6. Improve requirements elicitation, analysis, and documentation.
7. Define functional and non-functional requirements.
8. Establish consistent user stories and acceptance criteria.
9. Introduce transparent prioritization and roadmap management.
10. Establish MVP planning and scope control.
11. Define product metrics and measurable business outcomes.
12. Improve collaboration between product and engineering teams.
13. Establish requirements traceability and change governance.
14. Support continuous product evaluation and improvement.

## 3. Documentation Index

| Document | Description |
|---|---|
| [01. Product Engineering Operating Model](01-product-engineering-operating-model.md) | Product engineering lifecycle, responsibilities, operating principles, and decision-making |
| [02. Product Discovery and Problem Validation](02-product-discovery-and-problem-validation.md) | Opportunity identification, problem discovery, hypotheses, and validation |
| [03. Business Context and Stakeholder Analysis](03-business-context-and-stakeholder-analysis.md) | Business objectives, stakeholder identification, ownership, and decision rights |
| [04. User Research and Evidence Quality](04-user-research-and-evidence-quality.md) | Research planning, interviews, evidence collection, and research integrity |
| [05. Personas, Journeys, and Workflows](05-personas-journeys-and-workflows.md) | User personas, customer journeys, process mapping, and workflow analysis |
| [06. Requirements Engineering](06-requirements-engineering.md) | Requirements elicitation, analysis, specification, validation, and traceability |
| [07. Functional Requirements and Business Rules](07-functional-requirements-and-business-rules.md) | Functional behavior, business rules, use cases, data, and integration requirements |
| [08. Non-Functional Requirements](08-non-functional-requirements.md) | Performance, reliability, security, scalability, accessibility, and maintainability |
| [09. User Stories and Acceptance Criteria](09-user-stories-and-acceptance-criteria.md) | User story standards, acceptance criteria, Definition of Ready, and Definition of Done |
| [10. Prioritization and Product Roadmap](10-prioritization-and-product-roadmap.md) | Prioritization frameworks, roadmap development, dependencies, and backlog management |
| [11. MVP and Scope Management](11-mvp-and-scope-management.md) | MVP definition, experimentation, scope boundaries, and change decisions |
| [12. Product Metrics and Outcome Measurement](12-product-metrics-and-outcome-measurement.md) | KPIs, product analytics, measurement definitions, and outcome evaluation |
| [13. Product Release and Launch Readiness](13-product-release-and-launch-readiness.md) | Release planning, launch readiness criteria, cross-functional coordination, and rollout controls |
| [14. Change Control, Traceability, and Governance](14-change-control-traceability-and-governance.md) | Requirements changes, impact assessments, approvals, and governance |
| [15. AI-Assisted Product Engineering Workflows](15-product-engineering-ai-assisted-workflows.md) | Controlled AI assistance, evidence classification, untrusted-input/prompt-injection protection, and human approval gates |
| [16. Product Engineering Final Quality Gates](16-product-engineering-final-quality-gates.md) | End-to-end product engineering quality gates, readiness criteria, and release verification |

## 4. Product Engineering Lifecycle

Product initiatives should follow an appropriate version of this lifecycle:

1. Opportunity identification.
2. Problem discovery.
3. Problem validation.
4. Business context analysis.
5. Stakeholder analysis.
6. User research.
7. Requirements engineering.
8. Functional and non-functional analysis.
9. User story preparation.
10. Prioritization and roadmap planning.
11. MVP and scope definition.
12. Architecture and engineering alignment.
13. Implementation and quality assurance.
14. Release readiness.
15. Product outcome measurement.
16. Continuous improvement.

The lifecycle may be iterative. Teams may revisit discovery, requirements, and prioritization when new evidence or constraints emerge.

## 5. Documentation Structure

Stage 13 consists of five supporting documentation areas across the repository.

### 5.1 Core Standards (16 Standards + README)

Location:

`docs/product-engineering-business-requirements/`

Contains the 16 core product engineering standards (`01` through `16`) covering principles, processes, workflows, governance requirements, AI-assisted workflows, and quality gates.

### 5.2 Reusable Templates (10 Templates)

Location:

`ai/templates/product-engineering/`

Contains 10 reusable templates: acceptance criteria, business requirements document (BRD), MVP scope, NFR catalogue, product metrics dictionary, product requirements document (PRD), product roadmap, requirements traceability matrix (RTM), stakeholder register, and user story. Dedicated discovery research plan and product brief templates are not currently included in Stage 13.

### 5.3 Quality Checklists (6 Checklists)

Location:

`ai/checklists/product-engineering/`

Contains 6 verification checklists (`ST13-CHK-001` through `ST13-CHK-006`) for discovery, requirements quality, MVP scope review, product release readiness, and documentation auditing. Discovery uses two distinct checklists:

- `ai/checklists/product-engineering/product-discovery-checklist.md` (`ST13-CHK-001`): Author self-check and discovery work progress checklist used by the discovery owner or analyst while preparing discovery outputs.
- `ai/checklists/product-engineering/product-discovery-review-checklist.md` (`ST13-CHK-004`): Independent discovery gate review checklist used by an independent reviewer to evaluate discovery quality and readiness.

### 5.4 AI Execution Prompts (2 Prompts)

Location:

`ai/prompts/product-engineering/`

Contains 2 controlled AI prompts:

1. `ai/prompts/product-engineering/product-requirements-analysis-prompt.md` — Structured product requirements analysis, classification, traceability, evidence tracking, and human review.
2. `ai/prompts/product-engineering/product-engineering-independent-audit-prompt.md` — Independent read-only audit of the product engineering documentation package.

### 5.5 Stage 13 Governance Addendum

Location:

`AGENTS_STAGE_13_ADDENDUM.md`

Supplements root `AGENTS.md` (without replacing or modifying it) with Stage 13 governance, requirements engineering, AI safety, verification vocabulary, and human approval boundaries.

## 6. Core Product Engineering Principles

### 6.1 Evidence Before Assumptions

Separate verified facts, stakeholder statements, assumptions, and hypotheses.

Do not present unverified assumptions as established business facts.

### 6.2 User and Business Value

Product work must connect to an identifiable user problem, business objective, operational need, or risk reduction objective.

### 6.3 Clarity and Testability

Requirements must be sufficiently precise to support implementation, verification, and acceptance.

### 6.4 Traceability

Important product requirements should be traceable to their source, business objective, implementation items, verification evidence, and approval decisions.

### 6.5 Controlled Prioritization

Prioritization decisions must consider business value, user impact, technical feasibility, risk, dependencies, and available resources.

### 6.6 Measurable Outcomes

Product success must be evaluated using clearly defined metrics and observable outcomes rather than feature completion alone.

### 6.7 Human Accountability

AI may assist with analysis, documentation, classification, and recommendations.

Authorized humans retain responsibility for business decisions, approvals, financial commitments, and consequential product changes.

## 7. Relationship With Previous Engineering Stages

Stage 13 extends the existing engineering framework without replacing previous standards.

| Stage | Integration |
|---|---|
| Stage 1 | Universal engineering principles and quality standards |
| Stage 2 | Controlled AI tool integration |
| Stage 3 | Technology-specific engineering standards |
| Stage 4 | Project engineering workflow |
| Stage 5 | Multi-agent orchestration |
| Stage 6 | Engineering Governance, Risk & Compliance |
| Stage 7 | Observability and Operations |
| Stage 8 | Knowledge management |
| Stage 9 | Testing, evaluation, and quality assurance |
| Stage 10 | AI Security & Threat Modeling |
| Stage 11 | Release Engineering |
| Stage 12 | Architecture and system design |

Product requirements must remain compatible with the applicable standards from these stages.

## 8. Required Product Artifacts

Depending on project size, risk, and complexity, a product initiative should maintain appropriate versions of the following artifacts:

- Product brief.
- Business objectives.
- Problem statement.
- Product hypotheses.
- Stakeholder register.
- Research plan and evidence records.
- User personas.
- User journey maps.
- Business workflows.
- Functional requirements catalogue.
- Non-functional requirements catalogue.
- Business rules.
- User stories.
- Acceptance criteria.
- Product backlog.
- Prioritization records.
- Product roadmap.
- MVP scope definition.
- Risk and dependency register.
- Product metrics definitions.
- Change request records.
- Decision and approval records.

Not every project requires every artifact. The responsible product owner must determine the appropriate documentation depth.

## 9. AI-Assisted Product Engineering Rules

AI-assisted product work must follow these constraints:

1. Do not fabricate user research findings.
2. Do not invent customer statements or stakeholder approvals.
3. Do not manufacture market research or financial data.
4. Identify missing information explicitly.
5. Separate facts from assumptions and hypotheses.
6. Preserve source requirements and their original meaning.
7. Identify ambiguous and conflicting requirements.
8. Explain uncertainty and limitations.
9. Request human validation where evidence is insufficient.
10. Never independently approve consequential business decisions.

## 10. Quality Expectations

All Stage 13 documents must:

- Use professional and consistent terminology.
- Contain practical, actionable guidance.
- Include relevant examples where appropriate.
- Clearly distinguish mandatory rules from recommendations.
- Define responsibilities where applicable.
- Include measurable verification criteria where possible.
- Reference related engineering standards.
- Avoid unsupported claims and invented project-specific values.
- Maintain valid relative Markdown links.
- Remain compatible with the repository's root governance instructions.

## 11. Stage Completion Criteria

Stage 13 documentation is ready for integration when:

- All planned documentation files are created.
- All templates contain usable structures and instructions.
- All checklists contain actionable verification items.
- All AI prompts include clear execution constraints.
- Cross-stage references are valid.
- No earlier stage documentation has been unintentionally modified.
- Root `AGENTS.md` and root `README.md` are preserved.
- Documentation validation passes.
- Independent read-only audit passes.
- Human review and approval are obtained.

## 12. Maintenance

Product engineering standards should be reviewed when:

- The engineering operating model changes.
- New product governance requirements are introduced.
- Existing requirements practices prove insufficient.
- Security, privacy, or compliance obligations change.
- New product delivery methods are adopted.
- Significant audit findings require corrective action.

Changes must follow the repository's established documentation governance and approval process.

---

**Stage:** 13  
**Category:** Product Engineering & Business Requirements  
**Status:** In Development  
**Documentation Format:** Markdown  
**Governance:** Human Approved  
**AI Assistance:** Controlled  

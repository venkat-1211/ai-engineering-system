
# 02. Product Discovery and Problem Validation

## 1. Purpose

This document establishes the standards for identifying product opportunities, understanding user problems, validating business needs, and determining whether an opportunity should progress into product definition and engineering.

Product discovery helps teams reduce uncertainty before committing significant engineering resources.

The objective is to ensure that products and features are developed to solve meaningful problems rather than simply implementing unvalidated requests or assumptions.

## 2. Scope

This standard applies to:

- New product ideas.
- SaaS product opportunities.
- New feature proposals.
- Existing product improvements.
- Customer-requested functionality.
- Internal business automation.
- Product modernization.
- Market-driven product changes.
- New integrations and platform capabilities.
- Technology-driven product opportunities.

Discovery depth must be proportional to the opportunity's uncertainty, cost, risk, and business impact.

## 3. Product Discovery Principles

### 3.1 Understand Before Building

Teams must understand the problem before committing to a solution.

A requested feature is not automatically proof that the underlying problem is understood.

### 3.2 Evidence Over Opinions

Discovery decisions should use available evidence rather than relying exclusively on individual opinions or assumptions.

Evidence may include:

- Customer interviews.
- User feedback.
- Product analytics.
- Support tickets.
- Sales observations.
- Existing workflow records.
- Process measurements.
- Market research.
- Prototype evaluation.

### 3.3 Separate Problems From Solutions

A problem describes an unmet need or difficulty.

A solution describes a possible way to address that problem.

Document both separately.

Example:

Problem:
Customers cannot easily track the status of their service requests.

Possible solution:
A customer-facing request tracking portal.

The portal is a proposed solution, not the problem itself.

### 3.4 Make Uncertainty Visible

When information is missing, explicitly document the uncertainty.

Do not convert an assumption into a confirmed fact simply because it appears in an AI-generated document or stakeholder proposal.

### 3.5 Validate the Highest-Risk Assumptions

Discovery should prioritize assumptions that could invalidate the opportunity.

Examples:

- Users actually experience the identified problem.
- The proposed target audience exists.
- The problem occurs frequently enough to matter.
- Users are willing to adopt a new workflow.
- The proposed solution is technically feasible.
- The business can support the product operationally.

## 4. Product Opportunity Identification

A product opportunity is a potential area where a product, service, or capability could create meaningful user or business value.

### 4.1 Opportunity Sources

Opportunities may originate from:

| Source | Example |
|---|---|
| Customer feedback | Repeated requests for better reporting |
| User behavior | Users repeatedly abandon a workflow |
| Support operations | High volume of repetitive support requests |
| Business strategy | Expansion into a new customer segment |
| Market research | An identified gap in available solutions |
| Internal operations | Manual processes causing delays |
| Technology change | New integration or automation capability |
| Regulatory change | New compliance-related product requirements |
| Product analytics | Low adoption of an important feature |
| Sales feedback | Repeated customer objections |

### 4.2 Opportunity Record

Every significant opportunity should have an identifiable record containing:

- Opportunity ID.
- Opportunity title.
- Date identified.
- Source.
- Description.
- Affected users or stakeholders.
- Business context.
- Expected value.
- Known constraints.
- Initial assumptions.
- Proposed owner.
- Current status.

### 4.3 Opportunity Classification

Opportunities may be classified as:

- New product.
- New feature.
- Existing feature enhancement.
- User experience improvement.
- Operational improvement.
- Technical modernization.
- Security or compliance improvement.
- Integration opportunity.
- Cost optimization.
- Reliability improvement.

Classification helps determine the appropriate discovery process.

## 5. Problem Definition

### 5.1 Problem Statement

A problem statement must describe:

1. Who experiences the problem.
2. What difficulty they experience.
3. When or where the problem occurs.
4. Why the problem matters.
5. What evidence supports the statement.
6. What remains unknown.

Recommended structure:

> [Target user] experiences [specific problem] during [context or workflow], resulting in [observable consequence]. Available evidence includes [evidence source]. The following aspects remain uncertain: [unknowns].

### 5.2 Problem Statement Quality

A good problem statement must be:

- Specific.
- Understandable.
- User-oriented.
- Evidence-aware.
- Free from premature solution assumptions.
- Relevant to an identifiable business or user outcome.

Avoid vague descriptions such as:

- The application needs improvement.
- Customers want better features.
- The system should become modern.
- The company needs an AI platform.

These statements require further investigation.

### 5.3 Problem Decomposition

Complex problems should be divided into smaller problem areas.

For each area, identify:

- User group.
- Current process.
- Pain point.
- Trigger.
- Frequency.
- Impact.
- Existing workaround.
- Root cause.
- Supporting evidence.

Do not assume that the most visible symptom is the root cause.

## 6. User and Customer Segmentation

Discovery must identify the people affected by the problem.

Possible categories include:

- Direct customers.
- End users.
- Administrators.
- Business owners.
- Internal employees.
- Operational teams.
- External partners.
- Integration consumers.
- Compliance stakeholders.

For each relevant segment, identify:

- Main responsibilities.
- Goals.
- Current workflow.
- Important needs.
- Constraints.
- Technical capabilities.
- Accessibility considerations.
- Adoption barriers.

Avoid creating fictional personas and presenting them as research findings.

When actual user research is unavailable, clearly label personas as provisional or hypothesis-based.

## 7. Discovery Research Methods

Select research methods based on the type of uncertainty.

### 7.1 Stakeholder Interviews

Purpose:

Understand business objectives, operational constraints, and stakeholder expectations.

Useful topics:

- Business goals.
- Existing workflows.
- Current challenges.
- Operational limitations.
- Regulatory requirements.
- Success expectations.
- Dependencies.

### 7.2 User Interviews

Purpose:

Understand user behavior, needs, and difficulties.

Interview questions should encourage specific examples.

Useful questions:

- Can you describe the last time you experienced this problem?
- What were you trying to accomplish?
- What steps did you follow?
- What made the task difficult?
- How do you currently work around it?
- What happens when the task fails?
- How frequently does this occur?

Avoid leading questions that encourage users to agree with a proposed solution.

### 7.3 Observation

Observe users performing relevant tasks when appropriate.

Record:

- Actual workflow.
- Time-consuming activities.
- Repeated actions.
- Errors.
- Workarounds.
- Contextual constraints.

Do not collect personal or confidential information beyond the authorized research scope.

### 7.4 Analytics Review

Analyze available product or operational data.

Examples:

- Funnel abandonment.
- Feature adoption.
- Task completion.
- Search behavior.
- Error frequency.
- Support request categories.
- Workflow duration.

Analytics must be interpreted in context. Correlation does not automatically establish causation.

### 7.5 Surveys

Surveys can help gather structured feedback from a broader audience.

Survey design should:

- Use clear questions.
- Avoid leading wording.
- Distinguish behavior from opinion.
- Identify the respondent population.
- Record collection dates.
- Document response limitations.

### 7.6 Prototype Evaluation

Prototypes may be used to test:

- User understanding.
- Navigation.
- Workflow suitability.
- Interaction expectations.
- Concept acceptance.
- Potential usability issues.

A positive prototype response does not automatically establish market demand or willingness to pay.

## 8. Evidence Management

### 8.1 Evidence Categories

Every discovery statement should be classified appropriately.

| Category | Meaning |
|---|---|
| Verified fact | Supported by an identified and reviewed source |
| Stakeholder statement | Information supplied by an identified stakeholder |
| Research observation | Directly observed research evidence |
| Analytics observation | Result derived from available data |
| Assumption | Belief not yet sufficiently validated |
| Hypothesis | A testable proposed explanation or expectation |
| Recommendation | A proposed action based on available information |
| Unknown | Information that has not been established |

### 8.2 Evidence Record

Important evidence should include:

- Evidence ID.
- Description.
- Source type.
- Source reference.
- Collection date.
- Relevant user segment.
- Collection method.
- Reliability limitations.
- Related problem or hypothesis.
- Reviewer.
- Validation status.

### 8.3 Evidence Quality

Evidence quality should consider:

- Source credibility.
- Relevance.
- Recency.
- Sample limitations.
- Collection method.
- Possible bias.
- Consistency with other evidence.
- Reproducibility where applicable.

Do not assign arbitrary confidence percentages without a defined assessment method.

### 8.4 Contradictory Evidence

When evidence conflicts:

1. Record both observations.
2. Identify their sources.
3. Examine differences in user segments or context.
4. Evaluate collection methods.
5. Identify possible bias.
6. Conduct additional research where necessary.
7. Record the final interpretation and remaining uncertainty.

Conflicting evidence must not be silently discarded.

## 9. Hypothesis Development

A hypothesis is a testable statement about a user problem, behavior, business outcome, or proposed solution.

### 9.1 Hypothesis Structure

Recommended structure:

> We believe [target audience] experiences [problem or behavior] because [proposed explanation]. If we [proposed intervention], we expect [measurable outcome]. We will evaluate this using [measurement method].

### 9.2 Hypothesis Categories

**Problem hypothesis**

Describes whether a problem exists.

**User hypothesis**

Describes a target user's needs or behavior.

**Solution hypothesis**

Describes whether a proposed solution may address the problem.

**Value hypothesis**

Describes whether the solution creates meaningful user or business value.

**Feasibility hypothesis**

Describes whether the proposed solution can be implemented and operated within relevant constraints.

**Adoption hypothesis**

Describes whether users are likely to adopt the solution.

### 9.3 Hypothesis Register

Maintain the following information:

- Hypothesis ID.
- Hypothesis statement.
- Category.
- Supporting evidence.
- Contradictory evidence.
- Validation method.
- Expected observation.
- Actual observation.
- Outcome.
- Owner.
- Status.

Possible statuses:

- Proposed.
- Under Investigation.
- Supported.
- Rejected.
- Inconclusive.
- Replaced.

A supported hypothesis is not necessarily universally true. Its validity remains limited by the evidence and context.

## 10. Problem Validation

Problem validation evaluates whether the identified problem is sufficiently real, relevant, and important to justify further product work.

### 10.1 Validation Dimensions

Evaluate:

**User relevance**
- Is the problem experienced by the intended users?
- Is the problem understandable?
- Does it affect important user goals?

**Frequency**
- How often does the problem occur?
- Is the frequency supported by evidence?

**Impact**
- Does the problem cause measurable inconvenience, cost, delay, errors, or risk?

**Current alternatives**
- How do users currently address the problem?
- Are existing solutions sufficient?

**Business relevance**
- Does solving the problem support a business objective?

**Feasibility**
- Are there plausible implementation and operational approaches?

**Risk**
- Are there security, privacy, regulatory, or operational concerns?

### 10.2 Validation Methods

Appropriate methods may include:

- User interviews.
- Workflow observation.
- Existing product data.
- Support ticket analysis.
- Prototype testing.
- Process measurement.
- Technical feasibility assessment.
- Controlled experiments.

The validation method must match the hypothesis being tested.

### 10.3 Validation Outcome

Use one of the following outcomes:

| Outcome | Meaning |
|---|---|
| Validated | Available evidence sufficiently supports the problem |
| Partially validated | Some aspects are supported, but important uncertainties remain |
| Not validated | Evidence does not sufficiently support the problem |
| Inconclusive | Available evidence is insufficient to reach a conclusion |

Document the evidence and reasoning behind each outcome.

## 11. Solution Discovery

Solution discovery begins after the problem is sufficiently understood.

### 11.1 Explore Multiple Solutions

Do not assume the first proposed solution is the best option.

Evaluate alternatives such as:

- Process improvement.
- Existing software configuration.
- Integration with an existing platform.
- New application functionality.
- Automation.
- Reporting improvements.
- Training or documentation.
- A new software product.

### 11.2 Solution Evaluation

Compare potential solutions using:

- User value.
- Business value.
- Technical feasibility.
- Implementation effort.
- Security and privacy impact.
- Operational complexity.
- Integration dependencies.
- Maintainability.
- Scalability.
- Total ownership considerations.

### 11.3 Solution Evidence

Document:

- Proposed solution.
- Problem addressed.
- Expected user benefit.
- Expected business benefit.
- Supporting evidence.
- Known limitations.
- Assumptions.
- Technical dependencies.
- Risks.
- Validation approach.

## 12. Opportunity Prioritization

Product opportunities should be evaluated using transparent criteria.

Possible dimensions include:

- Strategic alignment.
- User impact.
- Business impact.
- Problem severity.
- Evidence quality.
- Implementation complexity.
- Technical risk.
- Operational cost.
- Time sensitivity.
- Dependency constraints.

A prioritization score is a decision aid, not a substitute for accountable judgment.

The detailed prioritization methods are defined in:

[docs/product-engineering-business-requirements/10-prioritization-and-product-roadmap.md](10-prioritization-and-product-roadmap.md)

## 13. Discovery Experiments

An experiment is a structured activity designed to reduce a specific uncertainty.

### 13.1 Experiment Definition

Every important experiment should define:

- Experiment ID.
- Hypothesis.
- Objective.
- Target audience.
- Method.
- Required resources.
- Success criteria.
- Guardrail criteria.
- Data collection method.
- Time boundary.
- Responsible owner.
- Approval requirements.

### 13.2 Experiment Types

Examples include:

- Interview-based validation.
- Usability testing.
- Clickable prototype testing.
- Workflow observation.
- Landing page experiments.
- Controlled feature experiments.
- Technical proof of concept.
- Data analysis.

The selected experiment must be appropriate to the hypothesis.

### 13.3 Ethical and Privacy Requirements

Experiments must:

- Respect participant consent.
- Follow applicable privacy requirements.
- Minimize collected personal information.
- Avoid misleading participants.
- Protect confidential information.
- Use approved data collection methods.
- Obtain required organizational approvals.

Do not conduct experiments that create unauthorized production changes or expose real customer data.

## 14. Discovery Exit Criteria

Discovery may progress to product definition when the applicable conditions are satisfied.

- [ ] The problem statement is documented.
- [ ] Target users or stakeholders are identified.
- [ ] Relevant evidence is recorded.
- [ ] Facts and assumptions are distinguished.
- [ ] Important hypotheses are documented.
- [ ] High-risk assumptions are evaluated.
- [ ] User impact is understood sufficiently.
- [ ] Business relevance is documented.
- [ ] Existing alternatives are considered.
- [ ] Solution options are evaluated.
- [ ] Important risks and constraints are recorded.
- [ ] Technical feasibility has been considered where necessary.
- [ ] Remaining uncertainties are explicitly documented.
- [ ] A responsible product owner is identified.
- [ ] Required human approval is recorded.

Not every discovery initiative needs to satisfy every item. Exceptions must be justified and documented.

## 15. Discovery Decision Outcomes

At the end of discovery, the authorized decision owner should select one of the following outcomes.

### 15.1 Proceed

The problem and opportunity are sufficiently understood to progress into product definition.

### 15.2 Investigate Further

Additional evidence is required before making a decision.

### 15.3 Change Direction

Available evidence indicates that the original problem or proposed approach should be revised.

### 15.4 Pause

The opportunity may be valuable but cannot currently progress because of resource, dependency, timing, or organizational constraints.

### 15.5 Stop

The opportunity does not justify further investment based on available evidence and constraints.

Record the decision rationale and approval owner.

## 16. AI-Assisted Product Discovery

AI tools may assist with:

- Organizing supplied research notes.
- Extracting themes from authorized evidence.
- Identifying repeated user problems.
- Drafting problem statements.
- Suggesting interview questions.
- Identifying missing research areas.
- Generating testable hypotheses.
- Comparing proposed solutions.
- Preparing discovery summaries.
- Identifying contradictions and uncertainty.

### 16.1 AI Restrictions

AI must not:

- Invent customer interviews.
- Fabricate research observations.
- Create fictional market statistics.
- Claim that users validated a solution without evidence.
- Invent customer quotations.
- Present assumptions as verified facts.
- Generate false experiment results.
- Claim stakeholder approval.
- Make final business investment decisions.

### 16.2 Required AI Output Labels

AI-generated discovery reports should distinguish:

- Source-backed findings.
- Stakeholder-provided information.
- Assumptions.
- Hypotheses.
- Recommendations.
- Unknown information.

When source material is unavailable, AI must state that the analysis is preliminary.

### 16.3 Human Review

An authorized human must review:

- Research summaries.
- Problem validation conclusions.
- Market-related claims.
- Business opportunity recommendations.
- Proposed experiments.
- Decisions to proceed, pause, or stop.

## 17. Discovery Deliverables

A completed discovery activity should produce appropriate versions of:

1. Opportunity record.
2. Problem statement.
3. Target user definition.
4. Research plan.
5. Research evidence register.
6. Hypothesis register.
7. Problem validation report.
8. Solution options.
9. Experiment records.
10. Risk and uncertainty register.
11. Discovery decision record.

For research process and evidence quality guidance, refer to [docs/product-engineering-business-requirements/04-user-research-and-evidence-quality.md](04-user-research-and-evidence-quality.md). Where relevant sections support documenting product context and requirements, refer to [ai/templates/product-engineering/product-requirements-document-template.md](../../ai/templates/product-engineering/product-requirements-document-template.md). Note that a dedicated discovery research plan template is not currently included in Stage 13.

## 18. Common Discovery Failures

Avoid the following practices:

### 18.1 Solution-First Development

Starting implementation before understanding the problem.

### 18.2 Confirmation Bias

Collecting only evidence that supports an existing idea.

### 18.3 Leading Questions

Asking users questions designed to obtain agreement.

### 18.4 Unsupported Market Claims

Treating assumptions or informal opinions as proven demand.

### 18.5 Ignoring Negative Evidence

Discarding research that contradicts the preferred solution.

### 18.6 Premature Commitment

Committing to scope and delivery dates before understanding important dependencies.

### 18.7 Over-Researching

Continuing discovery without a clear objective or decision that the research is intended to support.

### 18.8 AI-Generated Evidence

Using generated examples or synthetic research as if they were actual customer observations.

## 19. References

Related Stage 13 documents:

- [docs/product-engineering-business-requirements/01-product-engineering-operating-model.md](01-product-engineering-operating-model.md)
- [docs/product-engineering-business-requirements/03-business-context-and-stakeholder-analysis.md](03-business-context-and-stakeholder-analysis.md)
- [docs/product-engineering-business-requirements/04-user-research-and-evidence-quality.md](04-user-research-and-evidence-quality.md)
- [docs/product-engineering-business-requirements/05-personas-journeys-and-workflows.md](05-personas-journeys-and-workflows.md)
- [docs/product-engineering-business-requirements/10-prioritization-and-product-roadmap.md](10-prioritization-and-product-roadmap.md)
- [docs/product-engineering-business-requirements/11-mvp-and-scope-management.md](11-mvp-and-scope-management.md)

Related reusable templates (note: dedicated discovery research plan and product brief templates are not currently included in Stage 13; use these existing templates only where their sections apply):

- [ai/templates/product-engineering/business-requirements-document-template.md](../../ai/templates/product-engineering/business-requirements-document-template.md) (for business context and objectives where appropriate)
- [ai/templates/product-engineering/product-requirements-document-template.md](../../ai/templates/product-engineering/product-requirements-document-template.md) (for structured product context and requirements where appropriate)

Related engineering standards:

- Stage 6 — Engineering Governance, Risk & Compliance.
- Stage 8 — Knowledge Management and Continuous Learning.
- Stage 10 — AI Security & Threat Modeling.
- Stage 12 — Architecture and System Design.

---

**Document ID:** ST13-PE-002  
**Stage:** 13 — Product Engineering & Business Requirements  
**Category:** Product Discovery  
**Status:** Standard  
**Version:** 1.0  
**Review Requirement:** Human Review  
**Owner:** Assigned Product Owner

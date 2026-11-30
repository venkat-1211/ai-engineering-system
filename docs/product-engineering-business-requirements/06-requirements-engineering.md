
# 06. Requirements Engineering

## 1. Purpose

This document establishes the requirements engineering standards for identifying, eliciting, analyzing, documenting, validating, prioritizing, and maintaining product requirements.

The objective is to transform business and user needs into clear, consistent, traceable, and verifiable requirements that engineering teams can implement.

## 2. Scope

This standard applies to:

- Functional requirements.
- Non-functional requirements.
- Business requirements.
- User requirements.
- System requirements.
- Data requirements.
- Integration requirements.
- Security requirements.
- Operational requirements.
- Regulatory requirements.
- Existing system enhancements.

## 3. Requirements Engineering Principles

### 3.1 Clear Source

Every important requirement should have an identifiable source.

### 3.2 Unambiguous Meaning

A requirement must communicate one understandable expectation.

### 3.3 Verifiability

A requirement must be capable of evaluation using an appropriate verification method.

### 3.4 Traceability

Requirements should be traceable to business objectives, stakeholders, implementation, and verification.

### 3.5 Controlled Change

Requirements must be updated through a controlled change process.

### 3.6 Appropriate Detail

Requirements must contain sufficient detail for their intended lifecycle stage without introducing unnecessary implementation assumptions.

## 4. Requirement Classification

Requirements should be classified according to their purpose.

| Category | Description |
|---|---|
| Business requirement | Organizational objective or business need |
| Stakeholder requirement | Expectation of a stakeholder |
| User requirement | Capability needed by a user |
| Functional requirement | Required system behavior |
| Non-functional requirement | Required quality characteristic |
| Data requirement | Required data structure, quality, or handling |
| Integration requirement | Interaction with external systems |
| Security requirement | Required security behavior or control |
| Operational requirement | Required operational capability |
| Regulatory requirement | Applicable legal or regulatory obligation |

A requirement may relate to more than one category, but its primary classification should remain clear.

## 5. Requirements Lifecycle

The standard lifecycle includes:

1. Requirement identification.
2. Requirement elicitation.
3. Requirement analysis.
4. Requirement classification.
5. Requirement documentation.
6. Requirement validation.
7. Requirement approval.
8. Requirement prioritization.
9. Requirement implementation.
10. Requirement verification.
11. Requirement change management.
12. Requirement retirement.

The lifecycle is iterative. New information may require earlier requirements to be reviewed.

## 6. Requirements Elicitation

Elicitation gathers requirements from relevant sources.

### 6.1 Elicitation Sources

- Business stakeholders.
- Product owners.
- Customers.
- End users.
- Existing documentation.
- Current applications.
- Business workflows.
- Support records.
- Operational teams.
- Security teams.
- Compliance representatives.
- Integration partners.

### 6.2 Elicitation Techniques

Suitable methods include:

- Interviews.
- Workshops.
- Document analysis.
- Observation.
- Surveys.
- Prototyping.
- Process analysis.
- Existing system analysis.
- Interface analysis.

Select methods according to the requirement type and uncertainty.

### 6.3 Elicitation Records

Record:

- Session ID.
- Date.
- Participants or roles.
- Objective.
- Discussion topics.
- Requirements identified.
- Decisions.
- Open questions.
- Assumptions.
- Follow-up actions.

## 7. Requirements Analysis

Analyze collected requirements before accepting them into the baseline.

Evaluate:

- Business relevance.
- User value.
- Completeness.
- Consistency.
- Feasibility.
- Dependencies.
- Risks.
- Security implications.
- Operational impact.
- Testability.
- Cost and complexity.

### 7.1 Ambiguity Detection

Identify statements containing unclear terms such as:

- Fast.
- Easy.
- Flexible.
- Secure.
- User-friendly.
- Real-time.
- Scalable.
- Reliable.

These terms must be clarified or converted into measurable expectations where applicable.

### 7.2 Conflict Detection

Identify requirements that:

- Contradict other requirements.
- Conflict with business rules.
- Exceed technical constraints.
- Violate security or privacy requirements.
- Create incompatible workflow behavior.

Record the conflict and obtain a decision from the authorized owner.

### 7.3 Dependency Analysis

Identify dependencies between:

- Requirements.
- User workflows.
- Data structures.
- External services.
- Architecture components.
- Business processes.
- Release activities.

## 8. Requirements Specification

Use a consistent structure for important requirements.

### 8.1 Requirement Record

Each requirement should include:

- Requirement ID.
- Requirement title.
- Requirement description.
- Requirement category.
- Source.
- Business justification.
- Related user or stakeholder.
- Priority.
- Acceptance criteria or verification method.
- Dependencies.
- Assumptions.
- Constraints.
- Risk.
- Owner.
- Status.
- Approval reference.

### 8.2 Requirement Identifiers

Use stable, unique identifiers.

Illustrative prefixes:

- BR: Business Requirement.
- STR: Stakeholder Requirement.
- UR: User Requirement.
- FR: Functional Requirement.
- NFR: Non-Functional Requirement.
- DR: Data Requirement.
- IR: Integration Requirement.
- SEC: Security Requirement.
- OR: Operational Requirement.

Example:

`FR-001`

Identifiers must remain stable when requirement descriptions are updated.

Do not reuse retired identifiers for unrelated requirements.

## 9. Requirement Writing Standards

A well-written requirement should be:

- Clear.
- Specific.
- Necessary.
- Feasible.
- Consistent.
- Verifiable.
- Traceable.

Use direct language.

Example:

Weak:

The application should provide a good search experience.

Improved:

The application shall allow an authorized user to search customer records using the configured searchable fields.

The actual searchable fields, authorization rules, and expected performance must be defined separately.

Avoid combining several unrelated behaviors into one requirement.

## 10. Functional Requirements

Functional requirements describe what the system must do.

Examples include:

- User authentication.
- Record creation.
- Record updates.
- Data retrieval.
- Search and filtering.
- Workflow transitions.
- Approval processing.
- Notifications.
- Reporting.
- File uploads.
- External integrations.

Each functional requirement should define relevant:

- Trigger.
- Actor.
- Preconditions.
- Expected behavior.
- Business rules.
- Inputs.
- Outputs.
- Validation.
- Exceptions.
- Authorization.

Detailed standards are defined in:

[docs/product-engineering-business-requirements/07-functional-requirements-and-business-rules.md](07-functional-requirements-and-business-rules.md)

## 11. Non-Functional Requirements

Non-functional requirements define required quality characteristics.

Examples include:

- Performance.
- Scalability.
- Availability.
- Reliability.
- Security.
- Privacy.
- Accessibility.
- Maintainability.
- Compatibility.
- Observability.

NFRs should be measurable where practical.

Detailed standards are defined in:

[docs/product-engineering-business-requirements/08-non-functional-requirements.md](08-non-functional-requirements.md)

Do not invent project-specific performance targets or availability commitments.

## 12. Requirements Prioritization

Requirements should be prioritized using a documented method.

Consider:

- Business value.
- User impact.
- Strategic alignment.
- Risk reduction.
- Compliance needs.
- Dependencies.
- Implementation effort.
- Technical feasibility.

A prioritization result is not an approval.

The detailed prioritization framework is defined in:

[docs/product-engineering-business-requirements/10-prioritization-and-product-roadmap.md](10-prioritization-and-product-roadmap.md)

## 13. Requirements Validation

Validation determines whether documented requirements correctly represent the intended business and user needs.

Validation methods may include:

- Stakeholder review.
- User review.
- Prototype evaluation.
- Process walkthroughs.
- Requirement inspections.
- Scenario analysis.
- Acceptance criteria review.

Verify that requirements are:

- Necessary.
- Correct.
- Complete enough for the intended stage.
- Consistent.
- Feasible.
- Verifiable.
- Traceable.

## 14. Requirements Approval

Requirements must be reviewed by appropriate stakeholders.

Approval records should include:

- Requirement baseline or version.
- Reviewer.
- Decision.
- Date.
- Comments.
- Open conditions.
- Approval reference.

A reviewer must have appropriate authority for the decision.

AI-generated requirements must not be treated as approved merely because they were generated successfully.

## 15. Requirements Traceability

Maintain traceability between:

- Business objectives.
- Stakeholder needs.
- User needs.
- Requirements.
- User stories.
- Architecture decisions.
- Implementation tasks.
- Test cases.
- Release records.

Example:

| Source | Requirement | Implementation | Verification |
|---|---|---|---|
| Business objective BO-001 | FR-001 | TASK-001 | TEST-001 |
| User need UR-002 | FR-002 | TASK-002 | TEST-002 |

These identifiers are illustrative.

### 15.1 Traceability Direction

Forward traceability verifies that approved requirements are implemented and tested.

Backward traceability verifies that implementation work has an approved requirement or justification.

Both directions should be considered for significant product capabilities.

## 16. Requirement Baselines

A requirement baseline is an approved reference version of requirements.

A baseline should contain:

- Baseline ID.
- Version.
- Scope.
- Included requirement IDs.
- Approval record.
- Effective date.
- Known exclusions.

Changes to an approved baseline must follow change control.

## 17. Requirements Change Management

Changes may originate from:

- New stakeholder needs.
- New research findings.
- Business strategy changes.
- Security findings.
- Regulatory changes.
- Technical discoveries.
- Defect investigations.
- Operational incidents.

Each significant change should include:

- Change request ID.
- Description.
- Reason.
- Source.
- Affected requirements.
- Business impact.
- Technical impact.
- Security impact.
- Testing impact.
- Delivery impact.
- Decision owner.
- Approval status.

Follow the governance process in:

[docs/product-engineering-business-requirements/14-change-control-traceability-and-governance.md](14-change-control-traceability-and-governance.md)

## 18. Requirements Status Model

Recommended statuses:

| Status | Meaning |
|---|---|
| Draft | Being prepared |
| Under Review | Awaiting review |
| Needs Clarification | Important details are missing |
| Approved | Authorized for the defined scope |
| Rejected | Not accepted |
| Deferred | Postponed |
| In Progress | Being implemented |
| Implemented | Implementation completed |
| Verified | Verification completed |
| Retired | No longer applicable |

Projects may adapt this model, but status meanings must remain explicit.

## 19. Requirements Quality Metrics

Possible metrics include:

- Requirement review completion.
- Requirements with identified sources.
- Requirements with acceptance criteria.
- Requirement change frequency.
- Requirement-related defects.
- Unresolved requirement conflicts.
- Traceability coverage.
- Requirement clarification delays.

Metrics must have defined calculation methods and data sources.

Avoid using raw requirement counts as a substitute for requirement quality.

## 20. AI-Assisted Requirements Engineering

AI may assist with:

- Organizing source requirements.
- Drafting requirement descriptions.
- Classifying requirements.
- Detecting ambiguity.
- Identifying duplicate requirements.
- Suggesting acceptance criteria.
- Finding conflicts.
- Preparing traceability suggestions.
- Identifying missing information.

AI must not:

- Invent stakeholder requirements.
- Change original business intent without disclosure.
- Assume approval.
- Fabricate regulatory obligations.
- Create unsupported technical commitments.
- Delete or retire requirements without authorization.
- Expose confidential source documents.

### 20.1 AI Output Requirements

AI-generated requirement analysis should identify:

- Source material.
- Generated requirement IDs.
- Assumptions.
- Missing information.
- Potential conflicts.
- Suggested priority.
- Human review status.

## 21. Requirements Quality Checklist

- [ ] Requirement source is identified.
- [ ] Requirement category is assigned.
- [ ] Requirement statement is clear.
- [ ] Requirement is necessary.
- [ ] Business justification is recorded.
- [ ] Dependencies are identified.
- [ ] Security and privacy implications are considered.
- [ ] Acceptance criteria or verification methods are defined.
- [ ] Requirement conflicts are resolved or documented.
- [ ] Requirement owner is assigned.
- [ ] Required approval is recorded.
- [ ] Traceability is established.
- [ ] Changes are controlled.

## 22. References

Related Stage 13 documents:

- [docs/product-engineering-business-requirements/03-business-context-and-stakeholder-analysis.md](03-business-context-and-stakeholder-analysis.md)
- [docs/product-engineering-business-requirements/05-personas-journeys-and-workflows.md](05-personas-journeys-and-workflows.md)
- [docs/product-engineering-business-requirements/07-functional-requirements-and-business-rules.md](07-functional-requirements-and-business-rules.md)
- [docs/product-engineering-business-requirements/08-non-functional-requirements.md](08-non-functional-requirements.md)
- [docs/product-engineering-business-requirements/09-user-stories-and-acceptance-criteria.md](09-user-stories-and-acceptance-criteria.md)
- [docs/product-engineering-business-requirements/10-prioritization-and-product-roadmap.md](10-prioritization-and-product-roadmap.md)
- [docs/product-engineering-business-requirements/14-change-control-traceability-and-governance.md](14-change-control-traceability-and-governance.md)

Related engineering standards:

- Stage 6 — Engineering Governance, Risk & Compliance.
- Stage 9: Testing and Quality Assurance.
- Stage 10 — AI Security & Threat Modeling.
- Stage 12: Architecture and System Design.

---

**Document ID:** ST13-PE-006  
**Stage:** 13 — Product Engineering & Business Requirements  
**Category:** Requirements Engineering  
**Status:** Standard  
**Version:** 1.0  
**Review Requirement:** Human Review

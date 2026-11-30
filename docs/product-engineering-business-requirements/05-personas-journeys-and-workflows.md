
# 05. Personas, Journeys, and Workflows

## 1. Purpose

This document defines standards for identifying user groups, developing personas, mapping user journeys, and documenting business workflows.

The objective is to translate user research and business context into understandable models that support product requirements, interaction design, architecture, and implementation.

## 2. Scope

This standard applies to:

- Customer-facing applications.
- SaaS platforms.
- CRM systems.
- Enterprise software.
- Administrative portals.
- Public websites.
- Mobile applications.
- Internal business systems.
- Workflow automation platforms.

## 3. Core Concepts

### 3.1 User Segment

A user segment is a group of users sharing relevant characteristics, responsibilities, or needs.

### 3.2 Persona

A persona is a research-informed representation of a relevant user segment.

### 3.3 User Journey

A user journey describes the experience a user has while trying to achieve a particular goal.

### 3.4 Workflow

A workflow describes the sequence of activities, decisions, and interactions required to complete a business or user process.

These concepts are related but must not be treated as interchangeable.

## 4. User Segmentation

Identify user groups based on relevant differences.

Possible segmentation dimensions:

- User role.
- Business responsibility.
- Goals.
- Product usage.
- Experience level.
- Workflow participation.
- Access requirements.
- Technical capabilities.
- Operational context.
- Accessibility needs.

Avoid unnecessary segmentation that does not influence product decisions.

## 5. Persona Development

### 5.1 Persona Principles

Personas should be based on:

- User research.
- Stakeholder evidence.
- Existing workflow information.
- Product usage data.
- Clearly documented assumptions.

Do not create fictional personas and present them as actual research findings.

### 5.2 Persona Structure

Each persona should contain:

- Persona ID.
- Persona name or role label.
- User segment.
- Responsibilities.
- Goals.
- Primary tasks.
- Needs.
- Pain points.
- Current tools.
- Constraints.
- Technical capabilities.
- Accessibility considerations.
- Research evidence.
- Assumptions.
- Validation status.

Personal details that do not contribute to product decisions should be excluded.

### 5.3 Provisional Personas

When research is insufficient, personas may be created as provisional hypotheses.

Clearly label:

- Hypothesis-based.
- Not yet validated.
- Research required.

### 5.4 Persona Quality

A useful persona must:

- Represent a meaningful user group.
- Reflect relevant needs.
- Be supported by evidence or labeled assumptions.
- Connect to product decisions.
- Avoid stereotypes.
- Remain reviewable as new evidence emerges.

## 6. User Goals and Tasks

For each relevant user segment, identify:

- Main goals.
- Supporting goals.
- Important tasks.
- Task frequency.
- Required information.
- Expected results.
- Failure scenarios.
- Dependencies.
- Constraints.

A user goal describes the outcome the user wants to achieve, not simply a screen or feature they want to access.

Example:

Goal:
Track customer enquiries and identify which requests need follow-up.

Possible tasks:

1. Open the enquiry list.
2. Search for a customer.
3. Review enquiry details.
4. Assign responsibility.
5. Update the enquiry status.
6. Schedule follow-up.

## 7. User Journey Mapping

A user journey maps the experience of achieving a particular goal.

### 7.1 Journey Stages

A journey may include:

1. Awareness.
2. Entry.
3. Onboarding.
4. Task initiation.
5. Task execution.
6. Completion.
7. Follow-up.
8. Support or recovery.

Not every product journey needs every stage.

### 7.2 Journey Map Structure

Each journey should contain:

| Field | Description |
|---|---|
| Journey ID | Unique identifier |
| Persona or segment | Relevant user |
| User goal | Intended outcome |
| Entry point | How the journey starts |
| Journey stage | Current stage |
| User action | What the user does |
| System response | How the product responds |
| User expectation | Expected experience |
| Pain point | Observed difficulty |
| Opportunity | Potential improvement |
| Evidence | Supporting research |
| Priority | Relative importance |

### 7.3 Emotional Experience

Where relevant, document user frustration, confusion, confidence, or satisfaction.

Emotional observations must be supported by research or clearly labeled as interpretation.

## 8. Current-State Journey

A current-state journey describes how users complete a task today.

Document:

- Entry point.
- Current tools.
- User actions.
- Manual activities.
- Decisions.
- Waiting periods.
- Errors.
- Workarounds.
- Final outcome.

The purpose is to understand actual behavior before proposing changes.

## 9. Future-State Journey

A future-state journey describes the intended experience after product improvements.

It should identify:

- New user actions.
- Changed system behavior.
- Removed manual activities.
- New automation.
- Required permissions.
- Data dependencies.
- Error handling.
- Recovery options.
- Expected user outcomes.

Future-state journeys must remain consistent with approved requirements and technical feasibility.

## 10. Workflow Analysis

A workflow describes how activities move between users, systems, and decision points.

### 10.1 Workflow Components

A workflow should identify:

- Trigger.
- Initial state.
- Actors.
- Activities.
- Decisions.
- Inputs.
- Outputs.
- Business rules.
- Data transitions.
- Exceptions.
- Completion conditions.

### 10.2 Workflow Models

Suitable modeling approaches include:

- Flowcharts.
- Swimlane diagrams.
- BPMN.
- State transition diagrams.
- Sequence diagrams.

Use the modeling technique appropriate to the complexity of the workflow.

### 10.3 Workflow Ownership

Each significant business workflow should identify:

- Business owner.
- Operational owner.
- Participating roles.
- System dependencies.
- Approval authority.

## 11. Workflow States and Transitions

Workflows involving records or business entities often require explicit states.

Example: Customer enquiry lifecycle.

Illustrative states:

- New.
- Assigned.
- In Progress.
- Waiting for Customer.
- Resolved.
- Closed.

For each state transition, define:

- Source state.
- Target state.
- Trigger.
- Authorized actor.
- Preconditions.
- Business rules.
- Side effects.
- Validation.
- Failure behavior.

Do not assume that every state transition is available to every user.

## 12. Edge Cases and Exceptions

Workflow analysis must consider:

- Missing information.
- Invalid input.
- Duplicate records.
- Unauthorized access.
- Network interruption.
- External service failure.
- Conflicting updates.
- User cancellation.
- Expired sessions.
- Failed approvals.
- Repeated submissions.
- Recovery requirements.

Document the expected behavior for important exceptions.

## 13. Accessibility and Inclusive Design

User models and journeys should consider:

- Keyboard navigation.
- Screen reader compatibility.
- Visual contrast.
- Readable content.
- Clear error messages.
- Responsive layouts.
- Alternative interaction methods.
- Cognitive accessibility.
- Relevant assistive technologies.

Accessibility requirements should be defined using applicable standards and project obligations.

## 14. Mapping Journeys to Requirements

Every important journey should connect to relevant product requirements.

Example:

| Journey Step | User Need | Requirement Reference |
|---|---|---|
| Find an enquiry | Search existing enquiries | FR-001 |
| Review enquiry | View enquiry details | FR-002 |
| Assign responsibility | Assign an authorized user | FR-003 |
| Update status | Change status according to rules | FR-004 |
| Schedule follow-up | Record follow-up activity | FR-005 |

The identifiers above are illustrative.

Maintain actual traceability using project-approved identifiers.

## 15. UX and Engineering Collaboration

Product, UX, business analysis, and engineering teams should review journey models together.

Review:

- User goals.
- Interaction complexity.
- Business rules.
- Navigation.
- Data requirements.
- Authorization.
- Validation.
- Error handling.
- Accessibility.
- Technical feasibility.

UX designs must not introduce unapproved business behavior.

Engineering implementation must not silently change approved user workflows.

## 16. AI-Assisted Persona and Journey Development

AI may assist with:

- Organizing research evidence.
- Drafting provisional personas.
- Identifying user goals.
- Preparing journey maps.
- Identifying workflow gaps.
- Suggesting edge cases.
- Creating workflow descriptions.
- Mapping supplied requirements to journey steps.

AI must not:

- Invent actual user research.
- Fabricate participant quotations.
- Present fictional personas as validated.
- Claim observed user behavior without evidence.
- Invent business approval.
- Expose confidential research information.

AI-generated models must identify their evidence sources and assumptions.

## 17. Quality Checklist

- [ ] Relevant user segments are identified.
- [ ] Persona evidence is documented.
- [ ] Provisional personas are labeled.
- [ ] User goals are clear.
- [ ] Important tasks are identified.
- [ ] Current-state journeys are documented where needed.
- [ ] Future-state journeys are reviewed.
- [ ] Workflow triggers and states are defined.
- [ ] Business rules are identified.
- [ ] Exceptions are considered.
- [ ] Access and authorization are considered.
- [ ] Accessibility is evaluated.
- [ ] Journeys are connected to requirements.
- [ ] UX and engineering reviews are completed.

## 18. References

Related Stage 13 documents:

- [docs/product-engineering-business-requirements/02-product-discovery-and-problem-validation.md](02-product-discovery-and-problem-validation.md)
- [docs/product-engineering-business-requirements/03-business-context-and-stakeholder-analysis.md](03-business-context-and-stakeholder-analysis.md)
- [docs/product-engineering-business-requirements/04-user-research-and-evidence-quality.md](04-user-research-and-evidence-quality.md)
- [docs/product-engineering-business-requirements/06-requirements-engineering.md](06-requirements-engineering.md)
- [docs/product-engineering-business-requirements/07-functional-requirements-and-business-rules.md](07-functional-requirements-and-business-rules.md)
- [docs/product-engineering-business-requirements/09-user-stories-and-acceptance-criteria.md](09-user-stories-and-acceptance-criteria.md)

---

**Document ID:** ST13-PE-005  
**Stage:** 13 — Product Engineering & Business Requirements  
**Category:** User Experience and Workflow Engineering  
**Status:** Standard  
**Version:** 1.0  
**Review Requirement:** Human Review


# 09. User Stories and Acceptance Criteria Standard

**Document ID:** ST13-PE-009  
**Stage:** 13 — Product Engineering & Business Requirements  
**Status:** Standard  
**Version:** 1.0

## 1. Purpose

This standard defines how product requirements are converted into understandable, testable, and traceable user stories.

User stories communicate a user need and its expected value. Acceptance criteria define the conditions that demonstrate successful implementation.

## 2. User story format

Use the standard format:

> As a [user role], I want [capability], so that [business or user outcome].

Example:

> As a journal editor, I want to review submitted manuscripts, so that I can make informed editorial decisions.

A user story must describe a meaningful user need rather than simply documenting a technical task.

## 3. Story hierarchy

Use an appropriate hierarchy:

1. Initiative — broad strategic objective.
2. Epic — large product capability.
3. Feature — related functionality.
4. User story — independently understandable user need.
5. Task — implementation activity.

The hierarchy may vary depending on the project management framework.

Do not create unnecessary levels for small projects.

## 4. INVEST quality principles

Evaluate stories using INVEST.

### Independent

A story should minimize unnecessary dependencies on other stories.

### Negotiable

A story should describe the desired outcome without prematurely prescribing every implementation detail.

### Valuable

A story should provide identifiable user or business value.

### Estimable

The team should have enough information to estimate complexity.

### Small

A story should be small enough to plan, implement, and verify within the team's delivery process.

### Testable

The story must have observable acceptance conditions.

## 5. Story quality checklist

A well-written story should:

- Identify the intended user.
- Describe one meaningful capability.
- Explain the expected outcome.
- Avoid ambiguous language.
- Avoid unnecessary implementation assumptions.
- Include relevant business rules.
- Identify important dependencies.
- Have acceptance criteria.
- Be traceable to its originating requirement.

## 6. Story splitting

Split oversized stories into smaller, valuable capabilities.

Possible splitting approaches:

- By user workflow.
- By business rule.
- By user role.
- By data type.
- By happy path and exceptional path.
- By integration.
- By reporting capability.
- By risk or complexity.

Avoid splitting only by technical layer.

For example, avoid creating unrelated stories called:

- Create frontend.
- Create backend.
- Create database.

Prefer user-visible capabilities when they provide meaningful independent value.

Technical tasks may still be created beneath a user story.

## 7. Acceptance criteria

Acceptance criteria define the conditions that must be satisfied before a story can be accepted.

They should be:

- Specific.
- Observable.
- Unambiguous.
- Testable.
- Consistent with approved business rules.
- Relevant to the intended user outcome.

## 8. Given / When / Then format

Use the following structure:

- Given — initial context.
- When — action or event.
- Then — expected result.

Example:

**Scenario: Successful login**

Given a registered user has an active account,

When the user submits valid login credentials,

Then the system authenticates the user and provides access according to the user's permissions.

**Scenario: Invalid credentials**

Given a user is on the login page,

When the user submits invalid credentials,

Then the system rejects the authentication attempt and displays an appropriate error without exposing sensitive authentication details.

## 9. Required scenario coverage

Consider the following categories.

### 9.1 Positive scenarios

- Valid inputs.
- Successful operations.
- Expected workflow completion.
- Authorized user behavior.

### 9.2 Negative scenarios

- Invalid inputs.
- Missing required values.
- Unauthorized access.
- Invalid state transitions.
- Failed external dependencies.

### 9.3 Boundary and edge cases

- Minimum and maximum values.
- Empty results.
- Duplicate submissions.
- Large data volumes.
- Concurrent operations.
- Expired sessions.
- Time zone boundaries.
- Interrupted operations.

### 9.4 Authorization scenarios

Verify that:

- Authorized roles can perform permitted actions.
- Unauthorized roles cannot perform restricted actions.
- Users cannot access another tenant's data without authorization.
- Privileged operations are appropriately controlled.
- Access restrictions apply to APIs as well as user interfaces.

### 9.5 Accessibility scenarios

Where relevant, include:

- Keyboard interaction.
- Accessible labels.
- Focus behavior.
- Screen-reader information.
- Validation error communication.
- Responsive interaction.

## 10. Business rules in stories

Do not hide important business rules inside informal descriptions.

Reference the corresponding approved business rule.

Example:

> The refund amount must not exceed the eligible refundable amount.

The authoritative rule should be maintained in the business rules catalogue.

## 11. Definition of Ready (DoR)

A story may be considered ready for planning when:

- [ ] User role is identified.
- [ ] User need is understandable.
- [ ] Business value is explained.
- [ ] Acceptance criteria are available.
- [ ] Important business rules are referenced.
- [ ] Dependencies are identified.
- [ ] Major risks are understood.
- [ ] Required designs or references are available.
- [ ] The team can reasonably estimate the work.
- [ ] Authorized product stakeholders have reviewed the requirement.

The team may adapt this checklist, but must document its agreed criteria.

## 12. Definition of Done (DoD)

A story is done only when applicable completion requirements are satisfied.

Typical checks:

- [ ] Implementation is complete.
- [ ] Code review is complete.
- [ ] Relevant automated tests pass.
- [ ] Acceptance criteria are verified.
- [ ] Security requirements are addressed.
- [ ] Accessibility requirements are evaluated.
- [ ] Documentation is updated.
- [ ] No unresolved critical defects remain.
- [ ] Deployment requirements are satisfied.
- [ ] Verification evidence is recorded.
- [ ] Authorized acceptance is obtained where required.

Do not treat code completion as equivalent to product acceptance.

## 13. Story mapping

Story mapping helps organize user activities and workflows.

Recommended steps:

1. Identify the target user.
2. Map the user's main activities.
3. Identify steps within each activity.
4. Identify supporting capabilities.
5. Arrange capabilities by user value.
6. Identify the initial release scope.
7. Record later capabilities and dependencies.

Story maps should reflect actual workflows and validated user needs.

## 14. Traceability

Maintain links between:

- Business objectives.
- Stakeholder needs.
- Requirements.
- User stories.
- Acceptance criteria.
- Design decisions.
- Development tasks.
- Test cases.
- Defects.
- Release records.

Use stable identifiers where possible.

Example:

`BR-001 → FR-004 → US-012 → AC-012-01 → TC-045`

This is an illustrative identifier chain.

## 15. Refinement and review

During refinement:

- Clarify the user need.
- Confirm business value.
- Review acceptance criteria.
- Identify dependencies.
- Discuss edge cases.
- Identify security and privacy concerns.
- Assess technical uncertainty.
- Split oversized stories.
- Record unresolved questions.

Unresolved critical questions must not be silently converted into assumptions.

## 16. Common mistakes

Avoid:

- Stories written only from a developer's perspective.
- Acceptance criteria that simply repeat the story.
- Stories containing multiple unrelated outcomes.
- Vague words such as "fast" or "easy."
- Unapproved business rules.
- Missing negative scenarios.
- UI descriptions without user value.
- Technical implementation decisions disguised as user requirements.
- Stories marked complete without verification.

## 17. AI-assisted story creation

AI may:

- Convert approved requirements into draft stories.
- Suggest acceptance scenarios.
- Identify missing edge cases.
- Improve clarity.
- Suggest story splitting.
- Generate draft test scenarios.

AI must not:

- Invent user needs.
- Create unapproved business rules.
- Mark stories approved.
- Claim acceptance tests passed without evidence.
- Replace product owner review.

## 18. Required story record

Each story should contain:

- Story ID.
- Epic or feature reference.
- User role.
- Story statement.
- Business value.
- Priority.
- Acceptance criteria.
- Business rule references.
- Dependencies.
- Risks.
- Estimate.
- Status.
- Verification references.
- Approval details.

## 19. Related standards

- [docs/product-engineering-business-requirements/06-requirements-engineering.md](06-requirements-engineering.md)
- [docs/product-engineering-business-requirements/07-functional-requirements-and-business-rules.md](07-functional-requirements-and-business-rules.md)
- [docs/product-engineering-business-requirements/08-non-functional-requirements.md](08-non-functional-requirements.md)
- Stage 9 — Testing and Quality Assurance.
- Stage 12 — Architecture and System Design.

## 20. Completion criteria

- [ ] Stories represent validated user needs.
- [ ] Stories follow appropriate quality principles.
- [ ] Acceptance criteria are testable.
- [ ] Negative and edge cases are considered.
- [ ] Business rules are traceable.
- [ ] DoR and DoD are agreed.
- [ ] Verification evidence is linked.


# 11. MVP Definition and Scope Management

**Document ID:** ST13-PE-011  
**Stage:** 13 — Product Engineering & Business Requirements  
**Status:** Standard  
**Version:** 1.0

## 1. Purpose

This standard defines how teams establish a Minimum Viable Product (MVP), manage delivery scope, control scope changes, and validate product assumptions.

An MVP is the smallest product or product capability that enables meaningful learning or delivers a defined initial value to an intended user segment.

An MVP is not permission to release an unsafe, unreliable, or unusable product.

## 2. Product validation concepts

Distinguish the following concepts.

### Prototype

A representation used to explore an idea, workflow, or design.

It may not be production-ready.

### MVP

A minimum product capability that can test a meaningful hypothesis or deliver an initial agreed value.

### Pilot

A controlled deployment to a limited group or operating environment.

### Beta

A pre-release version made available to selected or broader users for evaluation and feedback.

### Production release

A product release approved for its intended operational use, with appropriate quality, security, support, and operational readiness.

These terms should be defined consistently within each organization.

## 3. MVP principles

An MVP should:

- Address a real user problem.
- Target a defined user segment.
- Test an explicit hypothesis.
- Deliver a coherent workflow.
- Provide measurable learning.
- Include necessary safety and security controls.
- Have defined success criteria.
- Have an identified owner.
- Be supported by an appropriate release and rollback plan.

## 4. Define the MVP hypothesis

Use this structure:

> We believe [target user] experiences [problem]. If we provide [capability], then [expected outcome] will improve, measured by [defined metric].

Document:

- Target user.
- Problem statement.
- Existing alternatives.
- Proposed value.
- Main assumptions.
- Evidence supporting the hypothesis.
- Evidence still required.
- Expected outcome.
- Measurement method.
- Validation period.

Do not treat an untested assumption as a validated fact.

## 5. Define the target segment

Identify:

- User roles.
- Organization types.
- Geographic scope, if relevant.
- Operating context.
- Technical environment.
- User needs.
- Constraints.
- Excluded segments.

A broad target such as "all businesses" is usually insufficient for a focused MVP.

## 6. Define the minimum workflow

Map the smallest coherent workflow that can deliver the intended value.

For example, a CRM MVP might include:

1. User authentication.
2. Lead creation.
3. Lead assignment.
4. Lead status updates.
5. Basic follow-up tracking.
6. Relevant reporting.

This example is illustrative. The actual scope must come from validated customer and business needs.

## 7. MVP scope baseline

Document the following sections.

### In scope

Capabilities included in the MVP.

### Out of scope

Capabilities explicitly excluded from the MVP.

### Assumptions

Statements accepted temporarily for planning or validation.

### Constraints

Technical, commercial, legal, operational, or organizational limitations.

### Dependencies

Required services, teams, vendors, systems, or decisions.

### Risks

Potential events that could affect delivery or product outcomes.

## 8. Scope selection criteria

Evaluate each candidate capability using:

- User value.
- Hypothesis relevance.
- Business importance.
- Risk reduction.
- Legal and contractual necessity.
- Security and privacy impact.
- Implementation effort.
- Dependencies.
- Operational cost.
- Verification complexity.

A feature should not be included merely because it is easy to build.

## 9. Non-negotiable quality boundaries

Do not remove essential controls to reduce MVP scope.

Examples include:

- Authentication where required.
- Authorization.
- Tenant isolation.
- Secure data handling.
- Required privacy controls.
- Data integrity.
- Essential validation.
- Backup and recovery appropriate to the risk.
- Critical accessibility needs.
- Operational monitoring.
- Required audit trails.
- Legal and contractual obligations.

The minimum feature set may be small. The minimum acceptable safety and quality standard must still be met.

## 10. Scope change control

A scope change occurs when an approved requirement, capability, constraint, or delivery boundary is modified.

Every significant change should record:

- Change ID.
- Requester.
- Description.
- Business reason.
- Affected requirement IDs.
- User impact.
- Technical impact.
- Security and privacy impact.
- Cost and schedule impact.
- Dependency impact.
- Recommendation.
- Approval status.
- Decision owner.

## 11. Scope creep prevention

Control scope creep through:

- Approved scope baselines.
- Clear acceptance criteria.
- Change requests.
- Regular refinement.
- Explicit out-of-scope documentation.
- Stakeholder communication.
- Traceable decisions.
- Release boundaries.

Do not silently add features to an approved MVP.

## 12. Vertical slice delivery

Prefer coherent vertical slices where practical.

A vertical slice delivers a usable capability across the necessary layers, such as:

- User interface.
- Application logic.
- Data persistence.
- API behavior.
- Security controls.
- Tests.
- Operational visibility.

Avoid completing many disconnected technical layers without validating an end-to-end user workflow.

## 13. Experiment design

For every MVP experiment, define:

- Hypothesis.
- Target population.
- Experiment method.
- Exposure conditions.
- Primary outcome metric.
- Guardrail metrics.
- Observation period.
- Data collection method.
- Privacy constraints.
- Success criteria.
- Failure criteria.
- Decision owner.

Do not interpret correlation as causation without suitable evidence.

## 14. Rollout and rollback

Before deployment, define:

- Release strategy.
- Target users.
- Feature flags, where appropriate.
- Monitoring.
- Support ownership.
- Incident response.
- Rollback conditions.
- Data migration considerations.
- Communication plan.

Coordinate with Stage 11 release engineering.

## 15. MVP exit criteria

Define what happens after validation.

Possible outcomes:

- Continue development.
- Expand to another user segment.
- Improve the existing workflow.
- Run another experiment.
- Change the product hypothesis.
- Pause development.
- Stop the initiative.

The decision must be based on documented evidence and authorized review.

## 16. AI-assisted MVP planning

AI may:

- Suggest scope boundaries.
- Identify assumptions.
- Propose experiment structures.
- Compare candidate capabilities.
- Highlight dependencies.
- Draft change-impact assessments.

AI must not:

- Invent customer validation.
- Claim market demand without evidence.
- Remove mandatory controls.
- Approve scope changes.
- Declare an MVP successful without measured results.
- Commit business resources.

## 17. Related standards

- [docs/product-engineering-business-requirements/02-product-discovery-and-problem-validation.md](02-product-discovery-and-problem-validation.md)
- [docs/product-engineering-business-requirements/06-requirements-engineering.md](06-requirements-engineering.md)
- [docs/product-engineering-business-requirements/10-prioritization-and-product-roadmap.md](10-prioritization-and-product-roadmap.md)
- [docs/product-engineering-business-requirements/12-product-metrics-and-outcome-measurement.md](12-product-metrics-and-outcome-measurement.md)
- [docs/product-engineering-business-requirements/13-product-release-and-launch-readiness.md](13-product-release-and-launch-readiness.md)
- Stage 11 — Release Engineering.
- Stage 12 — Architecture and System Design.

## 18. Completion criteria

- [ ] MVP hypothesis is documented.
- [ ] Target segment is identified.
- [ ] Core workflow is defined.
- [ ] In-scope and out-of-scope capabilities are recorded.
- [ ] Mandatory quality controls are preserved.
- [ ] Dependencies and risks are documented.
- [ ] Change control is established.
- [ ] Success metrics are defined.
- [ ] Rollout and rollback are planned.
- [ ] Exit criteria have an owner.


# 07. Functional Requirements and Business Rules

## 1. Purpose

This document establishes standards for defining functional requirements, business rules, use cases, system behavior, data interactions, and exception handling.

The objective is to ensure that product functionality is documented precisely enough for design, implementation, testing, and acceptance.

## 2. Scope

This standard applies to:

- User-facing features.
- Administrative functionality.
- Authentication and authorization.
- CRUD operations.
- Business workflows.
- Approval systems.
- Reporting.
- Notifications.
- Data processing.
- File management.
- API functionality.
- Third-party integrations.
- Automation.

## 3. Functional Requirement Principles

Functional requirements must describe observable system behavior.

They should:

- Identify the expected behavior.
- Identify relevant actors.
- Define applicable conditions.
- Specify business rules.
- Identify important inputs and outputs.
- Address validation.
- Describe relevant error handling.
- Define authorization expectations.
- Be verifiable.

Requirements should describe what the system must do without unnecessarily prescribing implementation details.

## 4. Functional Requirement Structure

Each functional requirement should contain:

| Field | Description |
|---|---|
| Requirement ID | Unique identifier |
| Title | Short requirement name |
| Description | Required system behavior |
| Actor | User, role, or system |
| Trigger | Event that initiates behavior |
| Preconditions | Conditions that must be satisfied |
| Inputs | Data supplied to the system |
| Processing rules | Required business behavior |
| Outputs | Expected result |
| Postconditions | Resulting system state |
| Validation | Input and business validation |
| Exceptions | Failure and alternate behavior |
| Authorization | Applicable permissions |
| Priority | Approved relative importance |
| Source | Requirement origin |
| Verification | How behavior will be tested |
| Owner | Responsible requirement owner |

## 5. Requirement Writing Examples

### 5.1 Authentication

Weak:

Users should log in securely.

Improved:

The system shall authenticate users using the approved authentication mechanism and reject authentication attempts that do not satisfy the configured validation rules.

Additional requirements must define:

- Supported authentication methods.
- Account states.
- Password or credential policy.
- Session handling.
- Multi-factor authentication requirements where applicable.
- Login failure behavior.
- Rate limiting.
- Account recovery.

Do not assume one authentication policy applies to every project.

### 5.2 Record Creation

Weak:

Users can add customers.

Improved:

An authorized user shall be able to create a customer record by supplying the required customer information and satisfying the configured validation rules.

Additional requirements should define:

- Required fields.
- Optional fields.
- Data formats.
- Duplicate detection.
- Authorization.
- Audit logging.
- Error handling.

### 5.3 Search

Weak:

The application should have fast search.

Improved:

The system shall allow an authorized user to search customer records using the configured searchable fields.

Additional requirements should define:

- Searchable fields.
- Exact or partial matching.
- Case sensitivity.
- Filters.
- Sorting.
- Pagination.
- Access restrictions.
- Expected performance targets.

## 6. Actor Identification

An actor is a user, external system, or internal process that interacts with the product.

Potential actors include:

- Guest user.
- Registered user.
- Administrator.
- Super administrator.
- Manager.
- Approver.
- Support operator.
- Background worker.
- External API client.
- Payment provider.
- Notification service.

Each actor should have an explicitly defined responsibility and permission boundary.

Do not assume that similar job titles automatically require identical permissions.

## 7. Use Case Definition

A use case describes how an actor interacts with the system to achieve a goal.

Each significant use case should define:

- Use case ID.
- Use case name.
- Primary actor.
- Supporting actors.
- Goal.
- Trigger.
- Preconditions.
- Main success flow.
- Alternative flows.
- Exception flows.
- Postconditions.
- Related requirements.
- Acceptance criteria.

### 7.1 Example Use Case

**Use Case:** Create Customer Record

**Primary actor:** Authorized administrator.

**Goal:** Create a new customer record.

**Trigger:** Administrator selects the create customer action.

**Preconditions:**

- User is authenticated.
- User has the required permission.

**Main flow:**

1. User opens the customer creation form.
2. System displays the required fields.
3. User enters customer information.
4. User submits the form.
5. System validates the supplied data.
6. System checks applicable duplicate rules.
7. System creates the record.
8. System confirms successful creation.

**Alternative flow:**

If optional information is omitted, the system continues when the applicable business rules allow it.

**Exception flow:**

If required information is invalid, the system displays appropriate validation errors and does not create the record.

**Postcondition:**

A valid customer record exists and the authorized operation is recorded according to the audit requirements.

This example is illustrative. Actual fields and business rules must be approved for the project.

## 8. Business Rules

Business rules define conditions, restrictions, calculations, and decisions that govern business operations.

Examples:

- A customer account must have a unique approved identifier.
- Only authorized roles may approve a refund.
- An invoice cannot be finalized without required line-item information.
- A workflow cannot move to a restricted state without the required approval.

These are examples, not universal business policies.

### 8.1 Business Rule Categories

**Validation rules**

Define whether information is acceptable.

**Authorization rules**

Define who may perform an action.

**Calculation rules**

Define how business values are calculated.

**Workflow rules**

Define valid process transitions.

**Eligibility rules**

Define whether a user or record qualifies for an operation.

**Compliance rules**

Define applicable legal or organizational constraints.

**Data integrity rules**

Protect consistency and correctness of records.

## 9. Business Rule Documentation

Each business rule should contain:

- Rule ID.
- Rule name.
- Description.
- Business justification.
- Rule category.
- Applicable entity or workflow.
- Conditions.
- Expected result.
- Exception behavior.
- Source.
- Owner.
- Effective date where applicable.
- Approval reference.
- Related requirements.
- Verification method.

### 9.1 Rule Example

**Rule ID:** BR-001

**Name:** Unique Customer Reference

**Description:** A customer reference must be unique within the defined business scope.

**Condition:** A proposed reference matches an existing active reference within the applicable scope.

**Expected behavior:** The system rejects the conflicting reference and provides an appropriate validation message.

**Owner:** Assigned business rule owner.

**Note:** The actual uniqueness scope and handling of archived records must be explicitly defined by the project.

## 10. Business Rule Evaluation

Rules should be evaluated for:

- Clarity.
- Consistency.
- Completeness.
- Applicability.
- Ownership.
- Conflicts.
- Exception handling.
- Testability.

When rules conflict, the authorized business owner must resolve the conflict.

Engineering teams must not silently invent business policy to fill gaps.

## 11. Workflow Requirements

Functional workflows must define:

- Workflow start conditions.
- Participants.
- Activities.
- Decision points.
- State transitions.
- Approval requirements.
- Notifications.
- Completion conditions.
- Failure behavior.
- Cancellation behavior.
- Recovery behavior.

### 11.1 State Transition Requirements

For workflows with states, define allowed transitions explicitly.

Example:

| Current State | Action | Next State | Permission |
|---|---|---|---|
| New | Assign | Assigned | Authorized operator |
| Assigned | Start work | In Progress | Assigned user |
| In Progress | Request information | Waiting | Authorized operator |
| In Progress | Complete | Resolved | Authorized operator |
| Resolved | Close | Closed | Authorized user |

This is an illustrative workflow. Actual state names and permissions must be approved.

### 11.2 Invalid Transitions

The system must reject unauthorized or invalid state transitions.

The response should:

- Preserve data integrity.
- Avoid unintended side effects.
- Provide an appropriate error.
- Record relevant audit information where required.

## 12. Data Requirements

Functional requirements must identify relevant data behavior.

Consider:

- Data entities.
- Required attributes.
- Data types.
- Validation rules.
- Relationships.
- Uniqueness.
- Ownership.
- Retention.
- Access permissions.
- Audit requirements.
- Deletion behavior.

Detailed physical data architecture must align with Stage 12.

Security and privacy controls must align with Stages 6 and 10.

## 13. API and Integration Requirements

API requirements should define:

- API consumer.
- Provider.
- Purpose.
- Endpoint or operation where known.
- Request structure.
- Response structure.
- Authentication.
- Authorization.
- Validation.
- Error behavior.
- Timeout expectations.
- Retry behavior.
- Idempotency requirements.
- Rate limits where applicable.
- Versioning.
- Data protection.
- Monitoring expectations.

Do not invent third-party API capabilities or contractual service limits.

Integration architecture should follow Stage 12.

## 14. Notification Requirements

Notification functionality should define:

- Trigger event.
- Recipient.
- Channel.
- Message purpose.
- Message content requirements.
- Delivery conditions.
- Retry behavior.
- Failure handling.
- User preferences.
- Privacy restrictions.

Possible channels include:

- Email.
- SMS.
- In-app notifications.
- Push notifications.
- Approved messaging integrations.

Do not assume that a notification is delivered merely because a sending request was accepted.

## 15. Reporting Requirements

Reporting requirements should define:

- Report purpose.
- Intended audience.
- Data sources.
- Filters.
- Grouping.
- Sorting.
- Calculation rules.
- Date boundaries.
- Export formats.
- Access permissions.
- Refresh frequency.
- Data accuracy expectations.

Sensitive information must be protected according to the applicable access and privacy requirements.

## 16. File and Document Management Requirements

Where file management is included, define:

- Allowed file types.
- File size limits.
- Upload authorization.
- File validation.
- Malware scanning requirements.
- Storage rules.
- Access control.
- Download authorization.
- Retention.
- Deletion.
- Audit logging.

Do not trust file extensions or client-provided MIME types as the sole validation mechanism.

Actual limits and scanning controls must be established by the security and architecture owners.

## 17. Validation and Error Handling

Each important operation should define:

- Required-field validation.
- Format validation.
- Range validation.
- Business-rule validation.
- Permission validation.
- Duplicate detection.
- External dependency validation.

Error responses should:

- Explain the problem appropriately.
- Avoid exposing secrets or internal implementation details.
- Provide actionable guidance where possible.
- Preserve system consistency.
- Follow approved API and UI error standards.

## 18. Authorization Requirements

Functional requirements must specify who may perform sensitive actions.

Consider:

- Authentication.
- Role-based permissions.
- Resource ownership.
- Record-level restrictions.
- Administrative privileges.
- Separation of duties.
- Approval authority.
- Tenant boundaries where applicable.

Authorization must be enforced server-side.

Hiding a user interface control is not sufficient authorization.

## 19. Audit and Activity Requirements

Important business operations may require audit records.

Define:

- Event.
- Actor.
- Target entity.
- Timestamp.
- Action.
- Result.
- Relevant context.
- Retention.
- Access permissions.

Avoid recording passwords, authentication tokens, or unnecessary sensitive personal data.

Audit requirements must align with organizational security and privacy policies.

## 20. Functional Requirement Verification

Functional requirements should be verifiable through appropriate methods.

Examples:

- Unit testing.
- Integration testing.
- API testing.
- UI testing.
- Workflow testing.
- Authorization testing.
- User acceptance testing.

Each important requirement should connect to one or more verification cases.

A requirement must not be marked verified merely because its implementation code exists.

## 21. AI-Assisted Functional Analysis

AI may assist with:

- Identifying functional requirements from supplied documents.
- Drafting use cases.
- Extracting business rules.
- Suggesting workflow states.
- Identifying missing validation.
- Suggesting exception scenarios.
- Preparing API requirement drafts.
- Identifying authorization questions.
- Generating requirement test scenarios.

AI must not:

- Invent approved business policies.
- Assume user permissions.
- Create unapproved financial calculations.
- Fabricate external API specifications.
- Claim untested behavior works.
- Modify approved requirements without authorization.
- Expose confidential information.

Generated requirements must be reviewed by appropriate product, business, and engineering owners.

## 22. Quality Checklist

- [ ] Actors are identified.
- [ ] Functional behavior is clear.
- [ ] Triggers and preconditions are defined.
- [ ] Inputs and outputs are identified.
- [ ] Business rules are documented.
- [ ] Validation rules are defined.
- [ ] Exceptions are considered.
- [ ] Authorization is defined.
- [ ] Workflow states and transitions are documented.
- [ ] Data requirements are identified.
- [ ] Integration behavior is specified.
- [ ] Audit requirements are considered.
- [ ] Error behavior is documented.
- [ ] Verification methods are defined.
- [ ] Requirement ownership is established.

## 23. References

Related Stage 13 documents:

- [docs/product-engineering-business-requirements/05-personas-journeys-and-workflows.md](05-personas-journeys-and-workflows.md)
- [docs/product-engineering-business-requirements/06-requirements-engineering.md](06-requirements-engineering.md)
- [docs/product-engineering-business-requirements/08-non-functional-requirements.md](08-non-functional-requirements.md)
- [docs/product-engineering-business-requirements/09-user-stories-and-acceptance-criteria.md](09-user-stories-and-acceptance-criteria.md)
- [docs/product-engineering-business-requirements/14-change-control-traceability-and-governance.md](14-change-control-traceability-and-governance.md)

Related engineering standards:

- Stage 6 — Engineering Governance, Risk & Compliance.
- Stage 9: Testing and Quality Assurance.
- Stage 10 — AI Security & Threat Modeling.
- Stage 12: Architecture and System Design.

---

**Document ID:** ST13-PE-007  
**Stage:** 13 — Product Engineering & Business Requirements  
**Category:** Functional Requirements  
**Status:** Standard  
**Version:** 1.0  
**Review Requirement:** Human Review

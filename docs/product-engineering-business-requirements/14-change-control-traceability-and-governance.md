
# 14. Change Control, Traceability and Governance

**Document ID:** ST13-PE-014  
**Stage:** 13 — Product Engineering & Business Requirements  
**Status:** Standard  
**Version:** 1.0

## 1. Purpose

This standard establishes governance for product requirements, decisions, changes, approvals, and traceability.

It ensures that product changes are controlled, justified, reviewed, and linked to their downstream impact.

## 2. Governance principles

1. Every significant requirement has an identifiable owner.
2. Decisions must be traceable.
3. Changes must be assessed before implementation.
4. Approval authority must be explicit.
5. AI-generated content is not automatically approved.
6. Historical decisions must remain available.
7. Exceptions must be documented.
8. Mandatory controls cannot be bypassed through informal approval.

## 3. Roles and responsibilities

### Product Owner

Responsible for product value, priorities, and authorized product decisions.

### Business Analyst

Responsible for requirements analysis, clarification, documentation, and traceability.

### Engineering Lead

Responsible for technical assessment, implementation impact, and engineering coordination.

### Architect

Responsible for architecture-related impact and design consistency.

### QA Lead

Responsible for verification strategy and quality evidence.

### Security and Compliance Reviewer

Responsible for reviewing relevant security, privacy, and compliance implications.

### Project or Delivery Manager

Responsible for coordinating scope, schedule, dependencies, and communication.

One person may hold multiple roles in a small organization. Responsibilities must still be clear.

## 4. Requirement lifecycle

A requirement may move through states such as:

1. Draft.
2. Under Review.
3. Clarification Required.
4. Approved.
5. In Progress.
6. Implemented.
7. Verified.
8. Accepted.
9. Deferred.
10. Rejected.
11. Superseded.

Define valid state transitions for the project.

Do not mark a requirement Accepted merely because development is complete.

## 5. Change request process

Every significant change should follow this process:

1. Submit the change request.
2. Assign a unique change ID.
3. Describe the reason.
4. Identify affected requirements.
5. Assess business impact.
6. Assess user impact.
7. Assess architecture and implementation impact.
8. Assess security and privacy impact.
9. Assess testing and release impact.
10. Estimate cost and schedule impact.
11. Identify dependencies and risks.
12. Obtain required approval.
13. Update affected documentation.
14. Implement the approved change.
15. Verify the change.
16. Close the change record.

## 6. Change impact assessment

A change assessment should examine:

| Dimension | Questions |
|---|---|
| Product | Does the change alter expected product behavior? |
| Business | Does it change value, process, or policy? |
| Users | Which user groups are affected? |
| Requirements | Which requirements and stories change? |
| Architecture | Are components or interfaces affected? |
| Security | Are permissions, attack surfaces, or data flows affected? |
| Privacy | Does data collection or use change? |
| Testing | Which tests must be added or updated? |
| Operations | Does monitoring or support change? |
| Release | Does the release plan change? |
| Cost | Does the change affect budget or effort? |
| Schedule | Does the change affect delivery expectations? |

## 7. Traceability model

Maintain traceability across the product lifecycle.

Example:

`Business Objective → Stakeholder Need → Requirement → User Story → Design Decision → Implementation → Test Case → Release → Outcome Metric`

Use stable IDs and references.

The example is a conceptual chain. Not every project requires a separate record for every element.

## 8. Traceability register

Recommended fields:

- Source ID.
- Source description.
- Requirement ID.
- Requirement status.
- Story ID.
- Design reference.
- Implementation reference.
- Test case reference.
- Release ID.
- Outcome metric.
- Owner.
- Approval status.

## 9. Decision records

Record significant product decisions.

Each decision should include:

- Decision ID.
- Title.
- Context.
- Problem.
- Options considered.
- Evidence.
- Risks.
- Selected decision.
- Rejected alternatives.
- Decision owner.
- Approval status.
- Date.
- Review conditions.

For architecture-related decisions, coordinate with Stage 12 decision records.

## 10. Approval controls

Define approval authorities for:

- Product requirements.
- Business rules.
- Scope changes.
- Priority changes.
- NFR targets.
- Security exceptions.
- Privacy exceptions.
- Release decisions.
- Commercial commitments.

An approval must be attributable to an authorized person or system record.

A model-generated statement such as "approved" is not an approval.

## 11. Versioning and history

Maintain:

- Document version.
- Change summary.
- Author or editor.
- Review status.
- Approval status.
- Effective date.
- Superseded version reference.

Do not overwrite important historical decisions without preserving their history.

## 12. Exception management

An exception request should include:

- Exception ID.
- Requirement or control affected.
- Business justification.
- Risk assessment.
- Scope and duration.
- Compensating controls.
- Responsible owner.
- Expiration or review date.
- Authorized approval.

Exceptions must not be used to bypass mandatory legal or security obligations.

## 13. Governance review

Review governance effectiveness using:

- Unapproved changes.
- Unowned requirements.
- Missing traceability.
- Repeated scope disputes.
- Unresolved exceptions.
- Approval delays.
- Requirements without verification.
- Changes introduced without impact assessment.

Use findings to improve the process.

## 14. AI-assisted governance

AI may:

- Identify inconsistent requirements.
- Suggest missing traceability links.
- Summarize change impacts.
- Draft decision records.
- Compare document versions.
- Highlight missing approvals.

AI must not:

- Approve changes.
- Modify authoritative decisions without authorization.
- Invent decision history.
- Remove audit records.
- Change requirement status without an authorized workflow.
- Bypass review gates.

## 15. Related standards

- [docs/product-engineering-business-requirements/03-business-context-and-stakeholder-analysis.md](03-business-context-and-stakeholder-analysis.md)
- [docs/product-engineering-business-requirements/06-requirements-engineering.md](06-requirements-engineering.md)
- [docs/product-engineering-business-requirements/10-prioritization-and-product-roadmap.md](10-prioritization-and-product-roadmap.md)
- [docs/product-engineering-business-requirements/11-mvp-and-scope-management.md](11-mvp-and-scope-management.md)
- [docs/product-engineering-business-requirements/13-product-release-and-launch-readiness.md](13-product-release-and-launch-readiness.md)
- Stage 12 — Architecture and System Design.

## 16. Completion criteria

- [ ] Roles and approval authorities are defined.
- [ ] Requirement lifecycle states are documented.
- [ ] Change requests have unique identifiers.
- [ ] Impact assessments are recorded.
- [ ] Traceability is maintained.
- [ ] Decision history is preserved.
- [ ] Exceptions have owners and review dates.
- [ ] AI cannot bypass approval controls.

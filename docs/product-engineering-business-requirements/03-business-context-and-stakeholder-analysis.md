
# 03. Business Context and Stakeholder Analysis

## 1. Purpose

This document establishes standards for understanding business context, identifying stakeholders, analyzing business objectives, defining responsibilities, and managing stakeholder expectations throughout product engineering.

The objective is to ensure that product decisions are aligned with organizational strategy, operational realities, customer needs, and authorized business priorities.

## 2. Scope

This standard applies to:

- New software products.
- SaaS platforms.
- Enterprise applications.
- CRM and ERP systems.
- Public websites and portals.
- Mobile applications.
- Business automation projects.
- Existing product enhancements.
- System modernization initiatives.
- Third-party integrations.

## 3. Understanding Business Context

Business context describes the environment in which a product operates.

It includes:

- Organizational objectives.
- Business model.
- Target customers.
- Revenue model where applicable.
- Operational processes.
- Existing systems.
- Market conditions.
- Regulatory obligations.
- Resource constraints.
- Business risks.
- Strategic priorities.

Product teams must understand the relevant business context before finalizing major requirements.

## 4. Business Objectives

Every significant product initiative should connect to one or more business objectives.

Examples include:

- Increasing operational efficiency.
- Reducing manual work.
- Improving customer experience.
- Increasing customer retention.
- Supporting business expansion.
- Improving reporting accuracy.
- Reducing operational risks.
- Improving service reliability.
- Supporting regulatory obligations.
- Enabling new business capabilities.

### 4.1 Objective Definition

Each objective should contain:

- Objective ID.
- Objective description.
- Business justification.
- Responsible owner.
- Expected outcome.
- Measurement method.
- Target period.
- Constraints.
- Approval status.

### 4.2 SMART Objectives

Where appropriate, objectives should follow the SMART framework:

- Specific.
- Measurable.
- Achievable.
- Relevant.
- Time-bound.

Example:

Illustrative objective:

Reduce the average manual processing time of a specified workflow by 20% within six months after deployment.

The baseline, calculation method, target feasibility, and measurement source must be validated before adopting this as a real project objective.

## 5. Business Model Analysis

Understand how the organization creates, delivers, and captures value.

Relevant areas include:

### 5.1 Customer Segments

Identify the customer groups served by the organization.

### 5.2 Value Proposition

Understand the value the product or service provides.

### 5.3 Revenue Model

Where applicable, identify:

- Subscription revenue.
- Licensing.
- Transaction fees.
- Service fees.
- Advertising.
- One-time purchases.
- Usage-based pricing.

### 5.4 Cost Structure

Consider:

- Development costs.
- Infrastructure costs.
- Third-party service costs.
- Maintenance.
- Customer support.
- Licensing.
- Operational resources.

### 5.5 Distribution and Channels

Understand how customers discover, access, purchase, and use the product.

### 5.6 Business Constraints

Identify financial, legal, operational, technical, and organizational constraints.

Do not invent financial information when the organization has not supplied it.

## 6. Business Process Analysis

Document relevant existing business processes before designing replacement workflows.

For each process, identify:

- Process ID.
- Process name.
- Business owner.
- Trigger.
- Input.
- Activities.
- Participants.
- Systems involved.
- Output.
- Exceptions.
- Business rules.
- Known limitations.

### 6.1 Current-State Analysis

Understand how the process currently operates.

### 6.2 Future-State Analysis

Describe the intended process after the proposed product or improvement.

### 6.3 Gap Analysis

Compare current and future states.

Identify:

- Missing capabilities.
- Manual activities.
- Duplicate work.
- Data inconsistencies.
- Approval delays.
- Integration gaps.
- Security concerns.
- Operational dependencies.

## 7. Stakeholder Identification

A stakeholder is an individual, team, organization, or external party that influences or is affected by a product.

Potential stakeholder categories include:

- Executive sponsors.
- Business owners.
- Product owners.
- Customers.
- End users.
- Administrators.
- Finance teams.
- Operations teams.
- Sales teams.
- Marketing teams.
- Legal teams.
- Compliance teams.
- Security teams.
- Engineering teams.
- External vendors.
- Integration partners.

### 7.1 Stakeholder Register

Maintain a stakeholder register containing:

| Field | Description |
|---|---|
| Stakeholder ID | Unique reference |
| Name or role | Authorized identity or role |
| Organization/team | Associated group |
| Interest | Expected concern or objective |
| Influence | Decision influence |
| Impact | How the product affects them |
| Responsibilities | Assigned responsibilities |
| Communication needs | Required communication |
| Decision authority | Authorized decision scope |
| Owner | Person maintaining the record |

Use role-based information when storing personal details is unnecessary.

## 8. Stakeholder Mapping

Stakeholders should be analyzed according to their interest, influence, and impact.

A common model is the power-interest matrix.

| Category | Suggested Engagement |
|---|---|
| High power, high interest | Manage closely |
| High power, low interest | Keep satisfied |
| Low power, high interest | Keep informed |
| Low power, low interest | Monitor appropriately |

This model is a planning aid. It must not be used to ignore legitimate user, accessibility, privacy, or compliance concerns.

## 9. Stakeholder Needs and Expectations

For each important stakeholder, identify:

- Desired outcomes.
- Existing problems.
- Required capabilities.
- Business constraints.
- Operational responsibilities.
- Information needs.
- Approval expectations.
- Known concerns.
- Success criteria.

Distinguish stated expectations from validated requirements.

## 10. RACI and Responsibility Assignment

RACI defines participation in activities.

- Responsible: performs the work.
- Accountable: owns the outcome or decision.
- Consulted: provides relevant input.
- Informed: receives updates.

Example:

| Activity | Sponsor | Product Owner | Business Analyst | Architect | Engineering |
|---|---|---|---|---|---|
| Business objectives | A | R | C | I | I |
| Requirement discovery | I | A | R | C | C |
| Business rule approval | C | A | R | C | I |
| Architecture decisions | I | C | C | A/R | C |
| Delivery planning | I | A | C | C | R |
| Scope approval | A | R | C | C | I |

This is an illustrative matrix. Confirm the actual authority model for every project.

Each important decision should have a clearly identifiable accountable owner.

## 11. Decision Rights

Document which roles may make which decisions.

Examples:

| Decision | Typical Owner |
|---|---|
| Product priorities | Product Owner |
| Business policy | Authorized Business Owner |
| Requirements clarification | Product Owner / Requirements Owner |
| Architecture design | Architecture Owner |
| Security exception | Authorized Security Authority |
| Release authorization | Authorized Release Owner |
| Financial commitment | Authorized Business Authority |

Decision ownership must follow organizational policy.

A stakeholder being consulted does not automatically grant approval authority.

## 12. Stakeholder Communication

Establish a communication plan for important stakeholders.

Define:

- Communication purpose.
- Audience.
- Communication channel.
- Frequency.
- Responsible owner.
- Required information.
- Escalation method.

Communication should be timely, understandable, and appropriate to stakeholder responsibilities.

Important decisions must be recorded rather than relying exclusively on informal conversations.

## 13. Stakeholder Conflict Management

Conflicts may arise from:

- Competing business priorities.
- Different user needs.
- Budget limitations.
- Delivery constraints.
- Technical limitations.
- Regulatory requirements.
- Conflicting interpretations of requirements.

Use the following resolution process:

1. Identify the conflicting positions.
2. Record the affected requirements.
3. Understand the underlying objectives.
4. Gather relevant evidence.
5. Evaluate business and technical impacts.
6. Identify possible alternatives.
7. Escalate to the authorized decision owner.
8. Record the final decision and rationale.
9. Communicate the outcome.

Do not silently discard a stakeholder requirement because it is inconvenient.

## 14. Business Constraints and Dependencies

Document relevant constraints, including:

- Budget.
- Delivery schedule.
- Staffing.
- Existing infrastructure.
- Technology restrictions.
- Vendor dependencies.
- Legal obligations.
- Data residency.
- Integration limitations.
- Organizational policies.

For each dependency, identify its owner, expected availability, impact, and status.

## 15. Business Risk Assessment

Business risks may include:

- Unclear ownership.
- Conflicting stakeholder expectations.
- Weak business justification.
- Unvalidated demand.
- Budget uncertainty.
- Operational readiness gaps.
- Vendor dependency.
- Compliance obligations.
- Adoption challenges.

Maintain a risk register with:

- Risk ID.
- Description.
- Cause.
- Potential impact.
- Likelihood assessment.
- Owner.
- Mitigation.
- Status.
- Review date.

Use an established scoring method if quantitative risk scoring is required.

## 16. Approval Requirements

Human approval is required where applicable for:

- Business objectives.
- Financial commitments.
- Business policy changes.
- Scope commitments.
- Legal and compliance obligations.
- Significant operational changes.
- Stakeholder responsibility changes.

AI-generated stakeholder analysis cannot establish actual stakeholder agreement or approval.

## 17. AI-Assisted Stakeholder Analysis

AI may assist with:

- Organizing supplied stakeholder information.
- Preparing stakeholder registers.
- Drafting RACI matrices.
- Identifying missing responsibilities.
- Summarizing supplied business documents.
- Identifying conflicting objectives.
- Preparing communication plans.

AI must not:

- Invent stakeholder identities.
- Assume decision authority.
- Claim stakeholder approval.
- Fabricate business financial data.
- Create unsupported organizational policies.
- Expose confidential stakeholder information.

All important decisions require human verification.

## 18. Quality Checklist

- [ ] Business context is documented.
- [ ] Business objectives are identified.
- [ ] Objectives have measurable outcomes where appropriate.
- [ ] Existing business processes are understood.
- [ ] Relevant stakeholders are identified.
- [ ] Stakeholder responsibilities are recorded.
- [ ] Decision authority is clear.
- [ ] RACI assignments are reviewed.
- [ ] Business constraints are documented.
- [ ] Dependencies have owners.
- [ ] Significant risks are recorded.
- [ ] Communication expectations are established.
- [ ] Required approvals are recorded.

## 19. References

Related Stage 13 documents:

- [docs/product-engineering-business-requirements/01-product-engineering-operating-model.md](01-product-engineering-operating-model.md)
- [docs/product-engineering-business-requirements/02-product-discovery-and-problem-validation.md](02-product-discovery-and-problem-validation.md)
- [docs/product-engineering-business-requirements/04-user-research-and-evidence-quality.md](04-user-research-and-evidence-quality.md)
- [docs/product-engineering-business-requirements/06-requirements-engineering.md](06-requirements-engineering.md)
- [docs/product-engineering-business-requirements/14-change-control-traceability-and-governance.md](14-change-control-traceability-and-governance.md)

---

**Document ID:** ST13-PE-003  
**Stage:** 13 — Product Engineering & Business Requirements  
**Category:** Business Analysis  
**Status:** Standard  
**Version:** 1.0  
**Review Requirement:** Human Review

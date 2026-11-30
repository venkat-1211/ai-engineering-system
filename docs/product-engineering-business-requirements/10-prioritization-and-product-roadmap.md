
# 10. Product Prioritization and Roadmap Management

**Document ID:** ST13-PE-010  
**Stage:** 13 — Product Engineering & Business Requirements  
**Status:** Standard  
**Version:** 1.0

## 1. Purpose

This standard defines how product teams prioritize opportunities, requirements, features, and delivery initiatives.

Prioritization ensures that limited delivery capacity is directed toward the most valuable and important outcomes.

A product roadmap communicates direction, priorities, assumptions, and expected sequencing.

## 2. Prioritization principles

Prioritization decisions should consider:

- Customer and user value.
- Business objectives.
- Strategic alignment.
- Revenue or cost impact.
- Risk reduction.
- Legal and contractual obligations.
- Security and privacy.
- Technical dependencies.
- Delivery effort.
- Confidence in available evidence.
- Operational impact.
- Opportunity cost.

Do not prioritize solely because a stakeholder requests something urgently.

## 3. Mandatory considerations

The following items require appropriate treatment even when they do not produce immediate visible business value:

- Critical security vulnerabilities.
- Mandatory legal or contractual obligations.
- High-impact privacy risks.
- Data integrity failures.
- Critical reliability problems.
- Required operational controls.
- Release-blocking defects.

Such items must not be excluded simply because a scoring model assigns them a low commercial score.

## 4. Prioritization methods

Different products and teams may use different prioritization methods.

No single method is universally correct.

### 4.1 MoSCoW

Classify requirements as:

- Must Have — essential for the agreed release or outcome.
- Should Have — important but not absolutely essential.
- Could Have — useful when capacity permits.
- Won't Have for Now — explicitly excluded from the current scope.

Document the meaning of each category for the relevant release.

Do not classify every request as Must Have.

### 4.2 RICE

RICE considers:

- Reach — how many users or cases are affected.
- Impact — expected effect per affected user or case.
- Confidence — confidence in the estimates.
- Effort — estimated work required.

Common formula:

`RICE Score = (Reach × Impact × Confidence) / Effort`

Define the scale and measurement period before scoring.

RICE scores are comparative decision aids, not objective truth.

### 4.3 Weighted Shortest Job First (WSJF)

WSJF compares the cost of delaying work with the duration or effort required.

A common simplified formula is:

`WSJF = Cost of Delay / Job Size`

Cost of Delay may include:

- User or business value.
- Time criticality.
- Risk reduction or opportunity enablement.

Define the scoring approach consistently.

### 4.4 Value versus effort matrix

Classify opportunities using estimated value and implementation effort.

Typical categories:

- High value, low effort.
- High value, high effort.
- Low value, low effort.
- Low value, high effort.

Use the matrix to support discussion, not replace detailed analysis.

## 5. Scoring discipline

When using quantitative scoring:

- Define each scoring dimension.
- Use consistent scales.
- Record assumptions.
- Record evidence sources.
- Identify estimate confidence.
- Avoid false precision.
- Review unusual scores.
- Preserve decision rationale.

Do not present a score such as 87.43 as objectively accurate when the inputs are subjective estimates.

## 6. Prioritization decision record

For significant decisions, record:

- Item ID.
- Description.
- Business objective.
- Expected user value.
- Risk and compliance implications.
- Estimated effort.
- Dependencies.
- Scoring method.
- Score or category.
- Confidence.
- Decision.
- Decision owner.
- Approval date.
- Review date.

## 7. Roadmap principles

A product roadmap should communicate:

- Product direction.
- Desired outcomes.
- Strategic themes.
- Major capabilities.
- Important dependencies.
- Expected sequencing.
- Assumptions.
- Risks.
- Confidence.
- Decision ownership.

A roadmap is a planning and communication instrument, not an unconditional delivery guarantee.

## 8. Roadmap formats

### 8.1 Outcome-based roadmap

Organize around outcomes such as:

- Improve customer onboarding.
- Reduce operational workload.
- Increase successful transactions.
- Improve reliability.
- Reduce support requests.

### 8.2 Theme-based roadmap

Organize around strategic themes such as:

- Customer experience.
- Platform modernization.
- Security improvements.
- Automation.
- Analytics.

### 8.3 Now / Next / Later

Use:

- Now — current committed or actively delivered priorities.
- Next — likely upcoming priorities.
- Later — opportunities requiring further validation.

Define the commitment level of each column.

### 8.4 Time-bound roadmap

Use dates or periods only when planning evidence supports them.

Document:

- Delivery assumptions.
- Capacity.
- Dependencies.
- Confidence.
- Known constraints.

Avoid false certainty in long-range dates.

## 9. Capacity and dependency planning

Roadmap decisions must consider:

- Team capacity.
- Skills and availability.
- Technical dependencies.
- External vendors.
- Infrastructure constraints.
- Testing requirements.
- Security review.
- Deployment windows.
- Support readiness.

Do not plan 100% of theoretical capacity without accounting for maintenance, incidents, reviews, and uncertainty.

## 10. Roadmap change management

When roadmap priorities change:

1. Identify the proposed change.
2. Explain the business reason.
3. Review current commitments.
4. Assess delivery impact.
5. Review dependencies.
6. Assess risks.
7. Identify affected stakeholders.
8. Obtain required approval.
9. Update roadmap records.
10. Communicate the change.

Preserve previous decision history.

## 11. Roadmap governance

Define who can:

- Propose roadmap changes.
- Evaluate business value.
- Estimate effort.
- Approve priorities.
- Commit delivery dates.
- Accept scope changes.
- Resolve stakeholder conflicts.

AI tools may support analysis but cannot exercise organizational approval authority.

## 12. Roadmap health metrics

Possible indicators include:

- Outcome achievement.
- Delivery predictability.
- Priority changes.
- Dependency delays.
- Unplanned work.
- Capacity utilization.
- Customer adoption.
- Value realization.
- Risk reduction.

Avoid measuring roadmap success only by the number of features delivered.

## 13. Review cadence

The product team should define a review cadence appropriate to its delivery model.

Review:

- Strategy alignment.
- User feedback.
- Business performance.
- New risks.
- Delivery progress.
- Capacity.
- Dependencies.
- Assumptions.
- Changes in market conditions.

Record material decisions.

## 14. AI-assisted prioritization

AI may:

- Organize candidate opportunities.
- Compare documented criteria.
- Identify missing evidence.
- Produce draft scoring summaries.
- Highlight dependencies.
- Suggest alternative sequencing.

AI must not:

- Invent user research.
- Fabricate financial estimates.
- Assign unverified confidence.
- Override approved priorities.
- Commit delivery dates.
- Approve roadmap changes.

## 15. Related standards

- [docs/product-engineering-business-requirements/02-product-discovery-and-problem-validation.md](02-product-discovery-and-problem-validation.md)
- [docs/product-engineering-business-requirements/03-business-context-and-stakeholder-analysis.md](03-business-context-and-stakeholder-analysis.md)
- [docs/product-engineering-business-requirements/06-requirements-engineering.md](06-requirements-engineering.md)
- [docs/product-engineering-business-requirements/11-mvp-and-scope-management.md](11-mvp-and-scope-management.md)
- Stage 9 — Testing and Quality Assurance.
- Stage 11 — Release Engineering.
- Stage 12 — Architecture and System Design.

## 16. Completion criteria

- [ ] Prioritization criteria are defined.
- [ ] Mandatory obligations are considered.
- [ ] Assumptions and confidence are recorded.
- [ ] Dependencies and capacity are evaluated.
- [ ] Roadmap commitment levels are clear.
- [ ] Significant decisions have owners.
- [ ] Roadmap changes are traceable.
- [ ] Stakeholders receive updated information.

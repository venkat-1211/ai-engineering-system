
# 12. Product Metrics and Outcome Measurement

**Document ID:** ST13-PE-012  
**Stage:** 13 — Product Engineering & Business Requirements  
**Status:** Standard  
**Version:** 1.0

## 1. Purpose

This standard defines how teams measure product performance, user outcomes, business impact, and product quality.

A product should be evaluated not only by what the team delivers, but also by whether the delivered capabilities produce the intended outcomes.

## 2. Output, outcome, and impact

### Output

What the team produces.

Examples:

- Features delivered.
- Releases completed.
- Integrations implemented.
- Reports created.

### Outcome

The change resulting from product use.

Examples:

- Higher task completion.
- Faster customer onboarding.
- Reduced manual effort.
- Improved user retention.

### Impact

The broader business or organizational effect.

Examples:

- Improved profitability.
- Reduced operating costs.
- Increased customer lifetime value.
- Improved service quality.

Do not assume that delivering an output automatically creates an outcome or impact.

## 3. Metrics hierarchy

Use a metrics hierarchy:

1. Strategic objective.
2. Desired product outcome.
3. Key performance indicator.
4. Supporting indicators.
5. Operational and quality guardrails.
6. Instrumentation and data sources.

Every metric should have a clear relationship to a decision or objective.

## 4. Types of metrics

### 4.1 KPI

A Key Performance Indicator measures an important aspect of product or business performance.

### 4.2 Leading indicator

An indicator that may provide an early signal about future outcomes.

### 4.3 Lagging indicator

An indicator that measures an outcome after it has occurred.

### 4.4 Guardrail metric

A measure used to detect unintended negative consequences.

For example, increasing conversion should not come at the cost of increased fraud or unacceptable support burden.

### 4.5 North Star metric

A central metric intended to represent the value a product delivers to users.

A North Star metric should not replace a broader measurement framework. It can hide important differences between user segments or quality dimensions.

## 5. Metric definition requirements

Every important metric should define:

- Metric ID.
- Metric name.
- Business objective.
- Definition.
- Formula.
- Numerator.
- Denominator.
- Unit.
- Measurement window.
- Eligible population.
- Exclusions.
- Data source.
- Collection method.
- Segmentation.
- Baseline.
- Target.
- Owner.
- Review frequency.
- Known limitations.

## 6. Example metric definitions

The following are illustrative definitions, not recommended targets.

### Activation rate

`Activation Rate = Activated Eligible Users / Total Eligible New Users × 100`

Define what "activated" means for the product.

### Conversion rate

`Conversion Rate = Users Completing the Defined Conversion / Eligible Users Exposed to the Conversion Opportunity × 100`

Define the exposure event and conversion window.

### Task success rate

`Task Success Rate = Successfully Completed Attempts / Eligible Attempts × 100`

Define what constitutes a successful task.

### Retention rate

`Retention Rate = Eligible Users Returning During the Defined Period / Eligible Users in the Original Cohort × 100`

Define cohort membership and the return event.

### Support request rate

`Support Request Rate = Relevant Support Requests / Defined User or Transaction Population`

Choose a denominator that is meaningful for the product.

## 7. Common product metrics

Select only metrics relevant to the product.

### Adoption

- New active users.
- Feature adoption.
- Account activation.
- Onboarding completion.

### Engagement

- Meaningful activity.
- Workflow completion.
- Feature usage frequency.
- Repeat usage.

### Conversion

- Registration completion.
- Trial-to-paid conversion.
- Lead-to-customer conversion.
- Checkout completion.

### Retention

- User retention.
- Account retention.
- Subscription renewal.
- Repeat transactions.

### User experience

- Task success.
- Time on task.
- Error rate.
- User satisfaction.
- Accessibility issues.

### Quality

- Defect rate.
- Failed transaction rate.
- Data quality errors.
- Regression rate.
- Support escalation.

### Operational performance

- Availability.
- Latency.
- Incident frequency.
- Recovery time.
- Infrastructure cost.

### Business performance

- Revenue.
- Cost reduction.
- Customer acquisition cost.
- Customer lifetime value.
- Gross margin.

Metric definitions must match the business context.

## 8. Instrumentation and event design

For every important user action, identify:

- Event name.
- Event purpose.
- Trigger condition.
- Required properties.
- User or account context, where permitted.
- Timestamp and time zone handling.
- Source system.
- Data retention.
- Failure handling.
- Data quality checks.

Event naming and property conventions should be documented.

Do not collect unnecessary personal information.

## 9. Data quality controls

Validate:

- Event completeness.
- Duplicate events.
- Missing properties.
- Incorrect timestamps.
- Invalid identifiers.
- Inconsistent event names.
- Delayed ingestion.
- Unexpected volume changes.
- Data pipeline failures.

A dashboard is not reliable merely because it displays numbers.

## 10. Baselines and targets

Before setting a target:

1. Define the metric.
2. Identify the source.
3. Validate the data.
4. Establish the baseline.
5. Understand seasonality and segmentation.
6. Identify relevant constraints.
7. Propose a target.
8. Record the rationale.
9. Obtain authorized approval.

Do not invent a target to make a roadmap or business case appear more convincing.

## 11. Cohort and segment analysis

Where relevant, compare:

- New and returning users.
- Customer types.
- Subscription plans.
- Geographic segments.
- Acquisition channels.
- Product versions.
- Device categories.
- User roles.

Use appropriate privacy controls and minimum aggregation thresholds where necessary.

Do not use segmentation to expose sensitive personal information unnecessarily.

## 12. Funnel analysis

A funnel describes the stages users pass through to complete a workflow.

Example:

`Visit → Registration → Verification → Activation → First Successful Action`

For each stage, define:

- Entry condition.
- Completion event.
- Time window.
- Eligible population.
- Drop-off calculation.
- Exclusion rules.

Investigate why users leave a workflow instead of assuming the cause.

## 13. Experimentation

Experiments may include:

- Usability studies.
- Controlled pilots.
- A/B tests.
- Feature flag rollouts.
- Qualitative interviews.
- Observational analysis.

For quantitative experiments, consider:

- Hypothesis.
- Randomization method.
- Sample size.
- Statistical power.
- Measurement window.
- Confounding variables.
- Multiple comparisons.
- Practical significance.
- Guardrail metrics.

Do not declare statistical significance using an arbitrary sample or an inappropriate test.

Use qualified statistical review when decisions have significant consequences.

## 14. Privacy and ethical measurement

Measurement must respect:

- Applicable privacy requirements.
- Purpose limitation.
- Data minimization.
- Consent requirements where applicable.
- Access restrictions.
- Retention policies.
- Secure storage.
- Data deletion obligations.

Do not instrument sensitive behavior without a justified, reviewed, and lawful basis.

## 15. Vanity metrics and Goodhart's law

Vanity metrics may look impressive but provide little decision value.

Examples may include:

- Total registrations without activation.
- Total downloads without meaningful use.
- Page views without task completion.
- Feature count without user outcomes.

Goodhart's law warns that when a measure becomes a target, it may stop being a useful measure.

Use balanced metrics and guardrails to reduce unintended behavior.

## 16. Dashboard and review practices

A product dashboard should show:

- Metric name.
- Current value.
- Baseline.
- Approved target.
- Trend.
- Measurement period.
- Data freshness.
- Segmentation.
- Known limitations.
- Metric owner.

Review results on an agreed cadence.

Record important decisions and follow-up actions.

## 17. AI-assisted metrics analysis

AI may:

- Summarize supplied metrics.
- Identify unusual changes.
- Suggest segmentation.
- Draft metric definitions.
- Compare historical periods.
- Identify possible data quality problems.

AI must not:

- Invent missing data.
- Fabricate baselines.
- Claim causality from correlation alone.
- Misrepresent statistical confidence.
- Expose personal information.
- Change approved targets without authorization.

## 18. Related standards

- [docs/product-engineering-business-requirements/02-product-discovery-and-problem-validation.md](02-product-discovery-and-problem-validation.md)
- [docs/product-engineering-business-requirements/10-prioritization-and-product-roadmap.md](10-prioritization-and-product-roadmap.md)
- [docs/product-engineering-business-requirements/11-mvp-and-scope-management.md](11-mvp-and-scope-management.md)
- [docs/product-engineering-business-requirements/13-product-release-and-launch-readiness.md](13-product-release-and-launch-readiness.md)
- Stage 6 — Engineering Governance, Risk & Compliance.
- Stage 7 — Observability and Operations.
- Stage 9 — Testing and Quality Assurance.
- Stage 12 — Architecture and System Design.

## 19. Completion criteria

- [ ] Product objectives are measurable.
- [ ] Output and outcome measures are distinguished.
- [ ] Important metrics have formal definitions.
- [ ] Baselines and targets have evidence.
- [ ] Instrumentation is documented.
- [ ] Data quality checks are defined.
- [ ] Privacy requirements are considered.
- [ ] Dashboards identify owners and data freshness.
- [ ] Decisions are recorded.

# 03. Cost Baselines and Unit Economics

**Document ID:** ST14-CPO-003
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Standard
**Document Type:** Cost Measurement Standard
**Owner:** Engineering Governance
**Review Frequency:** Annually or when significant workload or financial changes occur

---

## 1. Purpose

This standard defines how engineering teams establish, document, measure, and maintain technology cost baselines and unit economics.

Cost baselines provide a measurable reference for understanding current expenditure and evaluating future changes.

Unit economics connects technology expenditure to business activity, helping organizations understand the cost of delivering individual services, transactions, users, or workloads.

Objectives:

- Establish reliable cost baselines.
- Identify the financial impact of individual workloads.
- Measure cost per business activity.
- Support infrastructure and architecture decisions.
- Identify cost inefficiencies.
- Validate optimization results.
- Improve financial forecasting.
- Enable consistent cost comparisons.

## 2. Scope

This standard applies to:

- Infrastructure expenditure.
- Application hosting.
- Database services.
- Storage and backup.
- Network transfer.
- API services.
- Third-party platforms.
- Software subscriptions.
- AI and machine learning workloads.
- Product-specific and shared engineering services.

## 3. Cost Baseline Principles

### 3.1 Measurable Baselines

A cost baseline must be supported by actual billing information, measured consumption, or a clearly identified estimate.

### 3.2 Consistent Measurement

Before-and-after comparisons must use comparable periods, workloads, and cost categories.

### 3.3 Transparent Assumptions

Every estimate must document its assumptions and limitations.

### 3.4 Ownership

Every significant baseline must have an accountable owner.

### 3.5 Traceability

Cost measurements must be traceable to their source, calculation method, and measurement period.

## 4. Cost Baseline Components

A baseline should include the following categories where applicable:

| Category | Examples |
|---|---|
| Compute | VPS, cloud instances, containers |
| Database | Managed database, database hosting |
| Storage | Object storage, block storage |
| Network | Bandwidth, data transfer |
| CDN | Content delivery and requests |
| Backup | Backup storage and recovery services |
| Monitoring | Logs, metrics, tracing |
| Software | Licenses and subscriptions |
| External APIs | Payment, messaging, AI APIs |
| Operations | Support and managed services |

The organization should distinguish direct costs from shared costs.

## 5. Baseline Establishment Process

### 5.1 Identify the Measurement Scope

Define:

- Product or project.
- Environment.
- Application or service.
- Infrastructure components.
- Billing period.
- Included cost categories.

### 5.2 Collect Source Information

Possible sources include:

- Provider billing reports.
- Infrastructure usage reports.
- Database monitoring.
- Application telemetry.
- Subscription invoices.
- Network consumption reports.
- Internal financial records.

### 5.3 Record Workload Information

Record relevant workload characteristics:

- Active users.
- Monthly requests.
- Completed transactions.
- Stored data volume.
- Average data transfer.
- Peak concurrent users.
- Background job volume.
- Processing frequency.

### 5.4 Calculate Baseline Cost

Record:

- Total cost.
- Cost by category.
- Cost by service.
- Cost by environment.
- Cost by product.
- Unallocated expenditure.

### 5.5 Validate the Baseline

Verify that the collected figures:

- Match the stated measurement period.
- Use consistent currency.
- Exclude duplicate charges.
- Identify shared costs.
- Distinguish actual and estimated amounts.
- Have traceable supporting evidence.

## 6. Unit Economics

Unit economics measures technology expenditure relative to a defined unit of business activity.

Examples:

| Metric | Formula |
|---|---|
| Cost per active user | Relevant period cost / active users |
| Cost per customer | Relevant service cost / customers |
| Cost per transaction | Relevant cost / completed transactions |
| Cost per API request | API infrastructure cost / API requests |
| Cost per GB stored | Storage cost / average GB stored |
| Cost per processed job | Processing cost / completed jobs |
| Cost per generated document | Relevant processing cost / documents generated |
| Cost per AI request | AI service cost / completed AI requests |

The denominator and numerator must use the same measurement period.

A metric must clearly define which cost categories are included.

## 7. Metric Design Requirements

Every unit economics metric should define:

- Metric identifier.
- Metric name.
- Business purpose.
- Numerator.
- Denominator.
- Measurement unit.
- Currency.
- Measurement period.
- Data source.
- Calculation method.
- Owner.
- Known limitations.

Avoid combining incompatible measurement periods or unrelated cost categories.

## 8. Example Calculations

### Example 1: Cost per Active User

Assumptions:

- Monthly application infrastructure cost: ₹12,000.
- Monthly active users: 1,000.

Calculation:

Cost per active user = ₹12,000 / 1,000

Result:

₹12 per active user per month.

### Example 2: Cost per Transaction

Assumptions:

- Relevant monthly service expenditure: ₹8,000.
- Completed transactions: 20,000.

Calculation:

Cost per transaction = ₹8,000 / 20,000

Result:

₹0.40 per transaction.

These are illustrative calculations, not industry benchmarks.

## 9. Shared Cost Allocation

Shared costs may be allocated using:

- Request volume.
- Storage consumption.
- Compute consumption.
- Active users.
- Processing time.
- Dedicated resource proportions.
- Documented organizational allocation rules.

The selected method must be consistent and explainable.

If precise allocation is unavailable, label the result as estimated.

## 10. Baseline Comparison

When comparing cost measurements, evaluate:

- Workload volume.
- Number of users.
- Transaction volume.
- Infrastructure configuration.
- Pricing changes.
- Storage growth.
- Network usage.
- Operational changes.

A reduction in total expenditure does not necessarily indicate improved efficiency if workload volume also decreased.

Where appropriate, compare both total cost and unit cost.

## 11. Cost Baseline Updates

Update baselines when:

- Infrastructure architecture changes.
- Product workload changes materially.
- Pricing or subscription models change.
- New services are introduced.
- Major optimization work is completed.
- Measurement methodology changes.

Preserve historical baselines for trend analysis.

Do not silently replace historical measurements.

## 12. Optimization Validation

An optimization result must include:

- Original baseline.
- Updated measurement.
- Measurement periods.
- Workload comparison.
- Calculation method.
- Cost difference.
- Percentage difference, where meaningful.
- Implementation cost.
- Operational impact.
- Validation evidence.

Clearly distinguish:

- Estimated savings.
- Forecast savings.
- Measured savings.
- Verified savings.

## 13. Governance

Significant cost baseline changes require an accountable owner and traceable evidence.

Financial reports must not present estimated values as actual provider charges.

Unit economics must not be used to justify changes without considering performance, reliability, security, and business outcomes.

## 14. Required Records

Maintain the following records where applicable:

1. Cost baseline register.
2. Resource inventory.
3. Cost category mapping.
4. Workload measurement record.
5. Unit economics dictionary.
6. Cost allocation methodology.
7. Baseline comparison report.
8. Optimization validation report.

## 15. Definition of Done

A cost baseline is complete when:

- Scope is defined.
- Measurement period is recorded.
- Cost categories are identified.
- Data sources are documented.
- Workload measurements are available or limitations are stated.
- Calculation methods are documented.
- Ownership is assigned.
- Actual and estimated values are distinguished.
- Evidence is retained.

A unit economics metric is complete when its numerator, denominator, period, source, and calculation method are clearly defined.

## 16. Relationship With Other Standards

This standard complements:

- Stage 14 — FinOps and Cost Management Principles.
- Stage 14 — Budgeting, Forecasting and Cost Allocation.
- Stage 14 — Cloud and Infrastructure Cost Optimization.
- Stage 7 — Observability and Operations, for general monitoring, metrics, and telemetry practices.
- Stage 14 — Cost Monitoring, Alerts and Anomaly Detection, for cost-specific monitoring and anomaly detection.
- Stage 13 — Product Engineering & Business Requirements, particularly the Product Metrics and Outcome Measurement topic.

## 17. Final Standard

Cost baselines and unit economics provide the financial evidence required for responsible engineering optimization.

Every significant cost comparison must use transparent assumptions, consistent measurements, and traceable evidence.

**End of Standard — ST14-CPO-003**
# Cost and Resource Baseline Template

**Template ID:** ST14-TPL-001
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Template
**Owner:** [Team / Department]
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

Use this template to document the current financial and resource-consumption baseline of an application, project, service, or infrastructure environment.

The baseline provides a reference point for:

- Cost optimization.
- Resource utilization reviews.
- Infrastructure planning.
- Financial forecasting.
- Unit economics.
- Before-and-after optimization comparisons.

## 2. Instructions

1. Complete all applicable sections.
2. Use actual billing and monitoring data wherever available.
3. Identify the measurement period.
4. Distinguish measured values from estimates.
5. Identify missing or unreliable measurements.
6. Obtain review from the responsible technical and financial owners.

Do not present estimated values as verified actual expenditure.

## 3. System Information

| Field | Details |
|---|---|
| Project / Product Name | [Enter name] |
| Application / Service | [Enter name] |
| Environment | [Development / Testing / Staging / Production] |
| Cloud / Hosting Provider | [Enter provider] |
| Region | [Enter region] |
| Business Owner | [Enter owner] |
| Technical Owner | [Enter owner] |
| Cost Owner | [Enter owner] |
| Measurement Period | [Start date – End date] |
| Currency | [USD / INR / Other] |
| Baseline Prepared By | [Name / Role] |
| Preparation Date | [YYYY-MM-DD] |

## 4. Workload Overview

Describe the system workload during the measurement period.

| Metric | Value | Measurement Source |
|---|---|---|
| Total users | [Value] | [Source] |
| Active users | [Value] | [Source] |
| Average concurrent users | [Value] | [Source] |
| Peak concurrent users | [Value] | [Source] |
| Average requests per second | [Value] | [Source] |
| Peak requests per second | [Value] | [Source] |
| Average daily transactions | [Value] | [Source] |
| Total data stored | [Value] | [Source] |
| Monthly data transfer | [Value] | [Source] |

**Workload assumptions:**

[Describe traffic patterns, business hours, seasonal variation, and other relevant assumptions.]

## 5. Monthly Cost Baseline

Record actual or estimated monthly expenditure.

| Cost Category | Monthly Cost | Currency | Actual / Estimated | Source |
|---|---:|---|---|---|
| Compute | [Amount] | [Currency] | [Type] | [Source] |
| Database | [Amount] | [Currency] | [Type] | [Source] |
| Storage | [Amount] | [Currency] | [Type] | [Source] |
| Network / Data Transfer | [Amount] | [Currency] | [Type] | [Source] |
| CDN | [Amount] | [Currency] | [Type] | [Source] |
| Backup | [Amount] | [Currency] | [Type] | [Source] |
| Monitoring | [Amount] | [Currency] | [Type] | [Source] |
| Third-Party Services | [Amount] | [Currency] | [Type] | [Source] |
| AI / ML Services | [Amount] | [Currency] | [Type] | [Source] |
| Other | [Amount] | [Currency] | [Type] | [Source] |
| **Total** | **[Amount]** | **[Currency]** | | |

**Cost calculation notes:**

[Document billing period, discounts, taxes, credits, shared costs, and allocation assumptions.]

## 6. Resource Utilization Baseline

| Resource | Average Usage | Peak Usage | Allocated Capacity | Utilization Source |
|---|---:|---:|---:|---|
| CPU | [Value] | [Value] | [Value] | [Source] |
| Memory | [Value] | [Value] | [Value] | [Source] |
| Storage | [Value] | [Value] | [Value] | [Source] |
| Network | [Value] | [Value] | [Value] | [Source] |
| Database Connections | [Value] | [Value] | [Value] | [Source] |
| Queue Workers | [Value] | [Value] | [Value] | [Source] |

## 7. Current Performance Baseline

| Metric | Current Value | Target | Measurement Source |
|---|---:|---:|---|
| API p50 latency | [Value] | [Target] | [Source] |
| API p95 latency | [Value] | [Target] | [Source] |
| API p99 latency | [Value] | [Target] | [Source] |
| Error rate | [Value] | [Target] | [Source] |
| Page load metric | [Value] | [Target] | [Source] |
| Database query latency | [Value] | [Target] | [Source] |
| Background job duration | [Value] | [Target] | [Source] |

## 8. Unit Economics

Select relevant business and technical units.

| Unit Metric | Calculation Method | Current Value |
|---|---|---:|
| Cost per active user | Total Cost / Active Users | [Value] |
| Cost per transaction | Total Cost / Transactions | [Value] |
| Cost per API request | Relevant API Cost / API Requests | [Value] |
| Cost per processed job | Processing Cost / Completed Jobs | [Value] |
| Cost per GB stored | Storage Cost / GB Stored | [Value] |

Document any exclusions or limitations in the calculations.

## 9. Identified Inefficiencies

| ID | Identified Issue | Evidence | Impact | Priority |
|---|---|---|---|---|
| 01 | [Issue] | [Evidence] | [Impact] | [Critical / High / Medium / Low] |
| 02 | [Issue] | [Evidence] | [Impact] | [Priority] |
| 03 | [Issue] | [Evidence] | [Impact] | [Priority] |

## 10. Baseline Assumptions and Limitations

**Assumptions:**

- [Assumption 1]
- [Assumption 2]

**Data limitations:**

- [Missing or unreliable data]
- [Measurement limitations]

**Excluded costs:**

- [Excluded item and reason]

## 11. Supporting Evidence

| Evidence ID | Description | Source / Location | Date |
|---|---|---|---|
| EVD-001 | [Billing report] | [Reference] | [Date] |
| EVD-002 | [Monitoring report] | [Reference] | [Date] |
| EVD-003 | [Performance report] | [Reference] | [Date] |

## 12. Review and Approval

| Role | Name | Decision | Date |
|---|---|---|---|
| Prepared By | [Name] | [Submitted] | [Date] |
| Technical Reviewer | [Name] | [Approved / Rejected] | [Date] |
| Cost Owner | [Name] | [Approved / Rejected] | [Date] |
| Final Approver | [Name] | [Approved / Rejected] | [Date] |

## 13. Completion Checklist

- [ ] System and environment information is complete.
- [ ] Measurement period is defined.
- [ ] Cost data is collected.
- [ ] Actual and estimated values are distinguished.
- [ ] Resource utilization is recorded.
- [ ] Performance measurements are recorded.
- [ ] Unit economics are calculated where applicable.
- [ ] Inefficiencies are documented.
- [ ] Evidence references are available.
- [ ] Required reviews are completed.

## 14. Final Baseline Status

**Baseline Status:** [Draft / Under Review / Approved / Rejected]

**Summary:**

[Summarize the current cost and resource position.]

**Next Review Date:** [YYYY-MM-DD]

**Final Comments:**

[Enter comments or follow-up actions.]
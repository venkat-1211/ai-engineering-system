# Capacity Planning and Scaling Assessment Template

**Template ID:** ST14-TPL-008
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Template
**Owner:** [Team / Role]
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

This template establishes a consistent process for evaluating current system capacity, forecasting future resource requirements, and defining scaling strategies.

It helps ensure that applications can handle expected traffic growth and peak workloads while avoiding unnecessary resource allocation and infrastructure expenditure.

## 2. Instructions

1. Define the system and business workload in scope.
2. Collect historical traffic and resource utilization data.
3. Establish current capacity and performance limits.
4. Identify normal, peak, seasonal, and exceptional workloads.
5. Forecast future demand using documented assumptions.
6. Evaluate vertical, horizontal, and application-level scaling options.
7. Define capacity thresholds, alerts, and scaling policies.
8. Document cost, reliability, and operational implications.
9. Obtain required approvals before implementing scaling changes.

Use the following formal validation statuses throughout this template:

- `Passed` — Validation completed successfully and all defined acceptance criteria were met.
- `Failed` — Validation completed and one or more acceptance criteria were not met.
- `Not run` — Validation has not been executed.
- `Blocked` — Validation cannot proceed because of an unresolved dependency, environment issue, or other blocking condition.
- `Requires human approval` — Validation or its outcome requires an authorized human decision before proceeding.

Use `Not Applicable` only for a documented exemption with a clear reason and appropriate approval. Do not use it as a substitute for an unexecuted validation.

Forecasts must distinguish measured historical data from assumptions and estimates. Do not present an unvalidated forecast as a confirmed capacity requirement.

## 3. Assessment Information

| Field | Details |
|---|---|
| Product / System | [Enter name] |
| Service / Module | [Enter name] |
| Environment | [Production / Staging / Other] |
| Hosting Platform | [Enter platform] |
| Assessment Period | [Date range] |
| Planning Horizon | [3 / 6 / 12 / 24 months] |
| Expected Growth Driver | [Users / Transactions / Data / Other] |
| Assessment Owner | [Name / Role] |
| Review Date | [YYYY-MM-DD] |

## 4. Business Workload Profile

| Workload Type | Current Volume | Expected Growth | Peak Period | Business Importance |
|---|---:|---:|---|---|
| Active users | [Value] | [Value] | [Period] | [High/Medium/Low] |
| Concurrent users | [Value] | [Value] | [Period] | [Level] |
| API requests | [Value] | [Value] | [Period] | [Level] |
| Transactions | [Value] | [Value] | [Period] | [Level] |
| Data ingestion | [Value] | [Value] | [Period] | [Level] |
| Background jobs | [Value] | [Value] | [Period] | [Level] |

**Workload characteristics:** [Describe request patterns, batch jobs, read/write mix, and traffic behavior.]

## 5. Historical Demand Analysis

| Measurement Period | Average Traffic | Peak Traffic | CPU Usage | Memory Usage | Error Rate |
|---|---:|---:|---:|---:|---:|
| [Period 1] | [Value] | [Value] | [Value] | [Value] | [Value] |
| [Period 2] | [Value] | [Value] | [Value] | [Value] | [Value] |
| [Period 3] | [Value] | [Value] | [Value] | [Value] | [Value] |

**Data source:** [Monitoring / Analytics / Logs]
**Historical data coverage:** [Duration]
**Known anomalies:** [Describe incidents, campaigns, and unusual events.]

Document the measurement frequency, data completeness, and any gaps in historical observations.

## 6. Current Capacity Inventory

| Component | Current Capacity | Observed Utilization | Maximum Tested Capacity | Constraint |
|---|---:|---:|---:|---|
| Application servers | [Value] | [Value] | [Value] | [Constraint] |
| Database | [Value] | [Value] | [Value] | [Constraint] |
| Cache | [Value] | [Value] | [Value] | [Constraint] |
| Queue workers | [Value] | [Value] | [Value] | [Constraint] |
| Storage | [Value] | [Value] | [Value] | [Constraint] |
| Network | [Value] | [Value] | [Value] | [Constraint] |

## 7. Capacity Limits and Bottlenecks

| Component | Limiting Factor | Current Limit | Observed Failure / Degradation | Evidence |
|---|---|---:|---|---|
| [Component] | [CPU / Memory / I/O / Connections] | [Value] | [Details] | [Reference] |
| [Component] | [Factor] | [Value] | [Details] | [Reference] |

Consider:

- Application concurrency.
- Database connections and query throughput.
- Queue processing rate and backlog.
- Cache capacity and hit ratio.
- Storage throughput and capacity.
- Network bandwidth.
- Third-party service quotas.
- Rate limits and API quotas.
- Single points of failure.

For each identified bottleneck, record whether it is confirmed by measurements or remains a hypothesis requiring further investigation.

## 8. Demand Forecast

| Forecast Period | Expected Users | Expected Requests / Transactions | Estimated Compute | Estimated Storage |
|---|---:|---:|---:|---:|
| Current | [Value] | [Value] | [Value] | [Value] |
| 3 months | [Value] | [Value] | [Value] | [Value] |
| 6 months | [Value] | [Value] | [Value] | [Value] |
| 12 months | [Value] | [Value] | [Value] | [Value] |
| 24 months | [Value] | [Value] | [Value] | [Value] |

### Forecast Assumptions

- Expected user growth: [Percentage / Rationale]
- Expected request growth: [Percentage / Rationale]
- Average workload per user: [Value]
- Seasonal traffic factor: [Value]
- Data growth rate: [Value]
- Planned product changes: [Details]

Forecasts should include uncertainty ranges when the underlying demand assumptions are uncertain.

**Forecasting method:** [Historical trend / Growth model / Business projection / Other]

**Forecast confidence:** [High / Medium / Low]

**Forecast owner:** [Name / Role]

**Forecast review date:** [YYYY-MM-DD]

## 9. Scaling Strategy Assessment

| Scaling Approach | Applicable Component | Benefits | Limitations | Recommendation |
|---|---|---|---|---|
| Vertical scaling | [Component] | [Benefits] | [Limitations] | [Decision] |
| Horizontal scaling | [Component] | [Benefits] | [Limitations] | [Decision] |
| Autoscaling | [Component] | [Benefits] | [Limitations] | [Decision] |
| Queue-based scaling | [Component] | [Benefits] | [Limitations] | [Decision] |
| Database scaling | [Component] | [Benefits] | [Limitations] | [Decision] |
| Caching | [Component] | [Benefits] | [Limitations] | [Decision] |

## 10. Scaling Policy Definition

| Policy ID | Metric | Scale-Out Threshold | Scale-In Threshold | Cooldown | Minimum / Maximum |
|---|---|---|---|---|---|
| SCALE-001 | [CPU / Queue / Latency] | [Value] | [Value] | [Duration] | [Limits] |
| SCALE-002 | [Metric] | [Value] | [Value] | [Duration] | [Limits] |

Document:

- Minimum and maximum capacity.
- Scale-out and scale-in conditions.
- Cooldown and stabilization periods.
- Scaling schedule, if applicable.
- Metric aggregation period.
- Health checks and readiness requirements.
- Protection against scaling oscillation.
- Manual override and emergency procedures.

**Scaling policy owner:** [Name / Role]

**Policy configuration reference:** [Location]

**Policy validation status:** [Not run]

## 11. Performance and Reliability Targets

| Metric | Current | Target | Maximum Acceptable | Measurement Method |
|---|---:|---:|---:|---|
| p95 latency | [Value] | [Value] | [Value] | [Tool] |
| Throughput | [Value] | [Value] | [Value] | [Tool] |
| Error rate | [Value] | [Value] | [Value] | [Tool] |
| CPU utilization | [Value] | [Value] | [Value] | [Tool] |
| Memory utilization | [Value] | [Value] | [Value] | [Tool] |
| Queue processing delay | [Value] | [Value] | [Value] | [Tool] |
| Availability | [Value] | [Value] | [Value] | [Monitoring] |

## 12. Capacity Testing Plan

Use the formal validation statuses defined in Section 2.

| Test Scenario | Workload | Duration | Expected Result | Status |
|---|---|---|---|---|
| Normal load | [Volume] | [Duration] | [Criteria] | [Not run] |
| Peak load | [Volume] | [Duration] | [Criteria] | [Not run] |
| Stress test | [Volume] | [Duration] | [Criteria] | [Not run] |
| Spike test | [Volume] | [Duration] | [Criteria] | [Not run] |
| Soak test | [Volume] | [Duration] | [Criteria] | [Not run] |
| Scale-out test | [Volume] | [Duration] | [Criteria] | [Not run] |
| Scale-in test | [Volume] | [Duration] | [Criteria] | [Not run] |
| Recovery test | [Scenario] | [Duration] | [Criteria] | [Not run] |

**Test environment:** [Environment]

**Test data reference:** [Location]

**Test execution owner:** [Name / Role]

**Test report reference:** [Location]

## 13. Cost Impact Forecast

| Capacity Scenario | Required Resources | Estimated Monthly Cost | Expected Benefit |
|---|---|---:|---|
| Current capacity | [Resources] | [Amount] | [Benefit] |
| Expected growth | [Resources] | [Amount] | [Benefit] |
| Peak capacity | [Resources] | [Amount] | [Benefit] |
| Conservative forecast | [Resources] | [Amount] | [Benefit] |
| High-growth forecast | [Resources] | [Amount] | [Benefit] |

**Currency:** [Currency]
**Pricing source:** [Reference]
**Pricing date:** [Date]

**Cost assumptions:** [Workload, utilization, discounts, commitments, and additional costs]

## 14. Risks and Mitigations

| Risk ID | Risk | Impact | Mitigation | Owner |
|---|---|---|---|---|
| RSK-001 | Scaling fails during peak load | [Impact] | [Mitigation] | [Owner] |
| RSK-002 | Unexpected infrastructure cost | [Impact] | [Mitigation] | [Owner] |
| RSK-003 | Scaling causes service instability | [Impact] | [Mitigation] | [Owner] |

## 15. Operational Readiness

Use the formal validation statuses defined in Section 2.

| Requirement | Responsible Team | Evidence | Status |
|---|---|---|---|
| Scaling alerts | [Team] | [Reference] | [Not run] |
| Capacity dashboards | [Team] | [Reference] | [Not run] |
| Runbooks | [Team] | [Reference] | [Not run] |
| Incident escalation | [Team] | [Reference] | [Not run] |
| Cost alerts | [Team] | [Reference] | [Not run] |
| Recovery procedures | [Team] | [Reference] | [Not run] |

**Operational readiness reviewer:** [Name / Role]

**Readiness review date:** [YYYY-MM-DD]

## 16. Risks, Assumptions, and Limitations

### Risks
- [Enter risks.]

### Assumptions
- [Enter forecasting assumptions.]

### Limitations
- [Enter limitations.]

### Outstanding Questions
- [Enter unresolved questions.]

## 17. Evidence References

| Evidence ID | Evidence Type | Location / Reference | Date | Owner |
|---|---|---|---|---|
| EVD-001 | Historical traffic report | [Reference] | [Date] | [Owner] |
| EVD-002 | Capacity test report | [Reference] | [Date] | [Owner] |
| EVD-003 | Cost forecast | [Reference] | [Date] | [Owner] |

Evidence must be traceable to its source, collection period, environment, and relevant assessment finding. Protect credentials, personal data, and other sensitive information in evidence artifacts.

## 18. Review and Approval

| Role | Reviewer | Decision | Comments | Date |
|---|---|---|---|---|
| Architecture Lead | [Name] | [Pending] | [Comments] | [Date] |
| Infrastructure Lead | [Name] | [Pending] | [Comments] | [Date] |
| Application Owner | [Name] | [Pending] | [Comments] | [Date] |
| Finance Representative | [Name] | [Pending] | [Comments] | [Date] |

Approval decision values such as `Pending`, `Approved`, and `Rejected` represent governance decisions. They are not formal validation results.

## 19. Completion Checklist

- [ ] Workload scope documented.
- [ ] Historical demand data collected.
- [ ] Current capacity inventory completed.
- [ ] Bottlenecks and capacity limits identified.
- [ ] Demand forecast documented.
- [ ] Scaling options evaluated.
- [ ] Scaling policies defined.
- [ ] Performance targets established.
- [ ] Capacity testing plan documented.
- [ ] Cost forecast completed.
- [ ] Operational readiness reviewed.
- [ ] Required approvals obtained.

## 20. Final Assessment Status

**Assessment Status:** [Not Started / In Progress / Under Review / Approved / Rejected / Completed]

**Recommended Scaling Strategy:** [Strategy]

**Planning Horizon:** [Duration]

**Key Capacity Risks:** [Summary]

**Recommended Next Action:** [Action]

**Completion Date:** [YYYY-MM-DD]

---

**Document Control:** Capacity forecasts and scaling policies must be reviewed when workload patterns, architecture, business demand, or infrastructure pricing materially change.
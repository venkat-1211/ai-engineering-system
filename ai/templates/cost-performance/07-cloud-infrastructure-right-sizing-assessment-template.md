# Cloud Infrastructure Right-Sizing Assessment Template

**Template ID:** ST14-TPL-007
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Template
**Owner:** [Team / Role]
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

This template provides a standardized approach to evaluating cloud infrastructure utilization and identifying safe right-sizing opportunities.

It helps engineering and operations teams reduce unnecessary infrastructure expenditure while maintaining application performance, availability, security, and recovery requirements.

## 2. Instructions

1. Identify cloud accounts, subscriptions, projects, and environments in scope.
2. Inventory infrastructure resources and their current configurations.
3. Collect utilization and billing data over a representative period.
4. Identify over-provisioned, under-utilized, idle, and incorrectly configured resources.
5. Evaluate right-sizing options and operational risks.
6. Estimate cost impact using current pricing evidence.
7. Document implementation, monitoring, and rollback plans.
8. Obtain required approvals before making changes.

Do not reduce resource capacity based only on a short period of low utilization.

Use the following formal validation statuses throughout this template:

- `Passed` — Validation completed successfully and all defined acceptance criteria were met.
- `Failed` — Validation completed and one or more acceptance criteria were not met.
- `Not run` — Validation has not been executed.
- `Blocked` — Validation cannot proceed because of an unresolved dependency, environment issue, or other blocking condition.
- `Requires human approval` — Validation or its outcome requires an authorized human decision before proceeding.

Use `Not Applicable` only for a documented exemption with a clear reason and appropriate approval. Do not use it as a substitute for an unexecuted validation.

## 3. Assessment Information

| Field | Details |
|---|---|
| Project / Product | [Enter project name] |
| Cloud Provider | [AWS / Azure / GCP / Other] |
| Cloud Account / Subscription | [Identifier or approved alias] |
| Environment | [Production / Staging / Development] |
| Region | [Enter region] |
| Assessment Period | [Start date – End date] |
| Assessment Owner | [Name / Role] |
| Finance Reviewer | [Name / Role] |
| Technical Reviewer | [Name / Role] |

## 4. Infrastructure Inventory

| Resource ID / Name | Resource Type | Region | Environment | Current Configuration | Monthly Cost |
|---|---|---|---|---|---:|
| [Resource] | [VM / DB / Storage / Network] | [Region] | [Environment] | [Configuration] | [Value] |
| [Resource] | [Type] | [Region] | [Environment] | [Configuration] | [Value] |

Include applicable resources such as:

- Virtual machines and compute instances.
- Containers and orchestration clusters.
- Managed databases.
- Object and block storage.
- Load balancers.
- Networking and data transfer.
- Serverless services.
- Backup and disaster recovery resources.
- Monitoring and logging services.

## 5. Resource Utilization Baseline

| Resource | CPU Average / Peak | Memory Average / Peak | Storage Usage | Network Utilization | Observation |
|---|---:|---:|---:|---:|---|
| [Resource] | [Value] | [Value] | [Value] | [Value] | [Observation] |
| [Resource] | [Value] | [Value] | [Value] | [Value] | [Observation] |

**Measurement period:** [Enter period]
**Monitoring source:** [Cloud monitoring / APM / Other]
**Peak workload period:** [Enter details]
**Known seasonal variation:** [Enter details]

Document data completeness, sampling intervals, missing measurements, and any known monitoring limitations.

## 6. Resource Efficiency Assessment

| Assessment Area | Current State | Finding | Evidence | Priority |
|---|---|---|---|---|
| Compute sizing | [Details] | [Finding] | [Reference] | [Priority] |
| Memory allocation | [Details] | [Finding] | [Reference] | [Priority] |
| Storage allocation | [Details] | [Finding] | [Reference] | [Priority] |
| Database capacity | [Details] | [Finding] | [Reference] | [Priority] |
| Idle resources | [Details] | [Finding] | [Reference] | [Priority] |
| Network resources | [Details] | [Finding] | [Reference] | [Priority] |
| Backup retention | [Details] | [Finding] | [Reference] | [Priority] |
| Monitoring overhead | [Details] | [Finding] | [Reference] | [Priority] |

## 7. Right-Sizing Opportunities

| Opportunity ID | Resource | Current Size | Proposed Size | Evidence | Expected Benefit |
|---|---|---|---|---|---|
| RS-001 | [Resource] | [Current] | [Proposed] | [Utilization data] | [Benefit] |
| RS-002 | [Resource] | [Current] | [Proposed] | [Utilization data] | [Benefit] |

Evaluate:

- Instance family and generation suitability.
- CPU and memory allocation.
- Storage capacity and performance tier.
- Database instance sizing.
- Container requests and limits.
- Autoscaling configuration.
- Idle and orphaned resources.
- Development and test environment schedules.
- Reserved capacity or commitment options.
- Storage lifecycle and retention policies.

For every proposed change, document the utilization evidence, expected workload demand, safety margin, and any relevant provider-specific constraints.

## 8. Cost Analysis

| Resource | Current Monthly Cost | Proposed Monthly Cost | Estimated Monthly Savings | Pricing Source |
|---|---:|---:|---:|---|
| [Resource] | [Value] | [Value] | [Value] | [Reference] |
| [Resource] | [Value] | [Value] | [Value] | [Reference] |
| **Total** | **[Value]** | **[Value]** | **[Value]** | |

**Currency:** [USD / INR / Other]
**Pricing date:** [YYYY-MM-DD]
**Billing period:** [Monthly / Annual]
**Cost assumptions:** [Enter assumptions]

Estimated savings must account for licensing, storage, data transfer, support, commitments, and any additional service costs where applicable.

Document whether cost estimates include applicable taxes, discounts, credits, and one-time migration or implementation expenses.

## 9. Performance and Availability Impact

| Proposed Change | Potential Impact | Affected Service | Required Safeguard | Acceptance Criteria |
|---|---|---|---|---|
| [Change] | [Impact] | [Service] | [Safeguard] | [Criteria] |

Evaluate:

- CPU and memory headroom.
- Peak traffic capacity.
- Service-level objectives.
- Availability zones and redundancy.
- Failover behavior.
- Recovery time and recovery point objectives.
- Workload growth.
- Deployment and maintenance windows.

Do not approve a right-sizing change if its expected capacity falls below documented peak workload requirements or required operational safety margins.

## 10. Risk Assessment

| Risk ID | Risk Description | Probability | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| RSK-001 | [Risk] | [Low/Medium/High] | [Level] | [Mitigation] | [Owner] |
| RSK-002 | [Risk] | [Level] | [Level] | [Mitigation] | [Owner] |

## 11. Implementation Plan

| Step | Implementation Activity | Owner | Planned Date | Rollback Method |
|---|---|---|---|---|
| 1 | Capture current configuration | [Owner] | [Date] | [Reference backup] |
| 2 | Prepare change | [Owner] | [Date] | [Rollback] |
| 3 | Apply approved configuration | [Owner] | [Date] | [Rollback] |
| 4 | Validate application behavior | [Owner] | [Date] | [Rollback] |
| 5 | Monitor resource utilization | [Owner] | [Date] | [Rollback] |

Record the approved change request, implementation window, affected services, and communication requirements before execution.

## 12. Validation and Monitoring

Use the formal validation statuses defined in Section 2.

| Metric | Baseline | Acceptance Threshold | Monitoring Source | Result |
|---|---:|---:|---|---|
| CPU utilization | [Value] | [Threshold] | [Source] | [Not run] |
| Memory utilization | [Value] | [Threshold] | [Source] | [Not run] |
| Response time | [Value] | [Threshold] | [Source] | [Not run] |
| Error rate | [Value] | [Threshold] | [Source] | [Not run] |
| Availability | [Value] | [Threshold] | [Source] | [Not run] |
| Monthly cost | [Value] | [Threshold] | [Billing] | [Not run] |

Define monitoring duration and escalation thresholds before implementing changes.

**Validation environment:** [Environment]
**Validation period:** [Start and end time]
**Validation owner:** [Name / Role]
**Evidence reference:** [Test run / Monitoring report]

Record actual measurements and compare them against approved acceptance thresholds.

## 13. Rollback and Recovery Plan

**Rollback trigger:** [Define measurable trigger.]

**Rollback owner:** [Name / Role]

**Previous configuration reference:** [Location]

**Rollback procedure:** [Steps]

**Recovery validation:** [Required tests]

**Communication plan:** [Affected teams and stakeholders]

**Rollback validation status:** [Not run]

Rollback readiness must be demonstrated before a production infrastructure change. Record the evidence supporting recovery validation.

## 14. Before-and-After Cost Results

| Measure | Before | After | Difference |
|---|---:|---:|---:|
| Monthly compute cost | [Value] | [Value] | [Value] |
| Monthly database cost | [Value] | [Value] | [Value] |
| Monthly storage cost | [Value] | [Value] | [Value] |
| Monthly network cost | [Value] | [Value] | [Value] |
| Total monthly cost | [Value] | [Value] | [Value] |

**Actual savings confirmation source:** [Billing report / Cost explorer / Other]

**Actual savings validation status:** [Not run]

**Comparison period:** [Before and after billing periods]

**Cost normalization assumptions:** [Workload, usage, pricing, discounts, and other relevant adjustments]

Distinguish estimated savings from actual savings confirmed through billing evidence. Ensure before-and-after comparisons use sufficiently comparable periods and workload conditions.

## 15. Risks, Assumptions, and Limitations

### Risks
- [Enter risks.]

### Assumptions
- [Enter assumptions.]

### Limitations
- [Enter limitations.]

### Outstanding Questions
- [Enter questions.]

## 16. Evidence References

| Evidence ID | Evidence Type | Reference | Date | Owner |
|---|---|---|---|---|
| EVD-001 | Utilization report | [Location] | [Date] | [Owner] |
| EVD-002 | Billing report | [Location] | [Date] | [Owner] |
| EVD-003 | Architecture diagram | [Location] | [Date] | [Owner] |

Evidence must be traceable to its source, collection period, environment, and relevant assessment finding. Protect credentials, personal data, and other sensitive information in evidence artifacts.

## 17. Review and Approval

| Role | Reviewer | Decision | Comments | Date |
|---|---|---|---|---|
| Cloud / Infrastructure Lead | [Name] | [Pending] | [Comments] | [Date] |
| Application Owner | [Name] | [Pending] | [Comments] | [Date] |
| Finance Representative | [Name] | [Pending] | [Comments] | [Date] |
| Operations Lead | [Name] | [Pending] | [Comments] | [Date] |

Approval decision values such as `Pending`, `Approved`, and `Rejected` represent governance decisions. They are not formal validation results.

## 18. Completion Checklist

- [ ] Cloud resource inventory completed.
- [ ] Representative utilization data collected.
- [ ] Current resource configurations documented.
- [ ] Right-sizing opportunities identified.
- [ ] Cost estimates supported by pricing evidence.
- [ ] Performance and availability impact reviewed.
- [ ] Risks and mitigations documented.
- [ ] Implementation and rollback plans prepared.
- [ ] Required approvals obtained.
- [ ] Post-change monitoring completed.
- [ ] Actual cost and performance results recorded.

## 19. Final Assessment Status

**Assessment Status:** [Not Started / In Progress / Under Review / Approved / Rejected / Completed]

**Estimated Monthly Savings:** [Amount and Currency]

**Actual Monthly Savings:** [Amount and Currency / Pending]

**Outstanding Risks:** [Summary]

**Recommended Next Action:** [Action]

**Completion Date:** [YYYY-MM-DD]

---

**Document Control:** All infrastructure changes must follow approved change-management, security, and operational procedures. Cost savings must never override required reliability, security, or capacity controls.
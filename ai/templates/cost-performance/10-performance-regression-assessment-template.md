# Performance Regression Assessment Template

**Template ID:** ST14-TPL-010
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Template
**Owner:** [Team / Role]
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

This template provides a consistent process for detecting, investigating, measuring, and resolving performance regressions introduced by application changes, infrastructure modifications, configuration updates, or dependency upgrades.

It ensures that performance-impacting changes are evaluated against established baselines and acceptance criteria before being approved for release.

## 2. Instructions

1. Identify the release, change, or deployment under assessment.
2. Establish the pre-change performance baseline.
3. Collect post-change measurements under comparable conditions.
4. Identify metrics that have degraded beyond accepted thresholds.
5. Investigate possible causes and affected components.
6. Assess customer, operational, and financial impact.
7. Define corrective actions and release decisions.
8. Validate fixes and document final results.
9. Obtain the required release and engineering approvals.
10. Use the approved formal result statuses consistently for all verification outcomes.
11. Retain supporting evidence for completed assessments and explain any failed, blocked, or unexecuted validation.

Use the following formal validation statuses throughout this template:

- `Passed` — Validation completed successfully and all defined acceptance criteria were met.
- `Failed` — Validation completed and one or more acceptance criteria were not met.
- `Not run` — Validation has not been executed.
- `Blocked` — Validation cannot proceed because of an unresolved dependency, environment issue, or other blocking condition.
- `Requires human approval` — Validation or its outcome requires an authorized human decision before proceeding.

Use `Not Applicable` only when a metric or validation item genuinely falls outside the approved assessment scope. Record the justification and obtain authorization from the designated approver. Do not use it to hide missing measurements, incomplete testing, or unexecuted validation.

Workflow values such as `Pending`, `In Progress`, `Approved`, `Rejected`, and `Completed` are not formal validation result statuses.

## 3. Assessment Information

| Field | Details |
|---|---|
| Assessment ID | [PERF-REG-YYYY-NNN] |
| Project / Product | [Enter name] |
| Application / Service | [Enter name] |
| Release Version | [Version] |
| Previous Version | [Version] |
| Deployment Date | [YYYY-MM-DD] |
| Environment | [Staging / Production / Other] |
| Assessment Owner | [Name / Role] |
| Development Lead | [Name / Role] |
| Release Manager | [Name / Role] |

## 4. Change Information

| Field | Details |
|---|---|
| Change / Release ID | [Identifier] |
| Change Description | [Summary] |
| Change Type | [Code / Database / Infrastructure / Configuration / Dependency] |
| Affected Modules | [Modules] |
| Database Changes | [Yes / No / Details] |
| Infrastructure Changes | [Yes / No / Details] |
| Dependency Changes | [Yes / No / Details] |
| Feature Flags Changed | [Yes / No / Details] |
| Rollback Available | [Yes / No] |

## 5. Performance Baseline

Record the baseline using a known version, controlled environment, and documented workload.

| Metric | Baseline Value | Acceptance Threshold | Measurement Tool |
|---|---:|---:|---|
| Average response time | [Value] | [Threshold] | [Tool] |
| p50 latency | [Value] | [Threshold] | [Tool] |
| p95 latency | [Value] | [Threshold] | [Tool] |
| p99 latency | [Value] | [Threshold] | [Tool] |
| Throughput | [Value] | [Threshold] | [Tool] |
| Error rate | [Value] | [Threshold] | [Tool] |
| CPU utilization | [Value] | [Threshold] | [Tool] |
| Memory utilization | [Value] | [Threshold] | [Tool] |
| Database query time | [Value] | [Threshold] | [Tool] |
| Infrastructure cost per workload unit | [Value] | [Threshold] | [Tool] |

**Baseline version:** [Version]

**Baseline measurement period:** [Period]

**Workload profile:** [Normal / Peak / Stress / Mixed]

**Baseline evidence reference:** [Reference]

## 6. Post-Change Measurements

| Metric | Baseline | Post-Change | Difference | Regression Threshold | Result Status |
|---|---:|---:|---:|---:|---|
| Average response time | [Value] | [Value] | [Value] | [Threshold] | [Not run] |
| p95 latency | [Value] | [Value] | [Value] | [Threshold] | [Not run] |
| p99 latency | [Value] | [Value] | [Value] | [Threshold] | [Not run] |
| Throughput | [Value] | [Value] | [Value] | [Threshold] | [Not run] |
| Error rate | [Value] | [Value] | [Value] | [Threshold] | [Not run] |
| CPU utilization | [Value] | [Value] | [Value] | [Threshold] | [Not run] |
| Memory utilization | [Value] | [Value] | [Value] | [Threshold] | [Not run] |
| Database query time | [Value] | [Value] | [Value] | [Threshold] | [Not run] |
| Cost per workload unit | [Value] | [Value] | [Value] | [Threshold] | [Not run] |

**Comparison validity:** [Explain whether environment, data, workload, and measurement conditions were comparable.]

Use one of the approved formal result statuses for each metric:

- `Passed`
- `Failed`
- `Not run`
- `Blocked`
- `Requires human approval`

Use `Not Applicable` only when a metric genuinely falls outside the approved assessment scope. Document the justification and obtain authorization from the designated approver. Do not use it as a substitute for missing measurements or incomplete validation.

Every exemption must have a documented justification, an identified assessment-scope reason, and approval evidence from the designated approver. An exemption is not a Passed validation result and must not be included in the Passed count.

## 7. Regression Classification

| Classification | Description | Selected |
|---|---|---|
| Critical | Severe degradation affecting core service operation or critical SLOs | [Yes/No] |
| High | Significant degradation with major user or operational impact | [Yes/No] |
| Medium | Measurable degradation with limited impact | [Yes/No] |
| Low | Minor degradation within acceptable operational tolerance | [Yes/No] |
| No Regression | No meaningful degradation identified | [Yes/No] |
| Inconclusive | Insufficient or unreliable evidence | [Yes/No] |

**Classification rationale:** [Explain the selected classification.]

## 8. Affected Components

| Component | Observed Regression | User / System Impact | Evidence |
|---|---|---|---|
| Frontend | [Details] | [Impact] | [Reference] |
| API / Backend | [Details] | [Impact] | [Reference] |
| Database | [Details] | [Impact] | [Reference] |
| Cache | [Details] | [Impact] | [Reference] |
| Queue / Worker | [Details] | [Impact] | [Reference] |
| Infrastructure | [Details] | [Impact] | [Reference] |
| External dependency | [Details] | [Impact] | [Reference] |

## 9. Root Cause Investigation

| Investigation Area | Finding | Evidence | Conclusion |
|---|---|---|---|
| Code changes | [Finding] | [Reference] | [Conclusion] |
| Query changes | [Finding] | [Reference] | [Conclusion] |
| Dependency upgrades | [Finding] | [Reference] | [Conclusion] |
| Configuration changes | [Finding] | [Reference] | [Conclusion] |
| Resource limits | [Finding] | [Reference] | [Conclusion] |
| Traffic / workload changes | [Finding] | [Reference] | [Conclusion] |
| External services | [Finding] | [Reference] | [Conclusion] |

**Confirmed root cause:** [Description]

**Contributing factors:** [Description]

**Unconfirmed hypotheses:** [Description]

## 10. Business and Operational Impact

| Impact Area | Assessment | Evidence |
|---|---|---|
| User experience | [Impact] | [Reference] |
| Business transactions | [Impact] | [Reference] |
| Service availability | [Impact] | [Reference] |
| SLO / SLA compliance | [Impact] | [Reference] |
| Infrastructure consumption | [Impact] | [Reference] |
| Operating cost | [Impact] | [Reference] |
| Support / incident volume | [Impact] | [Reference] |

## 11. Corrective Action Plan

| Action ID | Corrective Action | Owner | Target Date | Priority | Status |
|---|---|---|---|---|---|
| FIX-001 | [Action] | [Owner] | [Date] | [Priority] | [Pending] |
| FIX-002 | [Action] | [Owner] | [Date] | [Priority] | [Pending] |

Corrective action `Status` is a workflow tracking field. It is not a formal verification result status.

## 12. Fix Validation Plan

| Validation Item | Expected Result | Test Method | Result Status | Evidence / Comments |
|---|---|---|---|---|
| Response time | Meets target | [Method] | [Not run] | [Reference] |
| Throughput | Meets target | [Method] | [Not run] | [Reference] |
| Error rate | Within threshold | [Method] | [Not run] | [Reference] |
| Resource utilization | Within threshold | [Method] | [Not run] | [Reference] |
| Database performance | Meets target | [Method] | [Not run] | [Reference] |
| Functional correctness | No regression | [Method] | [Not run] | [Reference] |
| Security behavior | No regression | [Method] | [Not run] | [Reference] |
| Cost efficiency | Within target | [Method] | [Not run] | [Reference] |

Use only these formal result statuses:

- `Passed` — Validation completed and expected results achieved.
- `Failed` — Validation completed but expected results were not achieved.
- `Not run` — Validation has not been executed.
- `Blocked` — Validation cannot proceed because of a technical, environmental, or dependency limitation.
- `Requires human approval` — An authorized human decision is required before the validation result or associated exception can be accepted.

`Not Applicable` may be used only when a validation item genuinely falls outside the approved assessment scope. Every exemption must include a documented justification, an identified scope reason, and approval evidence from the designated approver. An exemption is not a Passed validation result and must not be included in the Passed count. Do not use an exemption to hide missing evidence, incomplete testing, or unexecuted validation.

## 13. Release Decision

| Decision | Conditions | Selected |
|---|---|---|
| Approve | All required performance criteria satisfied | [Yes/No] |
| Approve with Conditions | Remaining risks explicitly accepted and controlled | [Yes/No] |
| Hold Release | Additional investigation or fixes required | [Yes/No] |
| Rollback | Deployed change must be reverted | [Yes/No] |

**Decision rationale:** [Explain the decision.]

**Accepted risks:** [List risks and authorized acceptance.]

**Decision owner:** [Name / Role]

**Decision date:** [YYYY-MM-DD]

A release decision must not override failed or unexecuted mandatory validation. Any exception requires documented risk assessment and authorized human approval.

## 14. Rollback Plan

**Rollback trigger:** [Measurable condition]

**Rollback owner:** [Name / Role]

**Rollback procedure:** [Steps]

**Previous release reference:** [Version / Artifact]

**Data compatibility considerations:** [Details]

**Post-rollback verification:** [Required tests]

## 15. Regression Prevention Controls

| Preventive Control | Required Implementation | Owner | Target Date | Status |
|---|---|---|---|---|
| Automated performance tests | [Details] | [Owner] | [Date] | [Pending] |
| Performance budgets | [Details] | [Owner] | [Date] | [Pending] |
| Deployment monitoring | [Details] | [Owner] | [Date] | [Pending] |
| Regression alerts | [Details] | [Owner] | [Date] | [Pending] |
| Load testing | [Details] | [Owner] | [Date] | [Pending] |
| Release gate | [Details] | [Owner] | [Date] | [Pending] |

Preventive control `Status` is a workflow tracking field. It is not a formal verification result status.

## 16. Evidence References

| Evidence ID | Evidence Type | Reference | Collection Date | Owner |
|---|---|---|---|---|
| EVD-001 | Baseline report | [Reference] | [Date] | [Owner] |
| EVD-002 | Post-change report | [Reference] | [Date] | [Owner] |
| EVD-003 | APM trace / logs | [Reference] | [Date] | [Owner] |
| EVD-004 | Load test report | [Reference] | [Date] | [Owner] |
| EVD-005 | Change / deployment record | [Reference] | [Date] | [Owner] |

## 17. Risks, Assumptions, and Limitations

### Risks
- [Enter risks.]

### Assumptions
- [Enter assumptions.]

### Limitations
- [Enter limitations.]

### Outstanding Questions
- [Enter questions.]

## 18. Review and Approval

| Role | Reviewer | Decision | Comments | Date |
|---|---|---|---|---|
| Development Lead | [Name] | [Pending] | [Comments] | [Date] |
| QA / Performance Engineer | [Name] | [Pending] | [Comments] | [Date] |
| Operations Lead | [Name] | [Pending] | [Comments] | [Date] |
| Release Manager | [Name] | [Pending] | [Comments] | [Date] |

## 19. Completion Checklist

- [ ] Release and change information documented.
- [ ] Pre-change baseline recorded.
- [ ] Post-change measurements collected.
- [ ] Comparison conditions reviewed.
- [ ] Regression classification completed.
- [ ] Affected components identified.
- [ ] Root cause investigated.
- [ ] Business and operational impact assessed.
- [ ] Corrective actions assigned.
- [ ] Fix validation completed.
- [ ] Release decision documented.
- [ ] Rollback plan verified.
- [ ] Preventive controls identified.
- [ ] Required approvals obtained.

## 20. Final Assessment Status

**Assessment Status:** [Not Started / In Progress / Under Review / Approved / Rejected / Completed]

**Regression Classification:** [Critical / High / Medium / Low / None / Inconclusive]

**Release Decision:** [Approved / Approved with Conditions / Hold / Rollback]

**Confirmed Root Cause:** [Summary]

**Outstanding Actions:** [Summary]

**Final Reviewer:** [Name / Role]

**Completion Date:** [YYYY-MM-DD]

---

**Document Control:** Performance regression assessments must use comparable measurement conditions, retain supporting evidence, and follow the approved release and change-management process. A release must not be marked as performance-approved when required acceptance criteria remain unverified.
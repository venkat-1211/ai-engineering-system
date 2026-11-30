# Cloud Infrastructure Optimization Checklist

**Checklist ID:** ST14-CHK-004
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Draft
**Owner:** [Team / Role]
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

This checklist verifies that cloud and hosting infrastructure is reviewed for cost efficiency, utilization, capacity, availability, and operational performance.

It helps identify unnecessary expenditure, inefficient resource configurations, unused services, and opportunities for infrastructure improvement.

## 2. Instructions

- Complete this checklist during infrastructure assessments and periodic optimization reviews.
- Use billing reports and utilization data as evidence.
- Evaluate production and non-production environments separately.
- Review reliability, availability, and security before recommending resource reductions.
- Record proposed changes and rollback requirements.
- Mark each applicable verification item using one of the approved result statuses: `Passed`, `Failed`, `Not run`, `Blocked`, or `Requires human approval`.
- Use `Not Applicable` only when a requirement genuinely does not apply and the reason is documented.
- Provide supporting evidence for items marked `Passed`.
- Mark items that have not yet been assessed as `Not run`.
- Mark items that cannot be assessed because of a technical, environmental, or dependency limitation as `Blocked`.
- Use `Requires human approval` when an authorized human decision is required before proceeding.
- Obtain required approvals before implementing infrastructure changes.

## 3. Infrastructure Information

| Field | Details |
|---|---|
| Project / Product | [Enter name] |
| Cloud Provider | [Provider] |
| Account / Subscription | [Approved identifier] |
| Region | [Region] |
| Environment | [Production / Staging / Development] |
| Assessment Period | [Date Range] |
| Infrastructure Owner | [Name / Role] |
| Review Date | [YYYY-MM-DD] |

## 4. Checklist Status

| Status | Meaning |
|---|---|
| Passed | Requirement completed and supporting evidence verified |
| Failed | Requirement assessed but not satisfied |
| Not run | Requirement has not yet been assessed or tested |
| Blocked | Assessment cannot proceed because of a technical, environmental, or dependency limitation |
| Requires human approval | Assessment or decision requires an authorized human approval before proceeding |
| Not Applicable | Requirement genuinely does not apply; documented justification is mandatory |

`Not Applicable` is an exemption classification, not a verification result. Do not use it to hide missing infrastructure evidence, unassessed resources, or unresolved risks.

## 5. Compute Optimization

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Compute resource inventory completed | All relevant resources listed | [Not run] | [Reference] |
| 2 | CPU utilization reviewed | Average and peak usage available | [Not run] | [Reference] |
| 3 | Memory utilization reviewed | Average and peak usage available | [Not run] | [Reference] |
| 4 | Instance sizing evaluated | Configuration justified by workload | [Not run] | [Reference] |
| 5 | Idle compute resources identified | Unnecessary resources investigated | [Not run] | [Reference] |
| 6 | Oversized resources identified | Right-sizing opportunities documented | [Not run] | [Reference] |
| 7 | Autoscaling configuration reviewed | Scaling policies match workload requirements | [Not run] | [Reference] |
| 8 | Container resource requests reviewed | Resource requests are evidence-based | [Not run] | [Reference] |
| 9 | Container resource limits reviewed | Limits avoid unnecessary throttling and instability | [Not run] | [Reference] |
| 10 | Non-production schedules reviewed | Unneeded capacity can be safely stopped where appropriate | [Not run] | [Reference] |

## 6. Storage Optimization

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Storage inventory completed | Storage services and volumes documented | [Not run] | [Reference] |
| 2 | Actual versus allocated capacity reviewed | Over-allocation identified | [Not run] | [Reference] |
| 3 | Storage performance tier reviewed | Tier matches workload requirements | [Not run] | [Reference] |
| 4 | Unused volumes identified | Orphaned storage investigated | [Not run] | [Reference] |
| 5 | Object storage lifecycle reviewed | Appropriate lifecycle rules defined | [Not run] | [Reference] |
| 6 | Retention policies reviewed | Retention follows business and compliance requirements | [Not run] | [Reference] |
| 7 | Backup storage reviewed | Backup capacity and retention justified | [Not run] | [Reference] |
| 8 | Duplicate data investigated | Unnecessary duplicate storage identified | [Not run] | [Reference] |

## 7. Database Infrastructure Optimization

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Database instance sizing reviewed | Capacity justified by workload | [Not run] | [Reference] |
| 2 | CPU and memory utilization reviewed | Database resources measured | [Not run] | [Reference] |
| 3 | Storage performance reviewed | IOPS and throughput requirements assessed | [Not run] | [Reference] |
| 4 | Connection limits reviewed | Configuration supports expected concurrency | [Not run] | [Reference] |
| 5 | Replication resources reviewed | Replication capacity justified | [Not run] | [Reference] |
| 6 | Backup configuration reviewed | Recovery requirements and costs balanced | [Not run] | [Reference] |
| 7 | Database lifecycle reviewed | Unsupported or unnecessary resources identified | [Not run] | [Reference] |

## 8. Network and Data Transfer Optimization

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Network traffic reviewed | Major traffic patterns understood | [Not run] | [Reference] |
| 2 | Data transfer costs reviewed | Major transfer charges identified | [Not run] | [Reference] |
| 3 | Cross-region traffic assessed | Unnecessary transfers investigated | [Not run] | [Reference] |
| 4 | Load balancer usage reviewed | Resource configuration justified | [Not run] | [Reference] |
| 5 | CDN usage reviewed | Suitable content delivery opportunities identified | [Not run] | [Reference] |
| 6 | Network gateway costs reviewed | Gateway usage and configuration assessed | [Not run] | [Reference] |
| 7 | Private connectivity evaluated | Security and cost requirements considered | [Not run] | [Reference] |

## 9. Reliability and Availability Protection

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Availability requirements documented | Required service availability known | [Not run] | [Reference] |
| 2 | Redundancy reviewed | Required redundancy preserved | [Not run] | [Reference] |
| 3 | Failover configuration tested | Recovery behavior verified | [Not run] | [Reference] |
| 4 | Backup and recovery validated | Recovery procedures tested | [Not run] | [Reference] |
| 5 | Capacity headroom maintained | Adequate peak capacity retained | [Not run] | [Reference] |
| 6 | Single points of failure assessed | Critical weaknesses documented | [Not run] | [Reference] |
| 7 | Rollback strategy defined | Infrastructure changes reversible | [Not run] | [Reference] |

## 10. Infrastructure Security and Governance

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Resource ownership tags reviewed | Ownership is traceable | [Not run] | [Reference] |
| 2 | Access permissions reviewed | Least privilege maintained | [Not run] | [Reference] |
| 3 | Public exposure reviewed | Unnecessary public access removed through approved changes | [Not run] | [Reference] |
| 4 | Encryption settings reviewed | Required encryption maintained | [Not run] | [Reference] |
| 5 | Network security rules reviewed | Access rules remain appropriate | [Not run] | [Reference] |
| 6 | Compliance requirements reviewed | Required controls preserved | [Not run] | [Reference] |
| 7 | Infrastructure changes audited | Change history retained | [Not run] | [Reference] |

## 11. Cost and Resource Impact

| Resource / Service | Current Monthly Cost | Proposed Monthly Cost | Estimated Savings | Risk |
|---|---:|---:|---:|---|
| Compute | [Value] | [Value] | [Value] | [Risk] |
| Storage | [Value] | [Value] | [Value] | [Risk] |
| Database | [Value] | [Value] | [Value] | [Risk] |
| Network | [Value] | [Value] | [Value] | [Risk] |
| Other | [Value] | [Value] | [Value] | [Risk] |
| **Total** | **[Value]** | **[Value]** | **[Value]** | |

## 12. Change Validation

| Validation Item | Expected Result | Evidence | Status |
|---|---|---|---|
| Resource utilization | Within approved thresholds | [Reference] | [Not run] |
| Application performance | No unacceptable degradation | [Reference] | [Not run] |
| Service availability | Meets requirements | [Reference] | [Not run] |
| Security controls | No regression | [Reference] | [Not run] |
| Cost reduction | Verified through billing evidence | [Reference] | [Not run] |
| Recovery readiness | Rollback and recovery verified | [Reference] | [Not run] |

## 13. Findings and Optimization Actions

| Finding ID | Finding | Priority | Recommended Action | Owner | Due Date |
|---|---|---|---|---|---|
| FIND-001 | [Finding] | [Priority] | [Action] | [Owner] | [Date] |
| FIND-002 | [Finding] | [Priority] | [Action] | [Owner] | [Date] |

## 14. Evidence Register

| Evidence ID | Evidence Description | Source / Location | Date | Verified By |
|---|---|---|---|---|
| EVD-001 | Resource inventory | [Reference] | [Date] | [Name] |
| EVD-002 | Utilization report | [Reference] | [Date] | [Name] |
| EVD-003 | Billing report | [Reference] | [Date] | [Name] |
| EVD-004 | Infrastructure change record | [Reference] | [Date] | [Name] |

## 15. Review and Approval

| Role | Reviewer | Decision | Comments | Date |
|---|---|---|---|---|
| Infrastructure Lead | [Name] | [Pending] | [Comments] | [Date] |
| Cloud Architect | [Name] | [Pending] | [Comments] | [Date] |
| Security Reviewer | [Name] | [Pending] | [Comments] | [Date] |
| Engineering Manager | [Name] | [Pending] | [Comments] | [Date] |

## 16. Completion Summary

**Total Checklist Items:** [Number]

**Passed:** [Number]

**Failed:** [Number]

**Not run:** [Number]

**Blocked:** [Number]

**Requires human approval:** [Number]

**Not Applicable:** [Number — include only documented exemptions]

**Identified Optimization Opportunities:** [Number]

**Estimated Monthly Savings:** [Amount and Currency]

**Critical Infrastructure Risks:** [Summary]

Calculate result counts using the actual verification item statuses. Do not count `Not Applicable` exemptions as passed verification items.

## 17. Final Acceptance Criteria

- [ ] Compute resources reviewed.
- [ ] Storage resources reviewed.
- [ ] Database infrastructure reviewed.
- [ ] Network costs and traffic reviewed.
- [ ] Reliability and availability requirements preserved.
- [ ] Security and governance requirements preserved.
- [ ] Cost impact estimated.
- [ ] Implementation and rollback plans documented.
- [ ] Validation evidence collected.
- [ ] Required approvals obtained.

**Final Decision:** [Approved / Rejected / Conditional Approval]

**Approver:** [Name / Role]

**Approval Date:** [YYYY-MM-DD]

---

**Document Control:** Infrastructure optimization must not remove required resilience, security, backup, or recovery capabilities. All approved changes must follow the organization's infrastructure change-management process.
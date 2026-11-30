# Cost and Resource Baseline Checklist

**Checklist ID:** ST14-CHK-001
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Draft
**Owner:** [Team / Role]
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

This checklist verifies that a reliable cost and resource baseline has been established before optimization activities begin.

It ensures that infrastructure expenditure, application resource consumption, workload characteristics, and ownership information are documented using measurable evidence.

## 2. Instructions

- Complete this checklist before starting major cost optimization initiatives.
- Mark each applicable verification item using one of the approved result statuses: `Passed`, `Failed`, `Not run`, `Blocked`, or `Requires human approval`.
- Use `Not Applicable` only when a requirement genuinely does not apply and the reason is documented.
- Provide evidence for completed items.
- Record gaps and assign corrective actions.
- Do not mark an item as `Passed` without supporting evidence.
- Mark items that have not been assessed as `Not run`.
- Mark items that cannot be assessed because of a technical or environmental limitation as `Blocked`.
- Use `Requires human approval` when a verification or decision cannot proceed without an authorized human decision.
- Obtain the required review and approval before finalizing the baseline.

## 3. Project Information

| Field | Details |
|---|---|
| Project / Product | [Enter name] |
| Application / System | [Enter name] |
| Environment | [Production / Staging / Development] |
| Infrastructure Provider | [Provider] |
| Assessment Period | [Start Date – End Date] |
| Assessment Owner | [Name / Role] |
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

`Not Applicable` is an exemption classification, not a verification result. Do not use it to conceal missing evidence or incomplete work.

## 5. Cost Baseline Verification

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Cloud and hosting accounts identified | All relevant accounts documented | [Not run] | [Reference] |
| 2 | Billing period defined | Measurement period recorded | [Not run] | [Reference] |
| 3 | Currency documented | Billing currency confirmed | [Not run] | [Reference] |
| 4 | Monthly infrastructure expenditure recorded | Current expenditure available | [Not run] | [Reference] |
| 5 | Historical billing data collected | Suitable historical period available | [Not run] | [Reference] |
| 6 | Cost by service categorized | Major service costs separated | [Not run] | [Reference] |
| 7 | Cost by environment identified | Production and non-production separated where possible | [Not run] | [Reference] |
| 8 | Shared costs documented | Allocation method recorded | [Not run] | [Reference] |
| 9 | Taxes and additional charges reviewed | Included or explicitly excluded | [Not run] | [Reference] |
| 10 | Pricing assumptions documented | Pricing date and assumptions recorded | [Not run] | [Reference] |

## 6. Infrastructure Resource Inventory

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Compute resources inventoried | Instances, containers, and functions documented | [Not run] | [Reference] |
| 2 | Database resources inventoried | Managed and self-hosted databases documented | [Not run] | [Reference] |
| 3 | Storage resources inventoried | Object, block, and file storage documented | [Not run] | [Reference] |
| 4 | Network resources inventoried | Load balancers, gateways, and transfer services documented | [Not run] | [Reference] |
| 5 | Backup resources inventoried | Backup services and retention identified | [Not run] | [Reference] |
| 6 | Monitoring resources inventoried | Logging and monitoring costs identified | [Not run] | [Reference] |
| 7 | Third-party services inventoried | Relevant external service costs recorded | [Not run] | [Reference] |
| 8 | Resource ownership identified | Responsible team or owner assigned | [Not run] | [Reference] |
| 9 | Resource environment identified | Each resource associated with an environment | [Not run] | [Reference] |
| 10 | Resource configuration recorded | Current size and configuration available | [Not run] | [Reference] |

## 7. Resource Utilization Baseline

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | CPU utilization collected | Average and peak values available | [Not run] | [Reference] |
| 2 | Memory utilization collected | Average and peak values available | [Not run] | [Reference] |
| 3 | Storage utilization collected | Used and allocated capacity recorded | [Not run] | [Reference] |
| 4 | Network utilization collected | Relevant throughput and transfer metrics available | [Not run] | [Reference] |
| 5 | Database utilization collected | Relevant database resource metrics available | [Not run] | [Reference] |
| 6 | Queue utilization collected | Queue depth and processing rates recorded where applicable | [Not run] | [Reference] |
| 7 | Application workload recorded | Request and transaction volumes available | [Not run] | [Reference] |
| 8 | Peak workload periods identified | Peak periods documented | [Not run] | [Reference] |
| 9 | Monitoring coverage reviewed | Critical resources have sufficient monitoring | [Not run] | [Reference] |
| 10 | Measurement period validated | Data represents normal and relevant peak behavior | [Not run] | [Reference] |

## 8. Ownership and Cost Allocation

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Resource ownership defined | Every critical resource has an owner | [Not run] | [Reference] |
| 2 | Cost allocation model documented | Allocation rules are defined | [Not run] | [Reference] |
| 3 | Required resource tags reviewed | Naming and tagging conventions documented | [Not run] | [Reference] |
| 4 | Shared resource allocation reviewed | Fair and explainable allocation method exists | [Not run] | [Reference] |
| 5 | Unallocated expenditure identified | Unassigned costs are reported | [Not run] | [Reference] |

## 9. Baseline Quality Review

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Baseline data is traceable | Source and collection date recorded | [Not run] | [Reference] |
| 2 | Missing data is documented | Data gaps are visible | [Not run] | [Reference] |
| 3 | Abnormal periods are identified | Unusual events are explained | [Not run] | [Reference] |
| 4 | Estimates are distinguished from actual values | No misleading baseline figures | [Not run] | [Reference] |
| 5 | Baseline owner is assigned | Responsible reviewer identified | [Not run] | [Reference] |

## 10. Findings and Corrective Actions

| Finding ID | Gap / Issue | Priority | Corrective Action | Owner | Target Date |
|---|---|---|---|---|---|
| FIND-001 | [Description] | [High/Medium/Low] | [Action] | [Owner] | [Date] |
| FIND-002 | [Description] | [Priority] | [Action] | [Owner] | [Date] |

## 11. Evidence Register

| Evidence ID | Evidence Description | Source / Location | Collection Date | Verified By |
|---|---|---|---|---|
| EVD-001 | Billing report | [Reference] | [Date] | [Name] |
| EVD-002 | Resource inventory | [Reference] | [Date] | [Name] |
| EVD-003 | Utilization dashboard | [Reference] | [Date] | [Name] |
| EVD-004 | Cost allocation report | [Reference] | [Date] | [Name] |

## 12. Review and Approval

| Role | Reviewer | Decision | Comments | Date |
|---|---|---|---|---|
| Infrastructure Lead | [Name] | [Pending] | [Comments] | [Date] |
| Engineering Lead | [Name] | [Pending] | [Comments] | [Date] |
| Finance Reviewer | [Name] | [Pending] | [Comments] | [Date] |

## 13. Completion Summary

**Total Checklist Items:** [Number]

**Passed:** [Number]

**Failed:** [Number]

**Not run:** [Number]

**Blocked:** [Number]

**Requires human approval:** [Number]

**Not Applicable:** [Number — include only documented exemptions]

**Critical Gaps:** [Summary]

**Baseline Status:** [Not Started / In Progress / Ready for Review / Approved / Rejected]

Calculate the result counts using the actual item statuses. Do not count `Not Applicable` exemptions as passed verification items.

## 14. Final Acceptance Criteria

- [ ] Relevant costs are documented.
- [ ] Infrastructure resources are inventoried.
- [ ] Resource utilization is measured.
- [ ] Resource ownership is defined.
- [ ] Cost allocation assumptions are recorded.
- [ ] Baseline evidence is traceable.
- [ ] Data gaps and limitations are documented.
- [ ] Critical findings have assigned owners.
- [ ] Required reviewers have approved the baseline.

**Final Decision:** [Approved / Rejected / Conditional Approval]

**Approver:** [Name / Role]

**Approval Date:** [YYYY-MM-DD]

---

**Document Control:** The approved baseline must be retained as the reference point for future cost and resource optimization comparisons. Significant architecture, workload, or pricing changes may require a refreshed baseline.
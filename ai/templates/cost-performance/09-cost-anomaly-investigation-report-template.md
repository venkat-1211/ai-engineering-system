# Cost Anomaly Investigation Report Template

**Template ID:** ST14-TPL-009
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Template
**Owner:** [Team / Role]
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

This template standardizes the investigation, analysis, resolution, and reporting of unexpected infrastructure, cloud, platform, or application-related cost changes.

It supports timely detection of cost anomalies, evidence-based root cause analysis, financial impact assessment, and preventive controls.

## 2. Instructions

1. Record the anomaly detection details.
2. Confirm the billing period and affected account or service.
3. Compare actual cost against an appropriate baseline.
4. Validate whether the change is expected or unexpected.
5. Identify affected resources, services, teams, and environments.
6. Determine the root cause using billing and operational evidence.
7. Assess financial, technical, and business impact.
8. Define corrective and preventive actions.
9. Track actual cost normalization and close the investigation only after verification.

Use the following formal validation statuses throughout this template:

- `Passed` — Validation completed successfully and all defined acceptance criteria were met.
- `Failed` — Validation completed and one or more acceptance criteria were not met.
- `Not run` — Validation has not been executed.
- `Blocked` — Validation cannot proceed because of an unresolved dependency, environment issue, or other blocking condition.
- `Requires human approval` — Validation or its outcome requires an authorized human decision before proceeding.

Use `Not Applicable` only when a requirement genuinely falls outside the approved assessment scope. Record the justification and obtain authorization from the designated approver. Do not use it as a substitute for an unexecuted validation, missing evidence, or incomplete investigation work.

Incident lifecycle values such as `Open`, `Investigating`, `Mitigating`, `Resolved`, and `Closed` are workflow statuses, not formal validation results.

## 3. Incident Information

| Field | Details |
|---|---|
| Investigation ID | [COST-INC-YYYY-NNN] |
| Anomaly Title | [Enter title] |
| Detection Date | [YYYY-MM-DD] |
| Detection Time | [Time and Time Zone] |
| Reporting Source | [Alert / Finance / Engineer / Other] |
| Cloud / Platform | [Provider] |
| Account / Subscription | [Approved identifier] |
| Environment | [Production / Staging / Development] |
| Investigation Owner | [Name / Role] |
| Incident Severity | [Critical / High / Medium / Low] |
| Investigation Status | [Open / Investigating / Mitigating / Resolved / Closed] |

## 4. Anomaly Description

**Expected Cost:** [Amount and Currency]

**Observed Cost:** [Amount and Currency]

**Unexpected Difference:** [Amount and Currency]

**Percentage Deviation:** [Percentage]

**Affected Billing Period:** [Start – End]

**Detection Method:** [Automated alert / Manual review / Invoice review]

**Description:** [Explain what changed and why it was considered abnormal.]

**Detection threshold:** [Configured threshold or baseline deviation]

**Initial assessment:** [Expected variation / Unexpected anomaly / Requires further investigation]

## 5. Cost Baseline Comparison

| Period | Expected Cost | Actual Cost | Difference | Observation |
|---|---:|---:|---:|---|
| Previous period | [Value] | [Value] | [Value] | [Observation] |
| Current period | [Value] | [Value] | [Value] | [Observation] |
| Same period last month | [Value] | [Value] | [Value] | [Observation] |
| Same period last year | [Value / N/A] | [Value / N/A] | [Value] | [Observation] |

**Baseline methodology:** [Historical average / Budget / Forecast / Other]

**Known seasonal or business events:** [Details]

**Baseline source:** [Billing report / Cost management platform / Other]

**Baseline approval or reference:** [Reference]

## 6. Affected Cost Breakdown

| Service / Resource | Previous Cost | Current Cost | Difference | Percentage Change |
|---|---:|---:|---:|---:|
| Compute | [Value] | [Value] | [Value] | [Value] |
| Database | [Value] | [Value] | [Value] | [Value] |
| Storage | [Value] | [Value] | [Value] | [Value] |
| Network / Data Transfer | [Value] | [Value] | [Value] | [Value] |
| Monitoring / Logging | [Value] | [Value] | [Value] | [Value] |
| Other Services | [Value] | [Value] | [Value] | [Value] |
| **Total** | **[Value]** | **[Value]** | **[Value]** | |

## 7. Investigation Scope

| Scope Area | Included | Details |
|---|---|---|
| Cloud account / subscription | [Yes/No] | [Details] |
| Compute resources | [Yes/No] | [Details] |
| Database resources | [Yes/No] | [Details] |
| Storage resources | [Yes/No] | [Details] |
| Network and data transfer | [Yes/No] | [Details] |
| Logging and monitoring | [Yes/No] | [Details] |
| Third-party services | [Yes/No] | [Details] |
| Application changes | [Yes/No] | [Details] |
| Deployment activity | [Yes/No] | [Details] |

## 8. Potential Cause Assessment

| Potential Cause | Evidence Found | Confirmed? | Investigation Notes |
|---|---|---|---|
| Unexpected traffic growth | [Evidence] | [Yes/No/Unknown] | [Notes] |
| Resource over-provisioning | [Evidence] | [Decision] | [Notes] |
| Idle resources | [Evidence] | [Decision] | [Notes] |
| Data transfer increase | [Evidence] | [Decision] | [Notes] |
| Storage growth | [Evidence] | [Decision] | [Notes] |
| Logging volume increase | [Evidence] | [Decision] | [Notes] |
| Configuration change | [Evidence] | [Decision] | [Notes] |
| Pricing or billing change | [Evidence] | [Decision] | [Notes] |
| Misconfigured autoscaling | [Evidence] | [Decision] | [Notes] |
| Unauthorized resource usage | [Evidence] | [Decision] | [Notes] |

Distinguish confirmed causes from unconfirmed hypotheses. Do not classify a potential cause as confirmed without supporting evidence.

## 9. Root Cause Analysis

**Confirmed Root Cause:** [Describe the cause.]

**Contributing Factors:** [Describe contributing conditions.]

**Detection Gap:** [Explain why existing controls did not detect the issue earlier.]

**Evidence Supporting Root Cause:** [List evidence references.]

**Unconfirmed Hypotheses:** [List unresolved possibilities.]

**Root Cause Confidence:** [High / Medium / Low]

**Root Cause Review Owner:** [Name / Role]

## 10. Financial Impact Assessment

| Impact Category | Amount | Calculation / Explanation |
|---|---:|---|
| Confirmed excess cost | [Amount] | [Calculation] |
| Estimated continuing cost | [Amount] | [Calculation] |
| Recovery / remediation cost | [Amount] | [Calculation] |
| Potential future exposure | [Amount] | [Calculation] |
| Total estimated impact | [Amount] | [Explanation] |

**Currency:** [Currency]

**Financial impact period:** [Duration]

**Potential refund or credit:** [Amount / Unknown / Not Applicable]

Do not classify estimated or projected exposure as confirmed financial loss.

Identify whether amounts are actual billed costs, estimated costs, forecasts, or potential exposure. Avoid double-counting overlapping financial impact categories.

## 11. Immediate Mitigation

| Action ID | Mitigation Action | Owner | Start Time | Completion Time | Result |
|---|---|---|---|---|---|
| MIT-001 | [Action] | [Owner] | [Time] | [Time] | [Result] |
| MIT-002 | [Action] | [Owner] | [Time] | [Time] | [Result] |

**Mitigation approval:** [Approver]

**Service impact:** [Describe any impact caused by mitigation.]

**Change record:** [Reference]

**Mitigation verification evidence:** [Reference]

## 12. Corrective and Preventive Actions

| Action ID | Action Type | Description | Owner | Target Date | Success Criteria |
|---|---|---|---|---|---|
| CAPA-001 | Corrective | [Action] | [Owner] | [Date] | [Criteria] |
| CAPA-002 | Preventive | [Action] | [Owner] | [Date] | [Criteria] |

Potential controls include:

- Budget thresholds and alerts.
- Service-level cost monitoring.
- Resource tagging and ownership.
- Idle-resource detection.
- Autoscaling guardrails.
- Data transfer monitoring.
- Storage lifecycle policies.
- Usage quotas and spending limits.
- Deployment cost reviews.
- Periodic billing reconciliation.

**Action tracking status:** [Pending / In Progress / Completed / Deferred]

Action tracking values are workflow states, not formal validation results.

## 13. Detection and Alerting Improvements

| Control | Current Configuration | Proposed Configuration | Alert Recipient | Status |
|---|---|---|---|---|
| Budget alert | [Details] | [Details] | [Team] | [Pending] |
| Cost anomaly alert | [Details] | [Details] | [Team] | [Pending] |
| Resource utilization alert | [Details] | [Details] | [Team] | [Pending] |
| Ownership tagging | [Details] | [Details] | [Team] | [Pending] |

**Alert configuration owner:** [Name / Role]

**Alert testing evidence:** [Reference]

**Alert review date:** [YYYY-MM-DD]

The `Status` column tracks configuration work. Use the formal validation statuses in Section 2 when recording the outcome of a completed verification.

## 14. Cost Recovery Verification

Use the formal validation statuses defined in Section 2.

| Verification Item | Expected Result | Actual Result | Evidence | Status |
|---|---|---|---|---|
| Resource usage normalized | [Target] | [Value] | [Reference] | [Not run] |
| Cost trend normalized | [Target] | [Value] | [Reference] | [Not run] |
| Budget alert functioning | [Target] | [Result] | [Reference] | [Not run] |
| Corrective actions completed | [Target] | [Result] | [Reference] | [Not run] |
| No recurring anomaly | [Period] | [Result] | [Reference] | [Not run] |

**Verification period:** [Start and end date]

**Verification owner:** [Name / Role]

**Overall recovery verification status:** [Not run]

Cost recovery must be supported by billing and operational evidence over an appropriate observation period. A temporary reduction in usage alone is not sufficient evidence of sustained recovery.

## 15. Communication and Escalation

| Stakeholder | Notification Required | Notification Date | Summary | Owner |
|---|---|---|---|---|
| Engineering | [Yes/No] | [Date] | [Summary] | [Owner] |
| Finance | [Yes/No] | [Date] | [Summary] | [Owner] |
| Management | [Yes/No] | [Date] | [Summary] | [Owner] |
| Security / Compliance | [Yes/No] | [Date] | [Summary] | [Owner] |

## 16. Lessons Learned

### What happened?
[Summary]

### What worked well?
[Details]

### What did not work well?
[Details]

### What should change?
[Actions]

### Which standards or procedures require updates?
[References]

## 17. Evidence References

| Evidence ID | Evidence Type | Reference | Collection Date | Owner |
|---|---|---|---|---|
| EVD-001 | Billing report | [Reference] | [Date] | [Owner] |
| EVD-002 | Cost alert | [Reference] | [Date] | [Owner] |
| EVD-003 | Resource activity log | [Reference] | [Date] | [Owner] |
| EVD-004 | Incident / change record | [Reference] | [Date] | [Owner] |

Evidence must be traceable to its source, collection period, environment, and relevant investigation finding. Protect credentials, personal data, account identifiers, and other sensitive information in evidence artifacts.

## 18. Review and Approval

| Role | Reviewer | Decision | Comments | Date |
|---|---|---|---|---|
| Cloud / Infrastructure Lead | [Name] | [Pending] | [Comments] | [Date] |
| Finance Representative | [Name] | [Pending] | [Comments] | [Date] |
| Engineering Manager | [Name] | [Pending] | [Comments] | [Date] |
| Incident Owner | [Name] | [Pending] | [Comments] | [Date] |

Approval decision values such as `Pending`, `Approved`, and `Rejected` represent governance decisions. They are not formal validation results.

## 19. Completion Checklist

- [ ] Anomaly recorded and classified.
- [ ] Baseline and actual costs compared.
- [ ] Affected services and resources identified.
- [ ] Investigation evidence collected.
- [ ] Root cause confirmed or limitations documented.
- [ ] Financial impact assessed.
- [ ] Immediate mitigation completed where required.
- [ ] Corrective actions assigned.
- [ ] Preventive controls defined.
- [ ] Cost recovery verified.
- [ ] Stakeholders notified.
- [ ] Required approvals obtained.

## 20. Final Investigation Status

**Investigation Status:** [Open / Investigating / Mitigating / Resolved / Closed]

**Confirmed Root Cause:** [Summary]

**Confirmed Financial Impact:** [Amount and Currency]

**Current Cost Trend:** [Normal / Elevated / Under Monitoring]

**Outstanding Actions:** [Summary]

**Closure Date:** [YYYY-MM-DD]

**Final Reviewer:** [Name / Role]

**Closure Evidence Reference:** [Reference]

---

**Document Control:** Cost anomaly investigations must preserve billing evidence, distinguish confirmed costs from estimates, and document all corrective actions. Closing an investigation requires evidence that the anomaly has been controlled or explicitly accepted as unresolved.
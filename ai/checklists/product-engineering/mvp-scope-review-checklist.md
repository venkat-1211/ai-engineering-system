
# MVP Scope Review Checklist

**Checklist ID:** ST13-CHK-005  
**Stage:** 13 — Product Engineering & Business Requirements  

## 1. Purpose

Use this checklist to review the proposed Minimum Viable Product (MVP) before development planning or implementation authorization.

The objective is to ensure that the MVP is small enough to test its intended hypothesis while retaining the minimum security, privacy, reliability, accessibility, and operational safeguards required for responsible delivery.

An MVP is not permission to release an unsafe or incomplete system.

## 2. Review Information

| Field | Value |
|---|---|
| Product / Project | |
| MVP Version | |
| Review ID | |
| Review Date | |
| Product Owner | |
| Reviewer | |
| Target Release | |
| Review Status | Not Started |

## 3. Hypothesis and Learning Objectives

- [ ] The primary product hypothesis is documented.
- [ ] The target user segment is identified.
- [ ] The problem being tested is clearly stated.
- [ ] The proposed value proposition is documented.
- [ ] Expected learning outcomes are defined.
- [ ] The MVP explains what uncertainty it intends to reduce.
- [ ] Assumptions are explicitly identified.
- [ ] The hypothesis is testable.
- [ ] Success and failure conditions are documented.

## 4. Target Segment and User Problem

- [ ] Primary target users are identified.
- [ ] User needs are documented.
- [ ] The problem is supported by available evidence.
- [ ] The user context is understood.
- [ ] The primary use case is documented.
- [ ] Important user limitations are considered.
- [ ] Out-of-scope user segments are identified where necessary.

## 5. Core Workflow

- [ ] The primary user journey is documented.
- [ ] The essential workflow is identified.
- [ ] Required user actions are described.
- [ ] Expected system responses are described.
- [ ] Important alternative paths are considered.
- [ ] Critical failure scenarios are considered.
- [ ] Dependencies between workflow steps are identified.
- [ ] The workflow can test the intended hypothesis.

## 6. Minimum Capabilities

- [ ] Each proposed capability supports the MVP objective.
- [ ] Essential capabilities are separated from enhancements.
- [ ] Each capability has a clear purpose.
- [ ] Required user roles are identified.
- [ ] Core business rules are documented.
- [ ] Important data requirements are identified.
- [ ] Integration requirements are identified.
- [ ] Acceptance criteria are available for critical capabilities.
- [ ] Unnecessary complexity is excluded.

## 7. Scope Boundaries

### Included Scope

- [ ] Included capabilities are documented.
- [ ] Included workflows are documented.
- [ ] Included user roles are documented.
- [ ] Required integrations are documented.
- [ ] Required operational capabilities are documented.

### Excluded Scope

- [ ] Explicit exclusions are documented.
- [ ] Deferred capabilities are identified.
- [ ] Exclusions have clear reasons.
- [ ] Excluded capabilities do not invalidate the MVP hypothesis.
- [ ] Stakeholders understand the limitations.
- [ ] Deferred items have appropriate tracking references.

## 8. Prioritization

- [ ] Prioritization method is documented.
- [ ] Critical requirements are identified.
- [ ] High-value capabilities are prioritized.
- [ ] Dependencies influence prioritization.
- [ ] Risk influences prioritization.
- [ ] Business value is considered.
- [ ] User impact is considered.
- [ ] Low-value features are excluded or deferred.
- [ ] Prioritization decisions have documented rationale.

## 9. Security, Privacy, and Compliance Guardrails

These safeguards must not be removed merely to reduce MVP scope or delivery time.

- [ ] Authentication requirements are identified where applicable.
- [ ] Authorization requirements are identified.
- [ ] Sensitive data handling is defined.
- [ ] Data access boundaries are considered.
- [ ] Input validation requirements are identified.
- [ ] Secure file handling is considered where applicable.
- [ ] Audit logging requirements are considered.
- [ ] Backup and recovery requirements are considered where applicable.
- [ ] Privacy obligations are identified.
- [ ] Data retention and deletion requirements are considered.
- [ ] Applicable legal and regulatory requirements are identified.
- [ ] Security risks have appropriate mitigation plans.

## 10. Quality and Operational Guardrails

- [ ] Essential reliability expectations are documented.
- [ ] Performance expectations are documented where measurable.
- [ ] Accessibility requirements are considered.
- [ ] Error handling requirements are documented.
- [ ] Monitoring requirements are identified.
- [ ] Logging requirements are identified.
- [ ] Deployment requirements are considered.
- [ ] Support ownership is identified.
- [ ] Known operational limitations are documented.
- [ ] Critical defects have release-blocking criteria.

## 11. Assumptions, Dependencies, and Constraints

- [ ] Business assumptions are documented.
- [ ] Technical dependencies are identified.
- [ ] Third-party dependencies are identified.
- [ ] Resource constraints are documented.
- [ ] Budget constraints are documented where applicable.
- [ ] Schedule constraints are documented.
- [ ] External approval dependencies are identified.
- [ ] Risks have owners or proposed owners.
- [ ] Unresolved dependencies are visible to decision-makers.

## 12. Metrics and Experiment Design

- [ ] Primary success metric is defined.
- [ ] Supporting metrics are identified.
- [ ] Metric definitions are documented.
- [ ] Measurement methods are documented.
- [ ] Baselines are recorded where available.
- [ ] Targets have a documented rationale.
- [ ] Data collection methods are identified.
- [ ] Measurement limitations are documented.
- [ ] Experiment duration or evaluation period is defined where relevant.
- [ ] Decision rules are documented.
- [ ] No metric or target is invented to make the MVP appear measurable.

## 13. Rollout and Operational Readiness

- [ ] Intended release audience is identified.
- [ ] Rollout approach is documented.
- [ ] Deployment dependencies are identified.
- [ ] Rollback strategy is considered.
- [ ] Backup and recovery expectations are considered.
- [ ] Support process is documented.
- [ ] Incident escalation process is identified.
- [ ] User communication requirements are considered.
- [ ] Release limitations are documented.
- [ ] Operational ownership is assigned.

## 14. MVP Exit Criteria

- [ ] Hypothesis evaluation criteria are defined.
- [ ] Required evidence is identified.
- [ ] Minimum acceptance criteria are documented.
- [ ] Critical quality requirements are satisfied.
- [ ] Known limitations are documented.
- [ ] Required stakeholder decisions are identified.
- [ ] Continue, revise, expand, or stop decisions are defined.
- [ ] Decision authority is identified.

## 15. Review Findings

| ID | Finding | Evidence / Location | Severity | Owner | Status |
|---|---|---|---|---|---|
| MVP-001 | | | | | |
| MVP-002 | | | | | |
| MVP-003 | | | | | |

Severity:

- Critical: MVP is unsafe, invalid, or fundamentally untestable.
- High: Major scope, security, or validation gap.
- Medium: Material issue requiring resolution or documented acceptance.
- Low: Minor improvement.
- Info: Observation.

## 16. Review Decision

- [ ] GO — MVP scope is sufficiently clear and ready for the next authorized stage.
- [ ] CONDITIONAL GO — Progress is permitted subject to documented conditions.
- [ ] NO-GO — MVP scope requires significant revision.

### Conditions and Actions

| Action ID | Action | Owner | Due Date | Evidence |
|---|---|---|---|---|
| MVP-ACT-001 | | | | |
| MVP-ACT-002 | | | | |

## 17. Decision Authority

| Role | Name | Decision / Approval Reference | Date |
|---|---|---|---|
| Product Owner | | | |
| Business Decision Owner | | | |
| Technical Reviewer | | | |
| Security / Privacy Reviewer | | | |

AI-generated assessments must never be represented as human approvals.

## 18. Final Review Rules

1. Keep the MVP focused on its learning objective.
2. Do not remove essential safeguards to reduce scope.
3. Do not include features without documented justification.
4. Do not invent metrics, targets, or validation evidence.
5. Document all important exclusions.
6. Identify dependencies and risks before planning.
7. Require authorized human decisions before implementation or release.

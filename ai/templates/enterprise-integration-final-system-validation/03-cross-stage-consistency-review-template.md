# 03. Cross-Stage Consistency Review Template

**Template ID:** ST15-TPL-003  
**Stage:** Stage 15 — Enterprise Integration & Final System Validation  
**Version:** 1.0  
**Status:** Template  
**Owner:** [Team / Role]  
**Last Updated:** [YYYY-MM-DD]

---

## 1. Review Information

| Field | Details |
|---|---|
| Review ID | [Unique ID] |
| Review Title | [Title] |
| Repository | [Repository Path or URL] |
| Branch | [Branch] |
| Baseline Commit | [Commit Hash] |
| Review Scope | [Stages / Artifacts] |
| Review Owner | [Name / Role] |
| Review Date | [YYYY-MM-DD] |
| Review Type | [Initial / Periodic / Change Impact / Final] |

## 2. Purpose

Use this template to evaluate consistency across engineering stages and identify conflicting, duplicated, incomplete, or outdated requirements and artifacts.

## 3. Review Scope

### Included stages

[List all included stages.]

### Excluded stages or artifacts

| Item | Reason for Exclusion | Approval Reference |
|---|---|---|
| [Item] | [Reason] | [Reference] |

## 4. Consistency Review Areas

| Review Area | Validation Questions | Result | Evidence |
|---|---|---|---|
| Terminology | Are terms used consistently? | [Result] | [Reference] |
| Document IDs | Are identifiers unique and valid? | [Result] | [Reference] |
| Metadata | Are metadata fields consistent? | [Result] | [Reference] |
| Governance | Are approval rules compatible? | [Result] | [Reference] |
| Security | Are security requirements aligned? | [Result] | [Reference] |
| AI safety | Are agent boundaries consistent? | [Result] | [Reference] |
| Quality | Are validation expectations compatible? | [Result] | [Reference] |
| Dependencies | Are stage dependencies clear? | [Result] | [Reference] |
| References | Are cross-references valid? | [Result] | [Reference] |
| Versioning | Are artifact versions traceable? | [Result] | [Reference] |

## 5. Conflicting Requirement Register

| Conflict ID | Requirement A | Requirement B | Affected Stages | Conflict Description |
|---|---|---|---|---|
| CON-001 | [Reference] | [Reference] | [Stages] | [Description] |

## 6. Duplicate Requirement Register

| Duplicate ID | Requirement References | Affected Stages | Duplication Type | Recommended Action |
|---|---|---|---|---|
| DUP-001 | [References] | [Stages] | [Exact / Partial / Conceptual] | [Action] |

## 7. Terminology and Classification Review

| Term / Classification | Usage in Stage A | Usage in Stage B | Inconsistency | Recommended Resolution |
|---|---|---|---|---|
| [Term] | [Usage] | [Usage] | [Description] | [Action] |

## 8. Authority and Conflict Resolution

For every significant conflict, identify:

- Applicable higher-authority repository instruction.
- Relevant stage-specific requirements.
- Scope of the conflict.
- Potential impact.
- Authorized decision-maker.
- Required resolution.
- Evidence of the final decision.

Do not resolve conflicts by automatically selecting the newest or most convenient document. Follow the established repository governance hierarchy.

## 9. Findings Register

| Finding ID | Finding Type | Description | Severity / Priority | Affected Artifacts | Owner |
|---|---|---|---|---|---|
| CST-FND-001 | [Type] | [Description] | [Classification] | [Artifacts] | [Role] |

## 10. Corrective Action Register

| Action ID | Finding ID | Corrective Action | Responsible Owner | Approval Required | Verification Method |
|---|---|---|---|---|---|
| CST-ACT-001 | [Finding] | [Action] | [Role] | [Yes/No] | [Method] |

## 11. Impact Assessment

| Impact Area | Assessment | Affected Stages | Required Follow-up |
|---|---|---|---|
| Technical | [Assessment] | [Stages] | [Action] |
| Governance | [Assessment] | [Stages] | [Action] |
| Security | [Assessment] | [Stages] | [Action] |
| Quality | [Assessment] | [Stages] | [Action] |
| Operations | [Assessment] | [Stages] | [Action] |

## 12. Review Summary

**Overall Review Result:** [Result]

**Major Findings:** [Summary]

**Unresolved Conflicts:** [Summary]

**Approved Exceptions:** [References]

**Limitations:** [Details]

## 13. Acceptance Criteria

- [ ] Review scope is documented.
- [ ] Relevant stages and artifacts are examined.
- [ ] Terminology and metadata are checked.
- [ ] Conflicting requirements are recorded.
- [ ] Duplicated requirements are identified.
- [ ] Governance authority is considered.
- [ ] Findings have owners and dispositions.
- [ ] Corrective actions are traceable.
- [ ] Evidence supports the review result.
- [ ] Required human approval is recorded.

## 14. Review and Approval

| Role | Name | Decision | Date | Reference |
|---|---|---|---|---|
| Review Owner | [Name] | [Decision] | [Date] | [Reference] |
| Independent Reviewer | [Name] | [Decision] | [Date] | [Reference] |
| Authorized Approver | [Name] | [Decision] | [Date] | [Reference] |

## 15. Revision History

| Version | Date | Description | Updated By |
|---|---|---|---|
| 1.0 | [YYYY-MM-DD] | Initial template | [Role] |
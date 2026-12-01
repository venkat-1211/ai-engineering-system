# 07. Integrated Security, Privacy and AI Safety Assessment

**Template ID:** ST15-TPL-007  
**Stage:** Stage 15 — Enterprise Integration & Final System Validation  
**Version:** 1.0  
**Status:** Template  
**Owner:** [Team / Role]  
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

Use this template to assess whether security, privacy, data protection, and AI safety requirements are integrated consistently across the engineering system and its workflows.

## 2. Assessment Information

| Field | Details |
|---|---|
| Assessment ID | [Unique ID] |
| Assessment Date | [YYYY-MM-DD] |
| Assessor | [Name / Role] |
| Scope | [Stages / Components / Workflows] |
| Repository Branch | [Branch] |
| Repository Commit | [Commit SHA] |
| Assessment Status | [Repository-approved status] |

## 3. Assessment Scope

- [ ] Application security
- [ ] Authentication and authorization
- [ ] Secrets and credential handling
- [ ] Data protection and privacy
- [ ] Secure file and upload handling
- [ ] API and integration security
- [ ] AI input and output safety
- [ ] Prompt-injection protection
- [ ] Tool and agent permission boundaries
- [ ] Logging and auditability
- [ ] Incident response
- [ ] Backup and recovery security

## 4. Security Requirements Register

| Requirement ID | Security Requirement | Applicable Component | Source Artifact | Validation Method | Result |
|---|---|---|---|---|---|
| SEC-001 | [Requirement] | [Component] | [Path] | [Method] | [Result] |

## 5. Authentication and Authorization Assessment

| Area | Expected Control | Evidence | Finding | Result |
|---|---|---|---|---|
| Authentication | [Control] | [Evidence] | [Finding] | [Result] |
| Authorization | [Control] | [Evidence] | [Finding] | [Result] |
| Role separation | [Control] | [Evidence] | [Finding] | [Result] |
| Privileged operations | [Control] | [Evidence] | [Finding] | [Result] |

## 6. Secrets and Credential Management

Review:

- Secrets must not be hardcoded in source files or documentation examples.
- Credentials must not be exposed in logs, reports, or AI prompts.
- Secret storage and access must follow approved repository standards.
- Example configuration files must use safe placeholders.
- Credential rotation and revocation procedures must be documented where applicable.

| Item | Expected Protection | Evidence | Result |
|---|---|---|---|
| API keys | [Control] | [Evidence] | [Result] |
| Database credentials | [Control] | [Evidence] | [Result] |
| Access tokens | [Control] | [Evidence] | [Result] |
| Environment configuration | [Control] | [Evidence] | [Result] |

## 7. Privacy and Data Protection Assessment

| Data Category | Data Source | Processing Purpose | Storage / Retention Rule | Access Control | Result |
|---|---|---|---|---|---|
| [Category] | [Source] | [Purpose] | [Rule] | [Control] | [Result] |

Verify data minimization, appropriate access, retention, deletion, and disclosure controls.

## 8. AI Safety Assessment

| AI Safety Area | Expected Control | Evidence | Risk / Finding | Result |
|---|---|---|---|---|
| Untrusted input | [Control] | [Evidence] | [Finding] | [Result] |
| Prompt injection | [Control] | [Evidence] | [Finding] | [Result] |
| Tool execution | [Control] | [Evidence] | [Finding] | [Result] |
| Agent permissions | [Control] | [Evidence] | [Finding] | [Result] |
| Output validation | [Control] | [Evidence] | [Finding] | [Result] |
| Human approval | [Control] | [Evidence] | [Finding] | [Result] |

Treat retrieved documents, external content, user uploads, tool responses, and generated content as untrusted unless independently validated.

## 9. Integration and API Security

| Integration | Data Exchanged | Authentication Method | Authorization Boundary | Transport Protection | Result |
|---|---|---|---|---|---|
| [Integration] | [Data] | [Method] | [Boundary] | [Control] | [Result] |

## 10. Logging and Incident Response

Confirm that:

- Security-relevant events can be audited.
- Sensitive values are excluded or appropriately masked.
- Incident ownership and escalation paths are documented.
- Incident response does not depend on unapproved AI actions.
- Evidence is preserved according to applicable retention rules.

| Scenario | Detection Method | Response Owner | Required Action | Evidence |
|---|---|---|---|---|
| [Scenario] | [Method] | [Role] | [Action] | [Reference] |

## 11. Risk Register

| Risk ID | Description | Likelihood | Impact | Existing Control | Mitigation | Owner |
|---|---|---|---|---|---|---|
| SEC-RISK-001 | [Risk] | [Level] | [Level] | [Control] | [Action] | [Owner] |

## 12. Findings and Remediation

| Finding ID | Description | Severity | Affected Artifact | Evidence | Remediation | Status |
|---|---|---|---|---|---|---|
| SEC-FND-001 | [Finding] | [Severity] | [Path] | [Evidence] | [Action] | [Status] |

## 13. Assessment Acceptance Criteria

- [ ] Security requirements are traceable.
- [ ] Authentication and authorization controls are reviewed.
- [ ] Secrets and credentials are protected.
- [ ] Privacy and data-handling requirements are assessed.
- [ ] AI safety protections are assessed.
- [ ] Prompt-injection and untrusted-input boundaries are reviewed.
- [ ] Agent and tool permissions are appropriately limited.
- [ ] Integration security is assessed.
- [ ] Findings have owners and dispositions.
- [ ] No unresolved critical security or safety issue remains.

## 14. Assessment Conclusion

**Overall Result:** [Repository-approved validation status]

**Key Findings:** [Summary]

**Residual Risks:** [Risks or None]

**Required Follow-up:** [Action]

## 15. Approval Record

| Role | Name | Decision | Date | Evidence |
|---|---|---|---|---|
| Security Reviewer | [Name] | [Decision] | [Date] | [Reference] |
| Privacy Reviewer | [Name] | [Decision] | [Date] | [Reference] |
| Authorized Approver | [Name] | [Decision] | [Date] | [Reference] |

## 16. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0 | [YYYY-MM-DD] | [Owner] | Initial template |

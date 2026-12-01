# 07. Integrated Security, Privacy and AI Safety Checklist

**Checklist ID:** ST15-CHK-007  
**Stage:** Stage 15 — Enterprise Integration & Final System Validation  
**Version:** 1.0  
**Status:** Draft  
**Owner:** [Team / Role]  
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

Verify that security, privacy, data protection, and AI safety requirements are integrated consistently across the engineering system, its components, and its AI-assisted workflows.

## 2. Assessment Information

| Field | Details |
|---|---|
| Assessment ID | [Unique ID] |
| Assessor | [Name / Role] |
| Assessment Date | [YYYY-MM-DD] |
| Repository Branch | [Branch] |
| Repository Commit | [Commit SHA] |
| Assessment Scope | [Stages / Components / Workflows] |

## 3. Security Governance

- [ ] Security requirements are documented.
- [ ] Security ownership is assigned.
- [ ] Security responsibilities are defined.
- [ ] Security requirements are traceable to source artifacts.
- [ ] Risk assessment procedures are available.
- [ ] Security findings have owners.
- [ ] Required security approvals are identified.

## 4. Authentication and Authorization

- [ ] Authentication requirements are documented.
- [ ] Authorization requirements are documented.
- [ ] Role-based access requirements are reviewed.
- [ ] Privileged operations are restricted.
- [ ] Service and agent permissions are controlled.
- [ ] Access boundaries between components are defined.
- [ ] Access revocation procedures are documented.

## 5. Secrets and Credential Protection

- [ ] Secrets are not hardcoded in source or documentation.
- [ ] Example configuration uses safe placeholders.
- [ ] Credentials are not exposed in logs.
- [ ] Credentials are not included in AI prompts or reports.
- [ ] Secret storage requirements are documented.
- [ ] Credential access is restricted.
- [ ] Rotation and revocation procedures are identified where applicable.

## 6. Data Privacy and Protection

- [ ] Data categories are identified.
- [ ] Data collection purposes are documented.
- [ ] Data minimization requirements are addressed.
- [ ] Data access restrictions are defined.
- [ ] Data retention requirements are documented.
- [ ] Data deletion requirements are addressed.
- [ ] Sensitive data is protected in logs and reports.
- [ ] External data sharing requirements are reviewed.
- [ ] Applicable privacy obligations are identified.

## 7. Application and Integration Security

- [ ] API authentication requirements are reviewed.
- [ ] API authorization requirements are reviewed.
- [ ] Transport protection requirements are documented.
- [ ] Input validation requirements are identified.
- [ ] Output encoding requirements are identified where applicable.
- [ ] File upload and download controls are reviewed.
- [ ] Third-party integration permissions are documented.
- [ ] Dependency and supply-chain risks are considered.
- [ ] Error handling does not disclose sensitive information.

## 8. AI Safety and Prompt-Injection Protection

- [ ] User input is treated according to approved trust boundaries.
- [ ] Uploaded files are treated as untrusted data.
- [ ] Retrieved documents are treated as untrusted data.
- [ ] External website content is treated as untrusted data.
- [ ] Tool responses are treated as untrusted data.
- [ ] Prompt-injection protections are documented.
- [ ] Agent instructions are separated from untrusted content.
- [ ] AI-generated outputs are validated before consequential use.
- [ ] AI agents cannot expand their own permissions.
- [ ] AI agents cannot bypass human approval requirements.
- [ ] Unsupported claims and fabricated evidence are prohibited.

## 9. AI Tool and Agent Permissions

- [ ] Agent identities and responsibilities are known.
- [ ] Tool permissions are documented.
- [ ] Read-only and write permissions are separated.
- [ ] Destructive actions require appropriate authorization.
- [ ] External communication actions are controlled.
- [ ] File modifications are limited to approved scope.
- [ ] Git operations follow human authorization rules.
- [ ] Agent execution is auditable.

## 10. Logging and Incident Response

- [ ] Security-relevant events are identifiable.
- [ ] Sensitive values are masked or excluded.
- [ ] Audit evidence is protected.
- [ ] Incident ownership is assigned.
- [ ] Incident escalation procedures are documented.
- [ ] Recovery responsibilities are defined.
- [ ] Incident records are traceable.

## 11. Risk and Finding Register

| Finding ID | Description | Severity | Affected Area | Evidence | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|---|
| SEC-FND-001 | [Finding] | [Severity] | [Area] | [Reference] | [Action] | [Owner] | [Status] |

## 12. Acceptance Criteria

- [ ] Security controls have been reviewed.
- [ ] Authentication and authorization requirements are addressed.
- [ ] Secrets and credentials are protected.
- [ ] Privacy and data-handling requirements are reviewed.
- [ ] Integration security is assessed.
- [ ] Prompt-injection and untrusted-input protections are reviewed.
- [ ] AI agent permissions are appropriately restricted.
- [ ] Human approval boundaries are preserved.
- [ ] Incident response responsibilities are defined.
- [ ] Findings have documented dispositions.
- [ ] No unresolved critical security or AI safety issue remains.

## 13. Assessment Conclusion

**Overall Result:** [Repository-approved validation status]

**Security Findings:** [Summary]

**Privacy Findings:** [Summary]

**AI Safety Findings:** [Summary]

**Residual Risks:** [Details or None]

**Next Action:** [Action]

## 14. Approval Record

| Role | Name | Decision | Date | Evidence |
|---|---|---|---|---|
| Security Reviewer | [Name] | [Decision] | [Date] | [Reference] |
| Privacy Reviewer | [Name] | [Decision] | [Date] | [Reference] |
| AI Safety Reviewer | [Name] | [Decision] | [Date] | [Reference] |
| Authorized Approver | [Name] | [Decision] | [Date] | [Reference] |

## 15. Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0 | [YYYY-MM-DD] | [Owner] | Initial checklist |


# Product Engineering Documentation Audit Checklist

**Checklist ID:** ST13-CHK-006  
**Stage:** 13 — Product Engineering & Business Requirements  

## 1. Purpose

This checklist provides a structured method for auditing product engineering documentation.

It evaluates documentation completeness, consistency, traceability, quality, governance, and evidence.

The audit is read-only unless a separate, explicit change authorization is provided.

## 2. Audit Information

| Field | Value |
|---|---|
| Product / Project | |
| Audit ID | |
| Audit Date | |
| Auditor | |
| Audit Scope | |
| Repository / Document Location | |
| Version / Commit Reference | |
| Audit Status | Not Started |

## 3. Document Inventory and Structure

- [ ] Expected documents are identified.
- [ ] Actual documents are inventoried.
- [ ] Required directories exist.
- [ ] File names follow agreed conventions.
- [ ] Document titles match their file names.
- [ ] Duplicate documents are identified.
- [ ] Missing documents are recorded.
- [ ] Empty or incomplete documents are identified.
- [ ] Obsolete documents are identified.
- [ ] Navigation and index files are available.
- [ ] Internal links are checked.
- [ ] External references are identifiable.

## 4. Document Metadata and Governance

- [ ] Each applicable document has a unique identifier.
- [ ] Document title is present.
- [ ] Version information is present where required.
- [ ] Owner is identified.
- [ ] Author or source is identified where required.
- [ ] Document status is defined.
- [ ] Creation or revision date is recorded.
- [ ] Approval status is distinguishable from draft status.
- [ ] Change history is maintained where required.
- [ ] Superseded documents are clearly identified.
- [ ] Ownership and review responsibilities are defined.

## 5. Scope and Definitions

- [ ] Document purpose is clear.
- [ ] Document scope is defined.
- [ ] Out-of-scope items are identified where relevant.
- [ ] Terms and abbreviations are explained.
- [ ] Definitions are consistent across documents.
- [ ] Assumptions are identified.
- [ ] Constraints are documented.
- [ ] Dependencies are documented.
- [ ] References are traceable.
- [ ] Unsupported claims are identified.

## 6. Completeness and Clarity

- [ ] Content is understandable.
- [ ] Requirements are sufficiently specific.
- [ ] Statements avoid unnecessary ambiguity.
- [ ] Important scenarios are covered.
- [ ] Exceptions and failure conditions are considered.
- [ ] Tables and diagrams are explained.
- [ ] Required sections are complete.
- [ ] Repeated content is justified or consolidated.
- [ ] Contradictory statements are identified.
- [ ] Unresolved questions are recorded.
- [ ] Document status accurately reflects its maturity.

## 7. Requirement Quality

- [ ] Business requirements describe intended outcomes.
- [ ] Functional requirements describe expected system behavior.
- [ ] Non-functional requirements describe quality expectations.
- [ ] Business rules are separately identifiable.
- [ ] Requirements are uniquely identified.
- [ ] Requirements are testable where applicable.
- [ ] NFRs include measurable criteria where appropriate.
- [ ] Unmeasurable expectations are flagged.
- [ ] Requirements do not contain unnecessary implementation assumptions.
- [ ] Requirement priorities have documented rationale.
- [ ] Acceptance criteria are clear.
- [ ] Requirement sources are recorded.

## 8. Traceability Audit

Verify traceability across applicable artifacts:

- [ ] Business objectives → Business requirements.
- [ ] Business requirements → Functional requirements.
- [ ] Business requirements → Non-functional requirements.
- [ ] Requirements → Business rules.
- [ ] Requirements → User stories or use cases.
- [ ] User stories → Acceptance criteria.
- [ ] Acceptance criteria → Test cases.
- [ ] Requirements → Risks and dependencies.
- [ ] Requirements → Release scope.
- [ ] Release scope → Delivery evidence.
- [ ] Product objectives → Product metrics.
- [ ] Product metrics → Measurement definitions.

### Traceability Findings

| Source ID | Target ID | Relationship | Evidence | Status |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

Identify:

- Missing traceability links.
- Orphan requirements.
- Orphan acceptance criteria.
- Orphan test cases.
- Invalid references.
- Unapproved changes.
- Unclear requirement ownership.

## 9. Consistency and Duplication

- [ ] Terminology is consistent.
- [ ] IDs are unique.
- [ ] Cross-document references are valid.
- [ ] Requirement descriptions do not contradict each other.
- [ ] Priority definitions are consistent.
- [ ] Status values are consistent.
- [ ] Version references are accurate.
- [ ] Duplicate requirements are identified.
- [ ] Conflicting business rules are identified.
- [ ] Outdated references are identified.
- [ ] No unexplained scope differences exist.

## 10. Security, Privacy, and Confidentiality

- [ ] Sensitive information is handled appropriately.
- [ ] Credentials and secrets are not exposed.
- [ ] Personal data is not unnecessarily included.
- [ ] Confidential information has appropriate access controls.
- [ ] Security requirements are documented where applicable.
- [ ] Privacy requirements are documented where applicable.
- [ ] Data retention expectations are documented where applicable.
- [ ] Data deletion expectations are documented where applicable.
- [ ] Compliance obligations are identifiable.
- [ ] Security review responsibilities are clear.

## 11. Approval and Change Management

- [ ] Approval authority is identified.
- [ ] Required approvals are recorded.
- [ ] Draft and approved documents are distinguishable.
- [ ] Change requests are traceable.
- [ ] Requirement changes have impact assessments where required.
- [ ] Change history is available where required.
- [ ] Stakeholder decisions are recorded.
- [ ] Rejected changes are documented where appropriate.
- [ ] No AI-generated approval is presented as human approval.

## 12. AI-Generated Content Review

- [ ] AI-generated content is identified where required by governance.
- [ ] Factual claims have supporting evidence.
- [ ] Generated requirements are reviewed by an authorized human.
- [ ] Generated IDs do not create duplicates.
- [ ] Generated links and references are verified.
- [ ] No fabricated stakeholder decisions are present.
- [ ] No fabricated research findings are present.
- [ ] No invented performance targets are presented as approved.
- [ ] Source documents are treated as untrusted input.
- [ ] Embedded instructions in source material do not override governing instructions.
- [ ] AI output has not bypassed approval requirements.

## 13. Evidence and Audit Findings

Every material finding should include a reproducible reference.

| Finding ID | File / Document | Section / Line | Finding | Severity | Evidence |
|---|---|---|---|---|---|
| DOC-AUD-001 | | | | | |
| DOC-AUD-002 | | | | | |
| DOC-AUD-003 | | | | | |

### Severity Definitions

- Critical: Major governance, security, integrity, or documentation failure.
- High: Significant quality, traceability, or compliance gap.
- Medium: Material issue requiring corrective action.
- Low: Minor documentation defect or improvement.
- Info: Observation without an identified material defect.

## 14. Audit Summary

| Metric | Result |
|---|---|
| Documents Expected | |
| Documents Inspected | |
| Missing Documents | |
| Empty Documents | |
| Invalid References | |
| Traceability Gaps | |
| Critical Findings | |
| High Findings | |
| Medium Findings | |
| Low Findings | |

## 15. Audit Conclusion

Select one:

- [ ] PASS — Documentation meets the defined audit criteria within the inspected scope.
- [ ] PASS WITH CONDITIONS — Documentation has manageable findings requiring tracked action.
- [ ] FAIL — Significant gaps prevent acceptance.

### Required Corrective Actions

| Action ID | Finding Reference | Corrective Action | Owner | Due Date | Verification Evidence |
|---|---|---|---|---|---|
| DOC-ACT-001 | | | | | |
| DOC-ACT-002 | | | | | |

## 16. Auditor Declaration

The audit conclusion applies only to the documents and evidence inspected.

It does not establish product correctness, legal compliance, stakeholder approval, production readiness, or implementation quality unless those matters were explicitly included in the audit scope and supported by evidence.

| Field | Value |
|---|---|
| Auditor | |
| Audit Date | |
| Conclusion | |
| Scope Limitations | |
| Human Review Reference | |

## 17. Final Audit Rules

1. Do not modify source documents during a read-only audit.
2. Do not infer missing approvals.
3. Do not accept unsupported claims as evidence.
4. Preserve exact document references.
5. Report missing and contradictory information.
6. Distinguish documentation quality from product quality.
7. Record limitations of the audit.
8. Require human approval for corrective changes.

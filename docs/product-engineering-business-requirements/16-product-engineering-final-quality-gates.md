
# 16. Product Engineering Final Quality Gates

**Document ID:** ST13-PE-016  
**Stage:** 13 — Product Engineering & Business Requirements  
**Status:** Standard  
**Version:** 1.0

## 1. Purpose

This document defines the final quality gates for Stage 13 product engineering and business requirements artifacts.

The gates ensure that product requirements are sufficiently understood, documented, reviewed, traceable, and ready for downstream architecture, development, testing, and release activities.

## 2. Gate model

Use the following quality gates:

1. Product context readiness.
2. Problem and evidence readiness.
3. Stakeholder and user readiness.
4. Requirements readiness.
5. Functional and business rule readiness.
6. NFR readiness.
7. Story and acceptance readiness.
8. Prioritization and MVP readiness.
9. Metrics readiness.
10. Release and governance readiness.
11. Final stage review.

A gate may be marked:

- PASS.
- PASS WITH CONDITIONS.
- FAIL.
- NOT APPLICABLE.

Every non-PASS result must have an explanation.

## 3. Gate 1 — Product context

Verify:

- [ ] Product purpose is documented.
- [ ] Target users are identified.
- [ ] Business objectives are clear.
- [ ] Product boundaries are defined.
- [ ] Constraints are recorded.
- [ ] Relevant stakeholders are identified.

## 4. Gate 2 — Problem and evidence

Verify:

- [ ] Problem statement is documented.
- [ ] Evidence sources are identified.
- [ ] Assumptions are distinguished from facts.
- [ ] Research limitations are recorded.
- [ ] Validation gaps are visible.
- [ ] Product hypotheses are testable.

## 5. Gate 3 — Stakeholder and user readiness

Verify:

- [ ] Stakeholders are mapped.
- [ ] Decision ownership is clear.
- [ ] User roles are defined.
- [ ] Important workflows are documented.
- [ ] User research is traceable.
- [ ] Personas are evidence-based where used.

## 6. Gate 4 — Requirements readiness

Verify:

- [ ] Requirements have unique identifiers.
- [ ] Requirements are clear and unambiguous.
- [ ] Business justification is recorded.
- [ ] Priorities are assigned.
- [ ] Dependencies are documented.
- [ ] Verification methods are defined.
- [ ] Requirements have owners.
- [ ] Approval status is accurate.

## 7. Gate 5 — Functional requirements and business rules

Verify:

- [ ] Main workflows are covered.
- [ ] User roles and permissions are defined.
- [ ] Business rules are documented.
- [ ] Validation requirements are specified.
- [ ] Error and exception behavior is addressed.
- [ ] Important state transitions are defined.
- [ ] Audit requirements are identified.
- [ ] Conflicting rules are resolved or escalated.

## 8. Gate 6 — NFR readiness

Verify:

- [ ] Relevant quality categories are considered.
- [ ] Important NFRs are measurable.
- [ ] Targets have approved sources.
- [ ] Security and privacy are addressed.
- [ ] Performance assumptions are documented.
- [ ] Recovery requirements are considered.
- [ ] Verification methods are defined.

## 9. Gate 7 — User story readiness

Verify:

- [ ] Stories represent user needs.
- [ ] Stories are appropriately sized.
- [ ] Acceptance criteria are testable.
- [ ] Negative scenarios are considered.
- [ ] Edge cases are considered.
- [ ] Business rules are referenced.
- [ ] DoR and DoD are defined.
- [ ] Traceability exists.

## 10. Gate 8 — Prioritization and MVP readiness

Verify:

- [ ] Prioritization criteria are documented.
- [ ] Mandatory requirements are preserved.
- [ ] Dependencies are considered.
- [ ] MVP hypothesis is documented.
- [ ] In-scope and out-of-scope items are clear.
- [ ] Scope changes are controlled.
- [ ] MVP exit criteria are defined.

## 11. Gate 9 — Metrics readiness

Verify:

- [ ] Product outcomes are defined.
- [ ] Relevant metrics are identified.
- [ ] Metric definitions are documented.
- [ ] Data sources are known.
- [ ] Baselines are evidence-based.
- [ ] Targets have approval.
- [ ] Privacy requirements are addressed.
- [ ] Data quality controls are defined.

## 12. Gate 10 — Release and governance readiness

Verify:

- [ ] Release readiness expectations are documented.
- [ ] Change control is established.
- [ ] Decision owners are identified.
- [ ] Traceability is maintained.
- [ ] Exceptions are documented.
- [ ] Approval authority is defined.
- [ ] AI governance controls are respected.

## 13. Gate 11 — Final stage review

Confirm:

- [ ] All required Stage 13 files are present.
- [ ] File names and paths are correct.
- [ ] Documentation links are valid.
- [ ] No duplicate or contradictory standards remain.
- [ ] Required templates are available.
- [ ] Required checklists are available.
- [ ] Required prompts are available.
- [ ] Related stages are referenced correctly.
- [ ] Human review is completed.
- [ ] Outstanding issues are documented.
- [ ] Final stage status is supported by evidence.

## 14. Severity classification

Classify findings as:

### Critical

A finding that makes the product requirements unsafe, legally unacceptable, materially misleading, or unsuitable for the intended next step.

### High

A major gap that prevents reliable planning, design, implementation, or verification.

### Medium

A significant quality issue that requires correction but does not necessarily block all downstream work.

### Low

A minor documentation or consistency issue.

The project must define which severities block progression.

## 15. Gate decision record

Each gate should record:

- Gate ID.
- Gate name.
- Reviewer.
- Review date.
- Result.
- Evidence references.
- Findings.
- Severity.
- Required action.
- Action owner.
- Due date.
- Approval reference.

## 16. Stage progression rules

A stage must not be marked complete merely because all documents exist.

Completion requires:

- Required artifacts are present.
- Content is sufficiently complete.
- Internal consistency is checked.
- Findings are addressed or formally accepted.
- Required human approvals are recorded.
- Evidence supports the result.

A PASS WITH CONDITIONS result must retain its conditions and owners.

## 17. AI-assisted quality review

AI may:

- Check document completeness.
- Identify missing sections.
- Compare cross-references.
- Detect inconsistent terminology.
- Identify duplicate requirements.
- Suggest improvements.
- Produce a draft audit report.

AI must not:

- Declare human approval.
- Invent test evidence.
- Hide unresolved findings.
- Mark mandatory controls as unnecessary.
- Claim a stage passed without supporting evidence.

## 18. Final Stage 13 outcome

Possible final outcomes:

- PASS — all required gates satisfy the agreed criteria.
- PASS WITH CONDITIONS — progression is permitted only under documented conditions.
- FAIL — one or more blocking findings remain.
- INCOMPLETE — required artifacts or reviews are missing.

The final decision must be made by an authorized reviewer.

## 19. Related standards

All Stage 13 documents and applicable standards from:

- Stage 6 — Engineering Governance, Risk & Compliance.
- Stage 7 — Observability and Operations.
- Stage 9 — Testing and Quality Assurance.
- Stage 10 — AI Security & Threat Modeling ([docs/ai-security/README.md](../ai-security/README.md)).
- Stage 11 — Release Engineering.
- Stage 12 — Architecture and System Design.

## 20. Completion criteria

- [ ] All required gates have been evaluated.
- [ ] Findings have severity classifications.
- [ ] Blocking findings are resolved.
- [ ] Conditional findings have owners.
- [ ] Evidence is linked.
- [ ] Human review is recorded.
- [ ] Final stage decision is authorized.

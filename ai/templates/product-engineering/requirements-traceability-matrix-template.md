
# Requirements Traceability Matrix

**Document ID:** RTM-[PROJECT]  
**Project:** [Project Name]  
**Version:** 1.0  
**Owner:** [Business Analyst or Product Owner]  
**Status:** Draft / Under Review / Approved

---

## 1. Purpose

Track relationships between business objectives, stakeholder needs, requirements, user stories, design decisions, implementation, tests, releases, and outcomes.

## 2. Traceability Matrix

| Business Objective | Stakeholder Need | Requirement ID | Story ID | Design Reference | Test ID | Release ID |
|---|---|---|---|---|---|---|
| BO-001 | SN-001 | FR-001 | US-001 | ADR-001 | TC-001 | REL-001 |

Add one row per traceability relationship.

## 3. Requirements Register

| Requirement ID | Description | Priority | Owner | Status |
|---|---|---|---|---|
| FR-001 | [Description] | [Priority] | [Owner] | Draft |

## 4. Business Rule Traceability

| Business Rule ID | Requirement ID | Story ID | Test ID | Status |
|---|---|---|---|---|
| BR-001 | FR-001 | US-001 | TC-001 | Pending |

## 5. NFR Traceability

| NFR ID | Requirement | Verification Method | Test ID | Evidence |
|---|---|---|---|---|
| NFR-001 | [Requirement] | [Method] | TC-010 | [Reference] |

## 6. Change Impact Register

| Change ID | Affected Requirement | Affected Story | Affected Test | Release Impact |
|---|---|---|---|---|
| CHG-001 | FR-001 | US-001 | TC-001 | [Impact] |

## 7. Orphan Analysis

Identify artifacts that lack an expected upstream or downstream relationship.

### Requirements without source

| Requirement ID | Description | Investigation |
|---|---|---|
| FR-010 | [Description] | [Action] |

### Requirements without tests

| Requirement ID | Description | Required Action |
|---|---|---|
| FR-011 | [Description] | [Action] |

### Tests without requirements

| Test ID | Description | Investigation |
|---|---|---|
| TC-020 | [Description] | [Action] |

### Stories without acceptance criteria

| Story ID | Description | Required Action |
|---|---|---|
| US-015 | [Description] | [Action] |

Not every test or technical task must map one-to-one to a requirement. Explain legitimate exceptions.

## 8. Traceability Review

| Review Date | Reviewer | Findings | Status |
|---|---|---|---|
| [Date] | [Name] | [Findings] | Pending |

## 9. Completion Checklist

- [ ] Important business objectives are traceable.
- [ ] Requirements have unique identifiers.
- [ ] Requirements link to relevant stories.
- [ ] Stories link to acceptance criteria.
- [ ] Requirements have verification coverage.
- [ ] NFRs have verification methods.
- [ ] Release references are maintained.
- [ ] Change impacts are traceable.
- [ ] Orphan items are reviewed.
- [ ] Exceptions are documented.
- [ ] Traceability review is recorded.

**Control:** Traceability is a relationship between artifacts, not proof that an artifact is correct or approved. Each artifact must still undergo its own review.


# Acceptance Criteria Template

**Acceptance Criteria ID:** AC-[STORY-ID]-[NUMBER]  
**Story ID:** US-[NUMBER]  
**Feature:** [Feature Name]  
**Version:** 1.0  
**Status:** Draft / Under Review / Approved / Verified  
**Owner:** [Owner]

---

## 1. Acceptance Objective

Describe what must be demonstrated for the associated user story or requirement to be accepted.

[Write objective.]

## 2. Scope

**Included behavior:**

- [Behavior]

**Excluded behavior:**

- [Behavior]

## 3. Preconditions

- [Required system state]
- [Required user role]
- [Required test data]
- [Required configuration]

## 4. Acceptance Scenarios

### Scenario AC-01 — Successful workflow

**Given:** [Initial system state and user context]

**When:** [Action or event]

**Then:** [Expected observable behavior]

### Scenario AC-02 — Invalid input

**Given:** [Initial context]

**When:** [Invalid input is submitted]

**Then:** [Expected validation and error behavior]

### Scenario AC-03 — Unauthorized access

**Given:** [A user without the required permission]

**When:** [The user attempts the restricted action]

**Then:** [The system denies access without exposing restricted information]

### Scenario AC-04 — Boundary condition

**Given:** [Boundary condition]

**When:** [Action is performed]

**Then:** [Expected result]

### Scenario AC-05 — Failure or interruption

**Given:** [A dependency or operation is unavailable]

**When:** [The user or system attempts the operation]

**Then:** [Expected failure handling and recovery behavior]

Add or remove scenarios according to the actual product context.

## 5. Business Rule Validation

| Rule ID | Expected Rule | Verification |
|---|---|---|
| BR-001 | [Rule] | [Method] |

## 6. Data Validation

| Field | Condition | Expected Result |
|---|---|---|
| [Field] | Required / Optional / Format / Range | [Result] |

## 7. Authorization Validation

| Role | Action | Expected Access |
|---|---|---|
| [Role] | [Action] | Allow / Deny |
| [Role] | [Action] | Allow / Deny |

Include tenant isolation and object-level authorization where applicable.

## 8. Non-Functional Acceptance

| NFR ID | Requirement | Verification Method | Result |
|---|---|---|---|
| NFR-001 | [Requirement] | [Method] | Pending |

Do not invent performance, availability, or security thresholds.

## 9. Test Data

| Data ID | Description | Required State | Notes |
|---|---|---|---|
| TD-001 | [Description] | [State] | [Notes] |

Use synthetic or appropriately protected test data.

## 10. Verification Record

| Test ID | Scenario | Result | Evidence Reference |
|---|---|---|---|
| TC-001 | AC-01 | Not Run | [Reference] |
| TC-002 | AC-02 | Not Run | [Reference] |

Possible results:

- Not Run.
- Pass.
- Fail.
- Blocked.
- Not Applicable.

## 11. Defect References

| Defect ID | Description | Severity | Status |
|---|---|---|---|
| BUG-001 | [Description] | [Severity] | Open |

## 12. Acceptance Decision

**Decision:** Pending / Accepted / Rejected / Conditional

**Reviewer:** [Authorized Reviewer]

**Decision date:** [Date]

**Conditions or comments:**

[Details]

## 13. Completion Checklist

- [ ] Acceptance scenarios are clear.
- [ ] Expected outcomes are observable.
- [ ] Positive scenarios are covered.
- [ ] Negative scenarios are covered.
- [ ] Relevant edge cases are covered.
- [ ] Authorization is considered.
- [ ] Business rules are verified.
- [ ] NFR verification is considered.
- [ ] Test evidence is available.
- [ ] Defects are dispositioned.
- [ ] Authorized acceptance is recorded.

---

**Important:** Writing acceptance criteria does not mean the criteria have been tested or passed. Verification results must be supported by actual evidence.

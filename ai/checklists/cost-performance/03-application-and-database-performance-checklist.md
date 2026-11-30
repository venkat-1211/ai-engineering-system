# Application and Database Performance Checklist

**Checklist ID:** ST14-CHK-003
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Draft
**Owner:** [Team / Role]
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

This checklist verifies that application and database performance requirements are identified, measured, reviewed, and controlled throughout development and operation.

It focuses on application execution efficiency, API response times, query performance, connection management, database resource utilization, and performance regression prevention.

## 2. Instructions

- Use this checklist during architecture reviews, development reviews, performance assessments, and production readiness reviews.
- Evaluate the application under realistic workloads.
- Record measurable results and supporting evidence.
- Treat unverified optimization claims as unverified until supported by evidence.
- Record exceptions and assign responsible owners.
- Mark each applicable verification item using one of the approved result statuses: `Passed`, `Failed`, `Not run`, `Blocked`, or `Requires human approval`.
- Use `Not Applicable` only when a requirement genuinely falls outside the approved assessment scope. Record the justification and obtain authorization from the designated approver.
- Provide supporting evidence for items marked `Passed`.
- Mark items that have not yet been assessed as `Not run`.
- Mark items that cannot be assessed because of a technical, environmental, or dependency limitation as `Blocked`.
- Use `Requires human approval` when an authorized human decision is required before proceeding.
- Confirm that performance improvements do not weaken security or data correctness.

## 3. Project Information

| Field | Details |
|---|---|
| Project / Product | [Enter name] |
| Application / Service | [Enter name] |
| Backend Technology | [Enter technology] |
| Database Engine | [Enter engine] |
| Environment | [Environment] |
| Assessment Type | [Architecture / Development / Testing / Production] |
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

`Not Applicable` is an exemption classification, not a verification result. Do not use it to hide missing performance measurements, incomplete testing, unresolved technical issues, or work that has not been assessed. Retain the justification and approval evidence for every exemption.

## 5. Application Architecture and Runtime

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Application components identified | Critical runtime components documented | [Not run] | [Reference] |
| 2 | Performance-critical paths identified | Important workflows documented | [Not run] | [Reference] |
| 3 | Runtime configuration reviewed | Resource and runtime settings documented | [Not run] | [Reference] |
| 4 | CPU consumption monitored | CPU behavior measured under workload | [Not run] | [Reference] |
| 5 | Memory consumption monitored | Memory behavior measured under workload | [Not run] | [Reference] |
| 6 | Memory leaks investigated | Long-running behavior reviewed | [Not run] | [Reference] |
| 7 | Blocking operations reviewed | Unnecessary blocking identified | [Not run] | [Reference] |
| 8 | Background work evaluated | Suitable work moved outside synchronous requests where appropriate | [Not run] | [Reference] |
| 9 | Exception handling reviewed | Failures do not create uncontrolled overhead | [Not run] | [Reference] |
| 10 | Resource cleanup verified | Connections and resources released correctly | [Not run] | [Reference] |

## 6. API Performance

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | API response-time baseline established | Baseline recorded | [Not run] | [Reference] |
| 2 | p95 latency measured | Tail latency recorded | [Not run] | [Reference] |
| 3 | p99 latency measured | High-percentile latency recorded | [Not run] | [Reference] |
| 4 | Throughput measured | Requests per second recorded | [Not run] | [Reference] |
| 5 | Error rate monitored | API failures tracked | [Not run] | [Reference] |
| 6 | Payload sizes reviewed | Unnecessary data transfer reduced | [Not run] | [Reference] |
| 7 | Pagination implemented where needed | Large results handled efficiently | [Not run] | [Reference] |
| 8 | Input validation efficiency reviewed | Validation is effective and proportionate | [Not run] | [Reference] |
| 9 | External API dependency reviewed | Latency and failure behavior understood | [Not run] | [Reference] |
| 10 | Timeout and retry policies reviewed | Bounded and appropriate behavior configured | [Not run] | [Reference] |

## 7. Database Query Performance

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Critical queries identified | High-impact queries documented | [Not run] | [Reference] |
| 2 | Slow query logging reviewed | Slow queries investigated | [Not run] | [Reference] |
| 3 | Query execution plans reviewed | Relevant plans inspected | [Not run] | [Reference] |
| 4 | Missing indexes investigated | Appropriate indexes evaluated | [Not run] | [Reference] |
| 5 | Unused or redundant indexes reviewed | Index overhead assessed | [Not run] | [Reference] |
| 6 | Full table scans investigated | Unnecessary scans identified | [Not run] | [Reference] |
| 7 | N+1 query patterns reviewed | Excessive repeated queries addressed | [Not run] | [Reference] |
| 8 | Large result sets controlled | Pagination and filtering considered | [Not run] | [Reference] |
| 9 | Query result correctness verified | Optimization preserves expected results | [Not run] | [Reference] |
| 10 | Transaction duration reviewed | Long transactions investigated | [Not run] | [Reference] |

## 8. Database Resource Management

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Connection pool configuration reviewed | Pool sizing documented | [Not run] | [Reference] |
| 2 | Connection leaks investigated | Connections released correctly | [Not run] | [Reference] |
| 3 | Connection limits monitored | Database capacity protected | [Not run] | [Reference] |
| 4 | Lock contention monitored | Lock waits and contention investigated | [Not run] | [Reference] |
| 5 | Deadlocks reviewed | Deadlock behavior and handling documented | [Not run] | [Reference] |
| 6 | Database CPU monitored | CPU utilization measured | [Not run] | [Reference] |
| 7 | Database memory monitored | Memory behavior measured | [Not run] | [Reference] |
| 8 | Disk I/O monitored | I/O bottlenecks investigated | [Not run] | [Reference] |
| 9 | Replication behavior reviewed | Lag and consistency requirements assessed where applicable | [Not run] | [Reference] |
| 10 | Backup impact reviewed | Backup activity does not create unacceptable performance impact | [Not run] | [Reference] |

## 9. Caching and Data Access

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Cache candidates identified | Repeated access patterns reviewed | [Not run] | [Reference] |
| 2 | Cache hit ratio measured | Cache effectiveness monitored | [Not run] | [Reference] |
| 3 | Cache expiration defined | TTL and expiration policy documented | [Not run] | [Reference] |
| 4 | Cache invalidation strategy defined | Stale data risk controlled | [Not run] | [Reference] |
| 5 | Cache consistency requirements reviewed | Business correctness preserved | [Not run] | [Reference] |
| 6 | Cache failure behavior reviewed | Application remains safe during cache failure | [Not run] | [Reference] |

## 10. Performance Testing and Regression Controls

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Performance test scenarios defined | Critical workloads included | [Not run] | [Reference] |
| 2 | Test data representative | Data size and distribution documented | [Not run] | [Reference] |
| 3 | Load testing completed | Expected workload tested | [Not run] | [Reference] |
| 4 | Stress testing considered | Capacity limits evaluated where required | [Not run] | [Reference] |
| 5 | Performance thresholds defined | Acceptance criteria measurable | [Not run] | [Reference] |
| 6 | Regression testing integrated | Important performance regressions detectable | [Not run] | [Reference] |
| 7 | Before-and-after results retained | Optimization results traceable | [Not run] | [Reference] |
| 8 | Production monitoring reviewed | Performance degradation observable | [Not run] | [Reference] |

## 11. Security and Data Integrity

| No. | Verification Item | Expected Result | Status | Evidence / Comments |
|---:|---|---|---|---|
| 1 | Parameterized queries used | Injection risk controlled | [Not run] | [Reference] |
| 2 | Authorization preserved | Optimizations do not bypass access controls | [Not run] | [Reference] |
| 3 | Sensitive fields protected | Response and cache data appropriately restricted | [Not run] | [Reference] |
| 4 | Transaction integrity preserved | Data consistency verified | [Not run] | [Reference] |
| 5 | Rate limiting reviewed | Abuse and resource exhaustion controlled | [Not run] | [Reference] |
| 6 | Logging reviewed | Sensitive data not exposed in performance logs | [Not run] | [Reference] |

## 12. Findings and Corrective Actions

| Finding ID | Performance Issue | Priority | Required Action | Owner | Due Date |
|---|---|---|---|---|---|
| FIND-001 | [Issue] | [Priority] | [Action] | [Owner] | [Date] |
| FIND-002 | [Issue] | [Priority] | [Action] | [Owner] | [Date] |

## 13. Evidence Register

| Evidence ID | Evidence Description | Source / Location | Date | Verified By |
|---|---|---|---|---|
| EVD-001 | API performance report | [Reference] | [Date] | [Name] |
| EVD-002 | Database query plan | [Reference] | [Date] | [Name] |
| EVD-003 | Database monitoring report | [Reference] | [Date] | [Name] |
| EVD-004 | Load test results | [Reference] | [Date] | [Name] |

## 14. Review and Approval

| Role | Reviewer | Decision | Comments | Date |
|---|---|---|---|---|
| Backend Lead | [Name] | [Pending] | [Comments] | [Date] |
| Database Administrator / Lead | [Name] | [Pending] | [Comments] | [Date] |
| QA / Performance Engineer | [Name] | [Pending] | [Comments] | [Date] |
| Engineering Manager | [Name] | [Pending] | [Comments] | [Date] |

## 15. Completion Summary

**Total Checklist Items:** [Number]

**Passed:** [Number]

**Failed:** [Number]

**Not run:** [Number]

**Blocked:** [Number]

**Requires human approval:** [Number]

**Not Applicable:** [Number — include only documented exemptions]

**Critical Performance Findings:** [Summary]

**Overall Assessment:** [Not Started / In Progress / Ready for Review / Approved / Rejected]

Calculate result counts using the actual verification item statuses. Do not count `Not Applicable` exemptions as passed verification items.

## 16. Final Acceptance Criteria

- [ ] Application runtime reviewed.
- [ ] API performance measured.
- [ ] Critical database queries assessed.
- [ ] Database resource usage reviewed.
- [ ] Caching behavior assessed where applicable.
- [ ] Performance tests completed.
- [ ] Regression controls established.
- [ ] Security and data integrity preserved.
- [ ] Findings assigned to owners.
- [ ] Evidence retained.
- [ ] Required technical approvals obtained.

**Final Decision:** [Approved / Rejected / Conditional Approval]

**Approver:** [Name / Role]

**Approval Date:** [YYYY-MM-DD]

---

**Document Control:** Performance optimization must preserve functional correctness, security, and reliability. Performance acceptance must be based on measurable results under documented workload conditions.
# API and Database Optimization Assessment Template

**Template ID:** ST14-TPL-006
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Template
**Owner:** [Team / Role]
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

This template provides a structured method for assessing API and database performance, identifying bottlenecks, evaluating optimization opportunities, and documenting approved improvements.

It supports engineering teams in improving response times, throughput, database efficiency, reliability, and infrastructure cost without compromising correctness or security.

## 2. Instructions

1. Complete the system and assessment information.
2. Identify the APIs, services, database tables, queries, and integrations in scope.
3. Collect baseline measurements before proposing changes.
4. Use production-like workloads wherever practical.
5. Identify bottlenecks using measurable evidence.
6. Evaluate optimization options and associated risks.
7. Record recommended actions, owners, and acceptance criteria.
8. Obtain the required engineering and operational approvals.

Do not treat an optimization as successful until its results have been measured and reviewed.

For formal validation results, use only the following statuses:

- `Passed` — Validation completed successfully and all defined acceptance criteria were met.
- `Failed` — Validation completed and one or more acceptance criteria were not met.
- `Not run` — Validation has not been executed.
- `Blocked` — Validation cannot proceed because of an unresolved dependency, environment issue, or other blocking condition.
- `Requires human approval` — Validation or its outcome requires an authorized human decision before proceeding.

Use `Not Applicable` only for a documented exemption with a clear reason and appropriate approval. Do not use it as a substitute for an unexecuted validation.

## 3. System Information

| Field | Details |
|---|---|
| Project / Product | [Enter project name] |
| Application / Service | [Enter service name] |
| Environment | [Development / Staging / Production] |
| API Version | [Enter version] |
| Database Engine | [MySQL / PostgreSQL / MongoDB / Other] |
| Database Version | [Enter version] |
| Hosting Platform | [Enter platform] |
| Assessment Date | [YYYY-MM-DD] |
| Assessment Owner | [Name / Role] |
| Reviewers | [Names / Roles] |

## 4. Assessment Scope

### 4.1 APIs in Scope

| API / Endpoint | Method | Business Purpose | Criticality | Expected Traffic |
|---|---|---|---|---|
| [Endpoint] | [GET/POST/etc.] | [Purpose] | [High/Medium/Low] | [Requests/min] |
| [Endpoint] | [Method] | [Purpose] | [Level] | [Volume] |

### 4.2 Database Components in Scope

| Component | Details | Business Criticality | Included |
|---|---|---|---|
| Database | [Name] | [High/Medium/Low] | [Yes/No] |
| Tables / Collections | [Names] | [Level] | [Yes/No] |
| Queries / Procedures | [Names] | [Level] | [Yes/No] |
| Indexes | [Names] | [Level] | [Yes/No] |
| Connections / Pools | [Details] | [Level] | [Yes/No] |

## 5. API Performance Baseline

Record measurements using a defined workload and measurement period.

| Metric | Current Value | Target Value | Measurement Method |
|---|---:|---:|---|
| Average response time | [Value] | [Value] | [APM / Load Test] |
| p50 latency | [Value] | [Value] | [Tool] |
| p95 latency | [Value] | [Value] | [Tool] |
| p99 latency | [Value] | [Value] | [Tool] |
| Requests per second | [Value] | [Value] | [Tool] |
| Error rate | [Value] | [Value] | [Monitoring] |
| Timeout rate | [Value] | [Value] | [Monitoring] |
| CPU utilization | [Value] | [Value] | [Monitoring] |
| Memory utilization | [Value] | [Value] | [Monitoring] |

**Measurement window:** [Start and end time]
**Workload profile:** [Normal / Peak / Stress / Mixed]
**Test data volume:** [Enter details]

## 6. API Assessment

| Assessment Area | Current Behavior | Identified Issue | Evidence | Priority |
|---|---|---|---|---|
| Request validation | [Details] | [Issue / None] | [Reference] | [Priority] |
| Response payload size | [Details] | [Issue / None] | [Reference] | [Priority] |
| Serialization | [Details] | [Issue / None] | [Reference] | [Priority] |
| Authentication overhead | [Details] | [Issue / None] | [Reference] | [Priority] |
| External API calls | [Details] | [Issue / None] | [Reference] | [Priority] |
| Rate limiting | [Details] | [Issue / None] | [Reference] | [Priority] |
| Retry behavior | [Details] | [Issue / None] | [Reference] | [Priority] |
| Pagination | [Details] | [Issue / None] | [Reference] | [Priority] |
| Connection reuse | [Details] | [Issue / None] | [Reference] | [Priority] |

## 7. Database Performance Baseline

| Metric | Current Value | Target Value | Evidence Source |
|---|---:|---:|---|
| Query execution time | [Value] | [Value] | [Query Profiler] |
| Slow queries per hour | [Value] | [Value] | [Database Logs] |
| Active connections | [Value] | [Value] | [Monitoring] |
| Connection pool utilization | [Value] | [Value] | [Monitoring] |
| Database CPU | [Value] | [Value] | [Monitoring] |
| Database memory | [Value] | [Value] | [Monitoring] |
| Disk I/O | [Value] | [Value] | [Monitoring] |
| Lock wait time | [Value] | [Value] | [Database Metrics] |
| Replication lag | [Value / N/A] | [Value] | [Monitoring] |

## 8. Query and Database Assessment

| Query / Operation | Current Execution Time | Identified Bottleneck | Proposed Improvement | Priority |
|---|---:|---|---|---|
| [Query] | [Value] | [Issue] | [Optimization] | [Priority] |
| [Query] | [Value] | [Issue] | [Optimization] | [Priority] |

Review the following areas:

- Missing, duplicate, or ineffective indexes.
- Full table scans and inefficient query plans.
- N+1 query patterns.
- Excessive joins and unnecessary data retrieval.
- Large result sets and missing pagination.
- Transaction duration and locking behavior.
- Connection pool configuration.
- Database connection lifecycle.
- Inefficient ORM usage.
- Data retention and archival requirements.
- Read/write distribution and replication strategy.
- Database resource consumption.

## 9. Root Cause Analysis

| Finding ID | Observed Symptom | Root Cause | Supporting Evidence | Impact |
|---|---|---|---|---|
| API-DB-001 | [Symptom] | [Root cause] | [Evidence] | [Impact] |
| API-DB-002 | [Symptom] | [Root cause] | [Evidence] | [Impact] |

For each finding, distinguish between a confirmed root cause and a hypothesis requiring further investigation.

## 10. Optimization Recommendations

| Recommendation ID | Proposed Change | Expected Benefit | Risk | Estimated Effort | Priority |
|---|---|---|---|---|---|
| OPT-001 | [Change] | [Benefit] | [Risk] | [Effort] | [Priority] |
| OPT-002 | [Change] | [Benefit] | [Risk] | [Effort] | [Priority] |

Possible optimization approaches:

- Query restructuring.
- Index optimization.
- Connection pooling.
- Caching frequently accessed data.
- API payload reduction.
- Pagination and filtering.
- Asynchronous processing.
- Batch processing.
- Avoiding unnecessary external requests.
- Read replicas where justified.
- Improved transaction boundaries.

## 11. Security and Reliability Considerations

| Area | Risk / Consideration | Required Control | Owner |
|---|---|---|---|
| Query safety | [Details] | Parameterized queries / validation | [Owner] |
| Data exposure | [Details] | Authorization and field filtering | [Owner] |
| Cache consistency | [Details] | Invalidation strategy | [Owner] |
| Retry behavior | [Details] | Bounded retries and backoff | [Owner] |
| Database availability | [Details] | Recovery and failover strategy | [Owner] |
| Schema changes | [Details] | Migration and rollback plan | [Owner] |

Optimization must not weaken access controls, transaction correctness, data integrity, or availability.

## 12. Validation Plan

Use the approved formal validation statuses defined in Section 2.

| Validation Item | Expected Result | Test Method | Status |
|---|---|---|---|
| API response time | [Target] | [Load test / APM] | [Not run] |
| Database query time | [Target] | [Profiler] | [Not run] |
| Error rate | [Target] | [Monitoring] | [Not run] |
| Data correctness | No unexpected differences | [Functional tests] | [Not run] |
| Concurrent requests | [Target] | [Load test] | [Not run] |
| Security controls | No regression | [Security tests] | [Not run] |
| Rollback readiness | Verified rollback | [Recovery test] | [Not run] |

**Validation execution notes:** [Record execution date, environment, test run reference, and relevant observations.]

## 13. Before-and-After Results

| Metric | Before Optimization | After Optimization | Improvement | Validation Status |
|---|---:|---:|---:|---|
| p95 API latency | [Value] | [Value] | [Percentage] | [Not run] |
| p99 API latency | [Value] | [Value] | [Percentage] | [Not run] |
| Database query time | [Value] | [Value] | [Percentage] | [Not run] |
| Requests per second | [Value] | [Value] | [Percentage] | [Not run] |
| Error rate | [Value] | [Value] | [Percentage] | [Not run] |
| Database CPU | [Value] | [Value] | [Percentage] | [Not run] |
| Infrastructure cost | [Value] | [Value] | [Percentage] | [Not run] |

**Comparison conditions:** [Describe workload, environment, data volume, and measurement period.]

**Result interpretation:** [Explain whether the measured improvements meet the approved targets and acceptance criteria.]

Do not report an improvement as verified unless comparable before-and-after measurements and supporting evidence are available.

## 14. Implementation and Action Tracking

| Action ID | Action | Owner | Target Date | Dependency | Status |
|---|---|---|---|---|---|
| ACT-001 | [Action] | [Owner] | [Date] | [Dependency] | [Pending] |
| ACT-002 | [Action] | [Owner] | [Date] | [Dependency] | [Pending] |

Implementation workflow values such as `Pending`, `In Progress`, `Completed`, and `Deferred` are action-tracking values, not formal validation results.

## 15. Risks, Assumptions, and Limitations

### Risks
- [Enter identified risks.]

### Assumptions
- [Enter assumptions.]

### Limitations
- [Enter unavailable metrics, tooling constraints, or assessment limitations.]

### Outstanding Questions
- [Enter unresolved questions.]

## 16. Evidence References

| Evidence ID | Evidence Type | Location / Reference | Collection Date | Owner |
|---|---|---|---|---|
| EVD-001 | [APM / Query Plan / Log] | [Reference] | [Date] | [Owner] |
| EVD-002 | [Load Test / Report] | [Reference] | [Date] | [Owner] |

Evidence must be traceable to its source, collection period, environment, and relevant assessment finding. Protect credentials, personal data, and other sensitive information in evidence artifacts.

## 17. Review and Approval

| Role | Reviewer | Decision | Comments | Date |
|---|---|---|---|---|
| API Lead | [Name] | [Pending] | [Comments] | [Date] |
| Database Lead | [Name] | [Pending] | [Comments] | [Date] |
| Security Reviewer | [Name] | [Pending] | [Comments] | [Date] |
| Engineering Manager | [Name] | [Pending] | [Comments] | [Date] |

Approval decision values such as `Pending`, `Approved`, and `Rejected` represent governance decisions. They must not replace formal validation statuses.

## 18. Completion Checklist

- [ ] Assessment scope documented.
- [ ] API performance baseline collected.
- [ ] Database performance baseline collected.
- [ ] Slow queries and bottlenecks investigated.
- [ ] Root causes supported by evidence.
- [ ] Optimization recommendations documented.
- [ ] Security and reliability risks reviewed.
- [ ] Validation plan defined.
- [ ] Before-and-after measurements recorded after implementation.
- [ ] Rollback approach documented.
- [ ] Required approvals obtained.

## 19. Final Assessment Status

**Assessment Status:** [Not Started / In Progress / Under Review / Approved / Rejected / Completed]

**Overall Findings:** [Summary]

**Recommended Next Action:** [Action]

**Completion Date:** [YYYY-MM-DD]

**Final Reviewer:** [Name / Role]

---

**Document Control:** This template is a controlled Stage 14 assessment artifact. Changes to approved optimization scope, targets, or acceptance criteria must be reviewed and documented.
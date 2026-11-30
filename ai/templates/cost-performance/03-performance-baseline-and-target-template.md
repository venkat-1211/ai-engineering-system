# Performance Baseline and Target Template

**Template ID:** ST14-TPL-003
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Template
**Owner:** [Team / Department]
**Last Updated:** [YYYY-MM-DD]

---

## 1. Purpose

Use this template to establish current performance measurements and define measurable performance targets for an application, service, API, or infrastructure component.

It supports:

- Performance baseline creation.
- Service-level objective planning.
- Performance optimization.
- Capacity evaluation.
- Regression detection.
- Release readiness reviews.

## 2. Instructions

1. Identify the system and workload being measured.
2. Define the measurement period.
3. Record the testing or monitoring environment.
4. Capture current performance measurements.
5. Define measurable target values.
6. Identify the measurement tools and evidence.
7. Obtain technical review and approval.

Performance targets must be realistic and based on business requirements and system capacity.

## 3. System Information

| Field | Details |
|---|---|
| Project / Product | [Name] |
| Application / Service | [Name] |
| Component | [API / Database / Frontend / Worker / Other] |
| Environment | [Environment] |
| Version | [Version] |
| Technical Owner | [Name] |
| QA Owner | [Name] |
| Measurement Period | [Start – End Date] |
| Prepared By | [Name] |
| Preparation Date | [YYYY-MM-DD] |

## 4. Performance Objectives

**Business objective:**

[Describe the business reason for defining performance targets.]

**Technical objective:**

[Describe the expected performance improvement or service requirement.]

**Affected user journeys or workloads:**

- [Journey / Workload 1]
- [Journey / Workload 2]
- [Journey / Workload 3]

## 5. Environment and Test Configuration

| Configuration | Details |
|---|---|
| Application Infrastructure | [Details] |
| CPU Allocation | [Details] |
| Memory Allocation | [Details] |
| Database Configuration | [Details] |
| Storage Configuration | [Details] |
| Network Configuration | [Details] |
| Cache Configuration | [Details] |
| Browser / Device | [Details] |
| Test Tool | [Tool and Version] |
| Test Dataset | [Description] |

**Environment differences from production:**

[Document any differences that may affect results.]

## 6. Workload Profile

| Metric | Value |
|---|---|
| Total Test Users | [Value] |
| Concurrent Users | [Value] |
| Requests per Second | [Value] |
| Test Duration | [Duration] |
| Ramp-up Period | [Duration] |
| Request Payload Size | [Size] |
| Response Payload Size | [Size] |
| Dataset Size | [Size] |

**Workload assumptions:**

[Describe expected user behavior and workload distribution.]

## 7. Current Performance Baseline

| Metric | Current Measurement | Unit | Measurement Source |
|---|---:|---|---|
| Average Response Time | [Value] | [Unit] | [Source] |
| p50 Latency | [Value] | [Unit] | [Source] |
| p90 Latency | [Value] | [Unit] | [Source] |
| p95 Latency | [Value] | [Unit] | [Source] |
| p99 Latency | [Value] | [Unit] | [Source] |
| Throughput | [Value] | [Unit] | [Source] |
| Error Rate | [Value] | [%] | [Source] |
| CPU Utilization | [Value] | [%] | [Source] |
| Memory Utilization | [Value] | [%] | [Source] |
| Database Query Latency | [Value] | [Unit] | [Source] |

Use only metrics relevant to the component being evaluated.

## 8. Performance Targets

| Metric | Current Baseline | Target | Maximum Acceptable Limit |
|---|---:|---:|---:|
| p95 Latency | [Value] | [Value] | [Value] |
| p99 Latency | [Value] | [Value] | [Value] |
| Throughput | [Value] | [Value] | [Value] |
| Error Rate | [Value] | [Value] | [Value] |
| CPU Utilization | [Value] | [Value] | [Value] |
| Memory Utilization | [Value] | [Value] | [Value] |

**Target justification:**

[Explain the business or technical basis for each important target.]

## 9. Performance Constraints

Document known constraints.

| ID | Constraint | Impact | Proposed Mitigation |
|---|---|---|---|
| PC-001 | [Constraint] | [Impact] | [Mitigation] |
| PC-002 | [Constraint] | [Impact] | [Mitigation] |

## 10. Measurement and Monitoring Plan

| Metric | Monitoring Tool | Collection Frequency | Alert Threshold | Owner |
|---|---|---|---|---|
| API Latency | [Tool] | [Frequency] | [Threshold] | [Owner] |
| Error Rate | [Tool] | [Frequency] | [Threshold] | [Owner] |
| CPU | [Tool] | [Frequency] | [Threshold] | [Owner] |
| Memory | [Tool] | [Frequency] | [Threshold] | [Owner] |
| Database Latency | [Tool] | [Frequency] | [Threshold] | [Owner] |

## 11. Acceptance Criteria

Performance requirements are considered satisfied when:

- [ ] The agreed workload can be executed.
- [ ] Required performance targets are achieved.
- [ ] Error rates remain within acceptable limits.
- [ ] Resource consumption remains within approved limits.
- [ ] No critical functional defects are introduced.
- [ ] Results are reproducible.
- [ ] Supporting evidence is recorded.
- [ ] Required reviewers approve the results.

## 12. Risks and Limitations

**Known risks:**

- [Risk 1]
- [Risk 2]

**Measurement limitations:**

- [Limitation 1]
- [Limitation 2]

## 13. Supporting Evidence

| Evidence ID | Description | Location |
|---|---|---|
| EVD-001 | [Monitoring report] | [Reference] |
| EVD-002 | [Performance test report] | [Reference] |
| EVD-003 | [Infrastructure report] | [Reference] |

## 14. Review and Approval

| Role | Name | Decision | Date |
|---|---|---|---|
| Prepared By | [Name] | [Submitted] | [Date] |
| Performance Reviewer | [Name] | [Approved / Rejected] | [Date] |
| Technical Lead | [Name] | [Approved / Rejected] | [Date] |
| Final Approver | [Name] | [Approved / Rejected] | [Date] |

## 15. Final Baseline Status

**Status:** [Draft / Under Review / Approved / Rejected]

**Baseline Summary:**

[Summarize current system performance.]

**Target Summary:**

[Summarize approved performance objectives.]

**Next Review Date:** [YYYY-MM-DD]
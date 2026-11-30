# 07. Database Performance and Optimization

**Document ID:** ST14-CPO-007
**Stage:** Stage 14 — Cost, Performance & Resource Optimization
**Version:** 1.0
**Status:** Standard
**Document Type:** Database Performance Standard
**Owner:** Engineering Governance
**Review Frequency:** Annually or when significant database architecture changes occur

---

## 1. Purpose

This standard defines requirements for designing, measuring, maintaining, and optimizing database performance.

It establishes practices for efficient data access, query execution, indexing, connection management, storage utilization, and database scalability.

Objectives:

- Improve query execution performance.
- Reduce unnecessary database workload.
- Prevent inefficient data access patterns.
- Optimize database resource consumption.
- Improve connection management.
- Maintain data integrity.
- Support increasing data volumes.
- Reduce avoidable database expenditure.

## 2. Scope

This standard applies to:

- MySQL and MariaDB.
- PostgreSQL.
- Microsoft SQL Server.
- Oracle Database.
- MongoDB.
- Redis.
- Other relational databases.
- Document databases.
- Key-value databases.
- Managed database platforms.
- Database replicas and distributed database systems.

Technology-specific recommendations must be adapted to the selected database engine.

## 3. Database Performance Principles

### 3.1 Query Efficiency

Queries must retrieve and modify only the data required by the business operation.

### 3.2 Index Appropriateness

Indexes should support important access patterns without introducing unnecessary storage and write overhead.

### 3.3 Data Integrity

Optimization must preserve database constraints, transactional correctness, and consistency requirements.

### 3.4 Measured Optimization

Query changes must be evaluated using execution plans and relevant performance measurements.

### 3.5 Controlled Database Changes

Schema and configuration changes must follow appropriate review, backup, migration, and recovery procedures.

## 4. Database Performance Baselines

Establish relevant measurements:

- Query execution time.
- Query throughput.
- Slow query count.
- Active connections.
- Connection wait time.
- CPU utilization.
- Memory utilization.
- Disk I/O.
- Storage utilization.
- Cache hit ratio.
- Lock contention.
- Replication lag, where applicable.

Measurement should reflect representative workloads.

## 5. Query Optimization

### 5.1 Avoid Unnecessary Data Retrieval

Avoid selecting unnecessary columns or records.

Use appropriate filters and pagination for large datasets.

### 5.2 Query Execution Plans

Use database execution plans to understand:

- Table access methods.
- Index usage.
- Join operations.
- Estimated and actual row counts.
- Sorting operations.
- Temporary table usage.
- Expensive execution steps.

Execution-plan interpretation must consider the database engine and its version.

### 5.3 Join Optimization

Review:

- Join conditions.
- Join cardinality.
- Filtering order.
- Supporting indexes.
- Unnecessary joins.
- Duplicate result generation.

### 5.4 Avoid Repeated Queries

Identify repeated database operations caused by inefficient application logic.

Avoid unnecessary queries inside loops.

### 5.5 N+1 Query Problems

Identify application access patterns that generate repeated queries for related records.

Use appropriate eager loading, batching, or alternative query strategies.

### 5.6 Pagination

Use appropriate pagination strategies for large datasets.

Where appropriate, evaluate cursor-based pagination rather than expensive offset pagination.

Pagination must preserve correct ordering and expected application behavior.

## 6. Index Management

### 6.1 Index Selection

Create indexes based on actual query patterns and measured requirements.

Evaluate:

- Filter columns.
- Join columns.
- Sorting columns.
- Composite access patterns.
- Uniqueness requirements.

### 6.2 Index Costs

Indexes introduce costs:

- Additional storage.
- Increased write overhead.
- Index maintenance.
- Additional memory requirements.

Avoid adding indexes without evaluating their operational impact.

### 6.3 Composite Indexes

Composite indexes must be designed according to query patterns and the database engine's indexing behavior.

### 6.4 Unused Indexes

Review unused or redundant indexes where reliable statistics are available.

Before removing an index, verify dependencies, constraints, and infrequent but important queries.

## 7. Database Schema Design

Schema design should consider:

- Data types.
- Nullability.
- Primary keys.
- Foreign keys.
- Uniqueness.
- Normalization.
- Data growth.
- Query access patterns.
- Retention requirements.

Denormalization may be considered when justified by measurable performance requirements and acceptable consistency trade-offs.

Schema changes must preserve data integrity.

## 8. Connection Management

Applications must manage database connections responsibly.

Evaluate:

- Connection pooling.
- Maximum connections.
- Idle connection timeout.
- Connection reuse.
- Connection acquisition time.
- Connection leaks.
- Long-running transactions.

Connection pool sizing must consider application concurrency and database capacity.

Uncontrolled connection creation must be avoided.

## 9. Transaction Optimization

Transactions should:

- Include only required operations.
- Remain open for an appropriate duration.
- Avoid unnecessary external service calls.
- Use suitable isolation levels.
- Handle rollback conditions.
- Prevent unintended lock contention.

Do not weaken transaction isolation without evaluating consistency and concurrency implications.

## 10. Locking and Concurrency

Monitor:

- Deadlocks.
- Lock waits.
- Long-running transactions.
- Row-level contention.
- Table-level locking behavior.
- Concurrent write conflicts.

When contention occurs, investigate the root cause rather than simply increasing resource capacity.

## 11. Database Caching

Evaluate appropriate caching mechanisms for frequently accessed data.

Consider:

- Query result caching where supported.
- Application-level caching.
- Redis or equivalent distributed caches.
- Read replicas.
- Materialized views where supported.

Caching must define:

- Cache key.
- Expiration policy.
- Invalidation strategy.
- Consistency expectations.
- Failure behavior.

Caching must not expose stale or unauthorized data.

## 12. Database Storage Optimization

Evaluate:

- Table growth.
- Index growth.
- Data retention.
- Historical records.
- Temporary data.
- Backup storage.
- Archival requirements.
- Database storage tiers.

Data deletion and archival must respect business, legal, security, and recovery requirements.

## 13. Read and Write Scaling

Where workload requires it, evaluate:

- Read replicas.
- Connection pooling.
- Query distribution.
- Partitioning.
- Sharding.
- Workload separation.
- Asynchronous processing.

Scaling mechanisms must account for consistency, replication lag, failover behavior, and operational complexity.

## 14. Database Backup and Recovery

Database optimization must preserve appropriate:

- Backup frequency.
- Backup retention.
- Encryption.
- Recovery testing.
- Point-in-time recovery where required.
- Replication protection.
- Recovery objectives.

A performance optimization must not silently reduce recovery capabilities.

## 15. Database Migration Performance

Large migrations should consider:

- Table size.
- Locking behavior.
- Migration duration.
- Available disk space.
- Application compatibility.
- Rollback or forward-recovery strategy.
- Production workload.

Where appropriate, use staged or online migration techniques supported by the selected database engine.

Migration plans must include verification of data integrity.

## 16. Database Performance Testing

Relevant tests include:

- Query benchmarks.
- Concurrent query tests.
- Read workload tests.
- Write workload tests.
- Mixed workload tests.
- Data volume tests.
- Migration tests.
- Recovery tests.

Test conditions should document database version, configuration, dataset, and workload.

## 17. Database Security Considerations

Database optimization must preserve:

- Authentication.
- Authorization.
- Least-privilege access.
- Encryption.
- Audit logging.
- Secure connection handling.
- Backup protection.
- Data retention controls.

Performance requirements must not justify unsafe access permissions or removal of essential security controls.

## 18. Roles and Responsibilities

### Database Engineer

- Reviews database configuration.
- Investigates slow queries.
- Maintains index strategy.
- Reviews storage and connection usage.
- Validates database optimization.

### Software Developer

- Implements efficient queries.
- Avoids unnecessary database access.
- Uses appropriate transaction handling.
- Reports database performance problems.

### Engineering Lead

- Reviews database architecture decisions.
- Evaluates performance and consistency trade-offs.

### Infrastructure / DevOps Engineer

- Monitors database infrastructure.
- Reviews resource utilization.
- Supports backup and recovery operations.

### QA / Performance Engineer

- Executes database-related performance tests.
- Validates application behavior after optimization.

## 19. Required Records

Maintain where applicable:

1. Database performance baseline.
2. Slow query analysis.
3. Query execution-plan evidence.
4. Index inventory.
5. Connection utilization report.
6. Schema change record.
7. Database migration plan.
8. Backup and recovery evidence.
9. Performance test results.
10. Optimization validation report.

## 20. Exceptions

An exception must document:

- Affected database.
- Requirement not met.
- Technical justification.
- Data integrity impact.
- Security and recovery risks.
- Compensating controls.
- Responsible owner.
- Authorized approver.
- Review date.

## 21. Definition of Done

A database optimization is complete when:

- The performance problem is documented.
- Baseline measurements are available or limitations are stated.
- The query or resource bottleneck is identified.
- The proposed change is reviewed.
- Data integrity is preserved.
- Security requirements remain satisfied.
- Relevant tests are completed.
- Performance results are recorded.
- Recovery considerations are addressed.
- Required approvals are documented.

## 22. Relationship With Other Standards

This standard complements:

- Stage 12 — Architecture & System Design.
- Stage 13 — Product Engineering & Business Requirements, particularly the Non-Functional Requirements topic.
- Stage 14 — Application Runtime Performance.
- Stage 14 — API and Integration Performance.
- Stage 14 — Performance Testing and Benchmarking.
- Stage 7 — Observability and Operations, for general database monitoring, metrics, and telemetry practices.
- Stage 14 — Cost Monitoring, Alerts and Anomaly Detection, for cost-specific monitoring and anomaly detection.

## 23. Final Standard

Database performance must be managed through efficient data access, appropriate schema and index design, responsible connection management, and continuous measurement.

Database optimization must preserve data integrity, security, availability, and recoverability.

**End of Standard — ST14-CPO-007**
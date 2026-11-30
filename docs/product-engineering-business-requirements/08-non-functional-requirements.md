
# 08. Non-Functional Requirements Engineering

**Document ID:** ST13-PE-008  
**Stage:** 13 — Product Engineering & Business Requirements  
**Status:** Standard  
**Version:** 1.0

## 1. Purpose

This standard defines how teams identify, document, prioritize, validate, and maintain non-functional requirements (NFRs).

Functional requirements describe what a system must do. Non-functional requirements describe the measurable quality, constraints, and operating characteristics under which the system must perform.

NFRs must be considered during discovery and architecture—not postponed until final testing.

## 2. Scope

This standard applies to:

- Web applications and public websites.
- Mobile and desktop applications.
- APIs and integrations.
- SaaS products and multi-tenant platforms.
- Internal business systems.
- Data processing and automation systems.
- AI-enabled products and services.

## 3. Core principles

1. Every important NFR should be measurable or objectively verifiable.
2. Requirements must reflect actual business and user needs.
3. Quality expectations must be agreed before implementation.
4. Security, privacy, and compliance requirements cannot be removed merely to reduce delivery scope.
5. NFRs must be traceable to verification evidence.
6. Targets must not be invented by an AI assistant or development team.
7. Trade-offs must be documented and approved by authorized stakeholders.

## 4. NFR categories

Consider the following categories during requirements discovery.

### 4.1 Performance

Define expectations for:

- Page and screen response time.
- API response time.
- Database query performance.
- Background job completion.
- File upload and download.
- Report generation.
- Search and filtering.
- Batch processing.

Specify percentile measurements where appropriate, such as p50, p95, and p99.

Avoid vague statements such as "the application must be fast."

### 4.2 Scalability

Describe expected changes in:

- Number of users.
- Concurrent sessions.
- Requests per second.
- Data volume.
- File storage.
- Background processing.
- Tenant count.
- Integration traffic.

Distinguish current capacity from expected future growth.

### 4.3 Availability

Define:

- Required service availability.
- Planned maintenance expectations.
- Critical operating hours.
- Service dependencies.
- Acceptable service interruption.
- Monitoring and escalation requirements.

Do not confuse an internal availability objective, an SLO, and a contractual SLA.

### 4.4 Reliability

Describe how consistently the system must complete expected operations.

Consider:

- Transaction completion.
- Data consistency.
- Duplicate request handling.
- Retry behavior.
- Failure detection.
- Recovery from interrupted operations.

### 4.5 Resilience

Define behavior during failures involving:

- Network connectivity.
- External APIs.
- Database availability.
- Message queues.
- Storage services.
- Application instances.
- Third-party services.

Specify graceful degradation, retry limits, circuit breakers, and recovery behavior where applicable.

### 4.6 Security

Coordinate security and compliance requirements with Stage 6 — Engineering Governance, Risk & Compliance and Stage 10 — AI Security & Threat Modeling.

Consider:

- Authentication.
- Authorization.
- Session management.
- Encryption.
- Secure configuration.
- Audit logging.
- Input validation.
- Secrets management.
- Vulnerability management.
- Security monitoring.

### 4.7 Privacy

Define:

- Personal data collected.
- Purpose of collection.
- Data minimization.
- Consent requirements where applicable.
- Data retention.
- Data deletion.
- Access restrictions.
- Data export.
- Third-party data sharing.
- Privacy incident handling.

### 4.8 Accessibility

Identify applicable accessibility expectations.

Consider:

- Keyboard navigation.
- Screen-reader compatibility.
- Semantic markup.
- Color contrast.
- Form labels.
- Focus visibility.
- Error identification.
- Alternative text.
- Responsive zoom and text resizing.

Do not claim accessibility compliance without appropriate evaluation and evidence.

### 4.9 Usability

Consider:

- Task completion.
- Navigation clarity.
- Error prevention.
- Form complexity.
- User feedback.
- Learning requirements.
- Mobile usability.
- Consistency across workflows.

### 4.10 Maintainability

Define expectations for:

- Code readability.
- Modular architecture.
- Documentation.
- Testability.
- Dependency management.
- Upgradeability.
- Configuration management.
- Technical debt management.

### 4.11 Compatibility and portability

Identify supported:

- Browsers.
- Operating systems.
- Mobile devices.
- Screen sizes.
- API versions.
- Database platforms.
- Deployment environments.
- File formats.

### 4.12 Observability and operability

Coordinate with Stage 7.

Consider:

- Structured logs.
- Metrics.
- Distributed traces.
- Health checks.
- Alerting.
- Audit events.
- Operational dashboards.
- Incident diagnostics.

### 4.13 Data integrity and quality

Define expectations for:

- Referential integrity.
- Validation.
- Uniqueness.
- Accuracy.
- Completeness.
- Consistency.
- Duplicate prevention.
- Data migration verification.

### 4.14 Backup and recovery

Define:

- Backup frequency.
- Backup retention.
- Backup encryption.
- Restoration testing.
- Recovery Time Objective (RTO).
- Recovery Point Objective (RPO).
- Disaster recovery responsibilities.

Targets must be agreed and supported by the actual infrastructure.

### 4.15 Localization and internationalization

Consider:

- Language support.
- Date and time formats.
- Time zones.
- Currency.
- Number formatting.
- Character encoding.
- Translation workflows.
- Regional content requirements.

### 4.16 Legal and regulatory constraints

Identify applicable contractual, legal, industry, and regulatory obligations.

Record the source of each obligation and obtain appropriate specialist review.

Do not assume a particular regulation applies without confirming the product context and jurisdiction.

## 5. Writing measurable NFRs

Use this structure:

> The system shall [required quality behavior] under [defined conditions], measured by [measurement method], with an acceptance threshold of [approved target].

Example:

> The API shall return the customer-search response within the approved latency threshold under the agreed representative workload, measured using production-like performance testing.

The example intentionally does not prescribe a numerical threshold. The product team must obtain and approve the actual target.

## 6. Quality attribute scenario

Use the following scenario structure:

| Element | Description |
|---|---|
| Stimulus | Event or condition that triggers the requirement |
| Environment | Conditions under which it occurs |
| Response | Expected system behavior |
| Response measure | Observable acceptance threshold |

Example:

- Stimulus: A user submits a report-generation request.
- Environment: The system is operating under the agreed workload.
- Response: The system accepts the request and provides a trackable status.
- Response measure: Completion and response thresholds are defined and approved by the product owner.

## 7. Performance and capacity assumptions

Every performance requirement should identify, where relevant:

- Workload profile.
- Concurrent user assumptions.
- Request volume.
- Data volume.
- Test environment.
- External dependency assumptions.
- Measurement duration.
- Percentile measurement.
- Resource consumption.
- Acceptance criteria.

Do not compare performance results from materially different environments without documenting the differences.

## 8. NFR prioritization

Prioritize NFRs using:

- Business criticality.
- User impact.
- Security and privacy risk.
- Legal obligations.
- Failure consequences.
- Technical dependencies.
- Implementation cost.
- Verification complexity.

A low-frequency requirement may still be critical when failure has severe consequences.

## 9. Trade-off management

Examples of possible trade-offs:

- Performance versus infrastructure cost.
- Availability versus consistency.
- Security controls versus workflow convenience.
- Flexibility versus maintainability.
- Feature scope versus operational complexity.

For each significant trade-off, document:

1. The competing objectives.
2. Available options.
3. Risks and consequences.
4. Supporting evidence.
5. Recommended decision.
6. Decision owner.
7. Approval status.

AI-generated trade-off recommendations are advisory only.

## 10. Verification methods

Select suitable verification methods:

- Automated performance tests.
- Load and stress tests.
- Security assessments.
- Accessibility evaluations.
- Recovery exercises.
- Compatibility tests.
- Reliability tests.
- Code quality analysis.
- Operational simulations.
- Manual acceptance testing.

Each requirement must identify its verification approach.

## 11. NFR acceptance

An NFR is accepted only when:

- Its wording is clear.
- Its measurement method is defined.
- Its target has been approved.
- Its implementation is complete.
- Verification evidence is available.
- Known exceptions are documented.
- The authorized reviewer accepts the result.

## 12. AI-assisted NFR drafting

AI may:

- Suggest relevant NFR categories.
- Identify vague statements.
- Improve requirement wording.
- Propose test scenarios.
- Identify missing assumptions.
- Compare documented requirements.

AI must not:

- Invent performance targets.
- Claim regulatory compliance.
- Approve risk acceptance.
- Claim a test passed without evidence.
- Remove security requirements without authorization.

## 13. Required NFR record

Each NFR should contain:

- Requirement ID.
- Category.
- Requirement statement.
- Business justification.
- Priority.
- Measurement method.
- Approved target.
- Workload or environment assumptions.
- Verification method.
- Owner.
- Dependencies.
- Status.
- Evidence reference.
- Approval record.

## 14. Related standards

- [docs/product-engineering-business-requirements/06-requirements-engineering.md](06-requirements-engineering.md)
- [docs/product-engineering-business-requirements/07-functional-requirements-and-business-rules.md](07-functional-requirements-and-business-rules.md)
- [docs/product-engineering-business-requirements/09-user-stories-and-acceptance-criteria.md](09-user-stories-and-acceptance-criteria.md)
- Stage 6 — Engineering Governance, Risk & Compliance.
- Stage 7 — Observability and Operations.
- Stage 9 — Testing and Quality Assurance.
- Stage 10 — AI Security & Threat Modeling ([docs/ai-security/README.md](../ai-security/README.md)).
- Stage 12 — Architecture and System Design.

## 15. Completion criteria

- [ ] Relevant NFR categories have been evaluated.
- [ ] Critical NFRs are measurable.
- [ ] Targets have authorized approval.
- [ ] Security and privacy expectations are included.
- [ ] Verification methods are defined.
- [ ] Dependencies and trade-offs are documented.
- [ ] Acceptance evidence is traceable.

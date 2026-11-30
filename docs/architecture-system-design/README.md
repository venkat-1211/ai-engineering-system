# Architecture & System Design — Stage Guide

## Scope
System structure, boundaries, data, interfaces, quality attributes, decisions, and architectural change for web applications, APIs, mobile backends, data platforms, and AI-enabled systems.

## Design sequence
1. Discover business and current system context.
2. Capture stakeholders, use cases, constraints, and quality-attribute scenarios.
3. Identify domain boundaries, data ownership, interfaces, and trust boundaries.
4. Compare architecture options and trade-offs.
5. Record material decisions in ADRs.
6. Review security, reliability, performance, cost, delivery, and operability.
7. Define validation evidence and an evolution path.

## Cross-stage alignment
Stage 3 technology standards; Stage 4 lifecycle and requirements; Stage 6 governance and approvals; Stage 7 operations and reliability; Stage 9 testing and quality evidence; Stage 10 AI security; Stage 11 CI/CD and release safety.

## Standards
1. `docs/architecture-system-design/01-architecture-principles.md` — architecture principles, quality attributes, constraints vs. assumptions.
2. `docs/architecture-system-design/02-architecture-styles-and-tradeoffs.md` — architectural styles and trade-off evaluation.
3. `docs/architecture-system-design/03-clean-architecture-and-boundaries.md` — dependency direction and boundary discipline.
4. `docs/architecture-system-design/04-domain-driven-design.md` — strategic and tactical domain modeling.
5. `docs/architecture-system-design/05-solid-and-design-patterns.md` — SOLID heuristics and pragmatic patterns.
6. `docs/architecture-system-design/06-data-architecture-and-modeling.md` — data ownership, modeling, lifecycle, and schema evolution.
7. `docs/architecture-system-design/07-api-and-integration-architecture.md` — API/event contracts, versioning, and integration safety.
8. `docs/architecture-system-design/08-distributed-systems-and-resilience.md` — partial failure, timeouts, retries, idempotency, consistency.
9. `docs/architecture-system-design/09-caching-messaging-and-async.md` — caching, messaging semantics, queues, outbox/inbox.
10. `docs/architecture-system-design/10-scalability-and-performance-design.md` — workload modeling, profiling, budgets, scaling, cost.
11. `docs/architecture-system-design/11-observability-and-operability.md` — telemetry, SLIs/SLOs, operability, AI telemetry.
12. `docs/architecture-system-design/12-architecture-decision-records.md` — ADR structure, history, and human approval.
13. `docs/architecture-system-design/13-architecture-review-and-governance.md` — proportionate architecture review and governance.
14. `docs/architecture-system-design/14-evolution-and-migration.md` — incremental migration, strangler/expand-contract, rollback limits.

Architecture is a set of consequential decisions, not just a diagram. Prefer evidence over fashion, explicit trade-offs over slogans, and incremental validation over speculative complexity.

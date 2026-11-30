# 08 — Distributed Systems and Resilience

Networks introduce latency, partial failure, duplication, reordering, partitions, and uncertain outcomes. A timeout does not prove a remote operation did not complete.

Use bounded timeouts; retries only for transient failures with attempt limits, backoff, jitter, and an overall deadline; idempotency keys; circuit breakers; bulkheads; rate limiting/backpressure; graceful degradation; and reconciliation where appropriate.

Choose strong or eventual consistency intentionally. Define ordering, conflict resolution, ownership, and user-visible behavior. Use sagas/process managers for multi-step workflows that exceed a local transaction. Avoid infinite retries, retry storms, hidden synchronous chains, unbounded queues, and fallbacks that violate business invariants.

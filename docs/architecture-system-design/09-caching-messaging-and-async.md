# 09 — Caching, Messaging, and Asynchronous Processing

Caching design must define keys, scope, TTL, invalidation, stale-data tolerance, privacy boundaries, and cache-failure behavior. Treat caches as derived data unless explicitly designed otherwise. Prevent stampedes with coalescing, jitter, or controlled refresh.

Messaging design must define ownership, schemas, producers/consumers, delivery semantics, ordering, retention, replay, dead-letter policy, and operational owner. Assume duplicate delivery unless end-to-end exactly-once behavior is demonstrated. Use idempotent handlers, bounded processing, poison-message isolation, and observability.

Expose workflow status/correlation IDs when needed. Define timeout, cancellation, retry, compensation, and manual recovery. Consider transactional outbox/inbox patterns where database writes and event delivery must remain consistent. Do not add brokers or distributed caches without a concrete need and operator.

# 07 — API and Integration Architecture

Define operation semantics, schemas, validation, authentication, authorization, error format, pagination, filtering, rate limits, idempotency, and versioning/deprecation.

Synchronous HTTP/RPC requires bounded timeouts and retry policy. Messaging requires delivery semantics, ordering, schema evolution, dead-letter handling, and replay. Webhooks require signature validation, replay protection, safe retries, and delivery status. Batch/file exchange requires format, encryption, integrity, schedule, reconciliation, and retention.

Prefer additive compatible changes. Do not silently change field meaning, requiredness, or error behavior. Use contract tests for critical integrations. Protect credentials, validate untrusted inputs, limit payloads/rates, and avoid leaking internal errors. Define nullability, units, time zones, and enum evolution precisely.

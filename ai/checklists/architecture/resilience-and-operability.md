# Resilience and Operability Checklist

- [ ] Critical dependencies and failure modes are identified.
- [ ] Timeouts and bounded retries with backoff/jitter are defined.
- [ ] Idempotency and duplicate-delivery behavior are defined.
- [ ] Circuit breakers, bulkheads, backpressure, or graceful degradation are considered.
- [ ] Queue limits, dead-letter handling, replay, and reconciliation are defined where applicable.
- [ ] SLIs/SLOs or measurable operational targets are assigned.
- [ ] Logs, metrics, traces, correlation, and alert ownership are defined.
- [ ] Capacity, scaling, backup, restore, and recovery are addressed.
- [ ] Runbooks and escalation paths have owners.
- [ ] Recovery and failure behavior will be tested, not merely documented.

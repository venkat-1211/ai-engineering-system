# 11 — Observability and Operability

Logs capture events; metrics aggregate rates/errors/saturation/latency/business outcomes; traces show end-to-end paths. Define SLIs/SLOs where appropriate. Use correlation IDs, structured actionable telemetry, and controls for cardinality, sensitive payloads, retention, access, sampling, and cost.

Document dependencies, health/readiness, startup/shutdown, capacity, scaling, backup/restore, recovery, alert ownership, runbooks, and escalation. Distinguish user errors, dependency failures, timeouts, saturation, and internal defects. Alerts need actionable symptoms and owners.

For AI/agent systems, record model/provider and workflow versions, tool outcomes, evaluation results, safety interventions, and token/cost metrics without exposing secrets or sensitive content. A runbook is not proof recovery has been tested.

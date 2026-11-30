# 02 — Architecture Styles and Trade-offs

- Layered / n-tier: clear responsibilities; watch pass-through layers and dependency leakage.
- Modular monolith: one deployable unit with strong internal boundaries; often practical for cohesive products and small teams.
- Microservices: independent deployment and ownership; adds network failure, distributed data, observability, and operational cost.
- Event-driven: decoupled producers/consumers; requires schema governance, delivery semantics, ordering, replay, and eventual-consistency handling.
- Serverless: managed execution; assess runtime limits, cold starts, vendor coupling, observability, and cost.
- Hexagonal / ports-and-adapters: isolate core policy from external mechanisms.
- Client-server / BFF: separate client experience from backend capabilities; assess duplicated orchestration and API ownership.

Evaluate domain cohesion, team ownership, deployment independence, consistency, latency, availability, security, lifecycle cost, operational maturity, and migration risk. Do not split a monolith solely because it is growing. Record alternatives, rationale, consequences, and reconsideration triggers.

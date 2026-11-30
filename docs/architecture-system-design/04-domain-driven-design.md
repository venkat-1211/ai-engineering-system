# 04 — Domain-Driven Design

Discover the domain through stakeholder interviews, workflow observation, vocabulary, policy examples, and event timelines.

Strategic concepts: domain, subdomain, bounded context (consistent model/language boundary), and context map (relationships between contexts).

Tactical concepts: entities for identity/lifecycle; value objects for attribute-defined values; aggregates to protect invariants; domain services for operations not naturally owned by one entity; repositories as domain-facing abstractions where justified; domain events for meaningful facts.

Keep aggregates small and protect invariants within a clear transaction boundary. Cross-aggregate workflows may need eventual consistency and process coordination. Capture commands/events, policies, language, contexts, data ownership, and contracts; validate with domain experts. DDD is not mandatory ceremony.

# 03 — Clean Architecture and Boundaries

Business policy should not depend directly on frameworks, databases, UI components, or vendor SDKs. Outer layers implement interfaces required by inner policy.

Typical responsibilities: presentation (transport/UI mapping); application (use-case orchestration and transaction coordination); domain (business rules and invariants); infrastructure (persistence, messaging, external APIs, framework adapters).

Keep framework types at edges; avoid exposing persistence models as public API contracts by default; validate at trust boundaries; enforce domain invariants in domain policy; avoid shared mutable state and cyclic dependencies; make cross-module calls explicit. Test domain policy independently where practical, adapters against contracts, persistence with integration tests, and critical journeys end-to-end. Folder structure alone does not prove clean architecture.

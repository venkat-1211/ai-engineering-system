# 06 — Data Architecture and Modeling

Assign an authoritative owner for each business data concept. Define who may create, update, read, replicate, and delete it. Avoid multiple writable sources of truth without an explicit consistency protocol.

Model entities, identifiers, relationships, constraints, lifecycle, and invariants. Normalize for integrity; denormalize only for measured needs with synchronization strategy. Choose indexes from query patterns and write costs.

Document classification, collection purpose, minimization, consent/legal basis where applicable, retention, archival, deletion, export, backup, restore, and audit. State transaction boundaries and consistency. For cross-service workflows define idempotency, retries, reconciliation, and compensation.

For rolling schema changes use expand-and-contract: add compatible schema, deploy compatible readers/writers, migrate, verify, then remove obsolete schema. Include rollback and data-recovery constraints.

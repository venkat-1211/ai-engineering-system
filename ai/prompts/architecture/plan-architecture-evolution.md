# Prompt — Plan Incremental Architecture Evolution

Create a safe staged migration plan from verified current state to approved target state. Do not implement or deploy. Preserve behavior unless requirements change. Identify irreversible data changes and human approval gates. Do not assume rollback is possible after destructive transformations.

Map dependencies and consumers; define increments; select suitable techniques (strangler, expand-and-contract, branch by abstraction, feature flags, shadow traffic); define coexistence, reconciliation, cutover, rollback/forward recovery, monitoring, communications, and retirement criteria.

Output current/target delta, migration sequence, dependency map, per-step acceptance evidence, risk register, rollback limits, owners, approval gates, and completion criteria.

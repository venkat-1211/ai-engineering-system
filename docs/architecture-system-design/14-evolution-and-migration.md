# 14 — Architecture Evolution and Migration

Prefer incremental observable changes with rollback or forward-recovery plans. Plan: establish current state/target outcomes; map dependencies, data, consumers, compatibility; break into reversible increments; define coexistence/cutover; validate data and reconciliation; define rollback limits; assign monitoring, ownership, communications, and decision gates; verify outcomes and retire obsolete paths.

Techniques: strangler pattern, expand-and-contract, branch by abstraction, shadow traffic, and feature flags with owner/expiry/safe defaults.

Watch for dual writes, inconsistent sources of truth, irreversible transformations, hidden consumers, long-lived flags, and unclear rollback criteria. Define measurable exit criteria, evidence, cleanup, and post-migration ownership. Deployment alone does not mean migration is complete.

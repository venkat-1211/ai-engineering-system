# Stage 12 Addendum — Architecture & System Design (Merged)

> **Status: Reference-only historical aid (Merged).** Applicable Stage 12 instructions have been integrated into root `AGENTS.md` (Section 2 and Section 14). Root `AGENTS.md` remains the single active root instruction file; this addendum supplements and never replaces `AGENTS.md` or earlier stages.

## Mandatory behavior
1. Begin with business outcomes, user journeys, system context, constraints, current-state evidence, and measurable quality attributes.
2. Distinguish verified facts, assumptions, constraints, risks, and recommendations. Cite repository evidence for claims about current implementation.
3. Prefer the simplest architecture that meets demonstrated requirements. Do not introduce microservices, event streaming, distributed transactions, or infrastructure without justified need.
4. Make module boundaries explicit; direct dependencies toward stable abstractions and domain policy; prevent cycles.
5. Define ownership for data, APIs, events, security boundaries, and operations.
6. Evaluate security, privacy, reliability, performance, scalability, cost, operability, and maintainability together.
7. Compare viable alternatives for material decisions. Record context, decision, consequences, risks, and rejected options in ADRs.
8. Design for failure: timeouts, bounded retries, idempotency, backpressure, graceful degradation, recovery, and observability where applicable.
9. Treat API/event contracts as versioned interfaces. Define compatibility, validation, authentication, authorization, error behavior, and deprecation.
10. Treat data lifecycle, retention, deletion, migration, consistency, backup, restore, and access controls as architecture concerns.
11. Do not infer runtime behavior from diagrams or documentation. Mark unverified claims and propose validation.
12. Preserve established conventions and earlier stage requirements. Ask a human when conflicts are ambiguous.

## AI-agent constraints
- Inspect before proposing. Never fabricate services, traffic, SLAs, dependencies, or existing architecture.
- Do not change code, infrastructure, schema, network, access control, or production without explicit authorization.
- Never approve your own high-impact design or release. Escalate irreversible, security-sensitive, privacy-sensitive, and production-impacting choices to a human.
- Keep secrets, credentials, personal data, and sensitive production values out of artifacts.
- Label generated diagrams/models as proposed until validated.

## Required outputs for substantial design
System context; constraints/assumptions; quality scenarios; component boundaries and dependency direction; data ownership/lifecycle; API/event contracts; security/trust boundaries; failure-mode/operational design; options and ADRs; risks, open questions, validation plan, and human approval points.

## Integration
Merge this section into the existing root `AGENTS.md` without deleting, replacing, or weakening existing instructions. Preserve all prior content. If safe merging is ambiguous, stop and report the ambiguity.

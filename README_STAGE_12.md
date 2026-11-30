# Stage 12 — Architecture & System Design

Purpose: establish evidence-based architecture practices for software and AI-enabled systems. This package contains standards, templates, checklists, and AI prompts; it does not implement or deploy applications.

## Inventory
- `AGENTS_STAGE_12_ADDENDUM.md`
- `docs/architecture-system-design/README.md`
- `docs/architecture-system-design/01-architecture-principles.md` through `docs/architecture-system-design/14-evolution-and-migration.md`
- `ai/templates/architecture/` — 7 templates
- `ai/checklists/architecture/` — 4 checklists
- `ai/prompts/architecture/` — 6 constrained prompts

## Workflow
Discover current state and business context; capture constraints and quality attributes; define boundaries and ownership; compare viable options; record material decisions in ADRs; review security, reliability, performance, cost, operability, and delivery; validate with evidence.

## Integration
Merge the addendum into the existing root `AGENTS.md`; never replace it. Preserve all earlier stage instructions and project-specific rules. Do not overwrite root `README.md`. Follow integration with an independent read-only audit.

## Definition of done
All package files exist and are non-empty; assumptions and trade-offs are explicit; earlier stages remain intact; human approval remains required for consequential decisions; no implementation, deployment, or Git mutation occurs during integration/audit.

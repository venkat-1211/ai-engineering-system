# AI Engineering System — Stage 1

Universal foundation for AI-assisted software development.

## Included
- `AGENTS.md`: common repository-level instructions for coding agents.
- `docs/AI_ENGINEERING_STANDARD.md`: global engineering, security, quality and collaboration standards.
- `docs/AI_DEVELOPMENT_WORKFLOW.md`: controlled workflow for AI-assisted changes.
- `ai/checklists/TASK_COMPLETION_CHECKLIST.md`: evidence-based completion checklist.
- `ai/checklists/SECURITY_BASELINE_CHECKLIST.md`: baseline security review checklist.

## Installation

1. Extract this folder.
2. Copy `AGENTS.md`, `docs/`, and `ai/` into the root of an existing project.
3. If the project already has an `AGENTS.md`, merge the instructions rather than overwriting project-specific rules.
4. Commit the standards to version control.
5. Instruct your coding agent to read `AGENTS.md` and the linked standards before making changes.

## Important
This is the universal foundation only. Do not add framework-specific commands or architecture conventions here. Those belong in later stages (technology standards and project-specific instructions).

Different coding agents support different instruction-file conventions. Stage 2 will add tool-specific adapters such as Copilot instructions and Claude Code guidance while keeping this standard as the shared source of truth.

## Recommended first-use prompt

> Read the repository's `AGENTS.md` and all documents it references. Do not modify application code yet. Inspect the existing repository and report: (1) current architecture, (2) existing conventions, (3) test and quality commands discovered from project files, (4) security-sensitive areas, (5) conflicts between the repository and the AI Engineering Standard, and (6) any missing information that requires my decision. Do not invent commands or claim tests have passed unless you execute them. Wait for approval before implementation.

## Repository Navigation (Stages 1–15)

For canonical repository-wide governance and AI coding agent instructions, see [AGENTS.md](AGENTS.md).

| Stage | Domain | Stage Guide |
|---|---|---|
| Stage 1 | Universal AI Engineering Foundation | [README.md](README.md) & [AGENTS.md](AGENTS.md) |
| Stage 2 | Tool Adapters & Agent Instruction Map | [README_STAGE_2.md](README_STAGE_2.md) |
| Stage 3 | Technology-Specific Engineering Standards | [README_STAGE_3.md](README_STAGE_3.md) |
| Stage 4 | Project Engineering Workflow | [README_STAGE_4.md](README_STAGE_4.md) |
| Stage 5 | Multi-Agent Orchestration | [README_STAGE_5.md](README_STAGE_5.md) |
| Stage 6 | Engineering Governance, Risk & Compliance | [README_STAGE_6.md](README_STAGE_6.md) |
| Stage 7 | Production Operations, Observability & Reliability | [README_STAGE_7.md](README_STAGE_7.md) |
| Stage 8 | Knowledge Management & Continuous Learning | [README_STAGE_8.md](README_STAGE_8.md) |
| Stage 9 | Testing, Evaluation & Quality Assurance | [README_STAGE_9.md](README_STAGE_9.md) |
| Stage 10 | AI Security, Threat Modeling & Adversarial Testing | [README_STAGE_10.md](README_STAGE_10.md) |
| Stage 11 | DevOps, CI/CD & Release Engineering | [README_STAGE_11.md](README_STAGE_11.md) |
| Stage 12 | Architecture & System Design | [README_STAGE_12.md](README_STAGE_12.md) |
| Stage 13 | Product Engineering & Business Requirements | [README_STAGE_13.md](README_STAGE_13.md) |
| Stage 14 | Cost, Performance & Resource Optimization | [README_STAGE_14.md](README_STAGE_14.md) |
| Stage 15 | Enterprise Integration & Final System Validation *(documentation completion, Groups 1–6, and 13 core standards `Standard` v1.0 accepted `2026-12-01`; `ST15-REG-001` v1.2 & Stage 15 navigation/addendum synchronized and verified; Git release not authorized; operational/production readiness not established)* | [README_STAGE_15.md](README_STAGE_15.md) |

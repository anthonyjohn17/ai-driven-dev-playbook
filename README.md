# From Idea to Product: The AI-Driven Developer's Playbook

A practical, spec-driven playbook for building production-ready software with AI coding agents.

**Portfolio Owner:** John Anthony  
**GitHub:** [github.com/anthonyjohn17](https://github.com/anthonyjohn17)

## What This Repository Is

This project is a complete working playbook for AI-assisted software delivery. It combines:

- A six-file context system for grounding agents before implementation
- A feature-spec workflow for building in small, verifiable units
- A real product example (collaborative system design workspace) documented end-to-end
- Reusable guidance files (`AGENTS.md`, `CLAUDE.md`) that enforce implementation discipline

The goal is simple: move from idea to working product without drifting into unstructured "vibe coding."

## Portfolio Value

This repository demonstrates how I approach engineering work with AI in a structured way:

- **Architecture-first execution:** define boundaries and invariants before code
- **Spec-driven development:** implement one scoped unit at a time
- **Repeatable workflows:** every session starts from explicit context
- **Documentation rigor:** decisions and progress stay synchronized with implementation

## Repository Structure

```text
ai-driven-dev-playbook/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── context/
│   ├── project-overview.md
│   ├── architecture-context.md
│   ├── ui-context.md
│   ├── code-standards.md
│   ├── ai-workflow-rules.md
│   └── progress-tracker.md
└── feature-specs/
    └── [unit-level implementation specs]
```

## Core Workflow

1. Define product and technical intent in `context/`.
2. Break delivery into focused feature units in `feature-specs/`.
3. Instruct the coding agent to read context files first.
4. Implement only the scoped unit.
5. Verify output and update `context/progress-tracker.md`.
6. Repeat until delivery is complete.

## Context Files (The Foundation)

- `context/project-overview.md`: product goals, user flows, scope
- `context/architecture-context.md`: stack, boundaries, storage model, invariants
- `context/ui-context.md`: visual system, tokens, component conventions
- `context/code-standards.md`: TypeScript, Next.js, API, and file organization rules
- `context/ai-workflow-rules.md`: guardrails for AI execution
- `context/progress-tracker.md`: current state, decisions, and session continuity

## Feature Specs (Execution Layer)

Each spec in `feature-specs/` is a build unit with:

- Goal
- Design requirements
- Implementation details
- Dependencies
- Verification checklist

This keeps work deterministic, testable, and reviewable.

## How To Use This Repo

### As a template for your own project

1. Clone this repository.
2. Replace product-specific context with your own domain and requirements.
3. Keep the six-file structure and spec workflow unchanged.
4. Build unit-by-unit using your coding agent.

### As a portfolio artifact

Use this repository to show:

- How you plan and de-risk product development
- How you enforce architecture and coding standards with AI
- How you maintain traceability from idea to implementation

## Suggested Local Workflow

```bash
git clone https://github.com/anthonyjohn17/ai-driven-dev-playbook.git
cd ai-driven-dev-playbook
```

Then start with:

- `AGENTS.md` (or `CLAUDE.md`) for entry instructions
- `context/` files for project context
- `feature-specs/` for implementation sequencing

## Ownership

All portfolio presentation, documentation curation, and repository branding are maintained by **John Anthony**.

If you adapt this workflow, keep attribution and project metadata aligned with your own profile.

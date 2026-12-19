# Architecture Playbook

Practical decision templates, scoping specs, and engineering trade-off standards for frontend and full-stack web systems.

## Templates

- [ADR Template](./templates/adr.md) — document architectural decisions, rejected options, and trade-offs.
- [Technical Scoping RFC](./templates/rfc-scoping.md) — translate ambiguous requests into bounded contracts, non-goals, and verification plans.
- [Risk Register](./templates/risk-register.md) — track failure probability, blast radius, early signals, and rollback triggers.
- [Post-Mortem Template](./templates/post-mortem.md) — analyze incidents and design failures into structural prevention gates.

## Core Standards

- Always record rejected options alongside the chosen design, including why each alternative lost.
- Define explicit non-goals and system boundaries before writing production code.
- Pair every incident or design failure with an automated prevention gate (test, lint rule, CI check, or alert).
- Keep architecture docs versioned alongside code so rationale stays accurate as systems evolve.

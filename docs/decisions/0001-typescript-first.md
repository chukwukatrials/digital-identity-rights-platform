# ADR 0001: TypeScript-First Technology Direction

- Status: Accepted as an initial direction.
- Date: 2026-12-11.

## Context

The project needs a maintainable foundation for a web application, API and future integrations. The user selected TypeScript as the technology direction.

## Decision

Use TypeScript as the primary application language.

## Consequences

- Shared types can support frontend, backend and integration boundaries.
- Framework, database, ORM, authentication and hosting remain undecided.
- Avoid selecting vendors before prototype requirements and operational constraints are validated.
- Keep domain logic independent from UI and infrastructure concerns.

# Architecture Decision Records (ADR)

This section contains formal **Architecture Decision Records (ADRs)** capturing critical design choices, rationale, trade-offs, and consequences throughout the lifecycle of the Forest Client project.

---

## ADR Template

When authoring a new ADR, use the following structure:

```markdown
# ADR-[Number]: [Title]

- **Status**: [Proposed | Accepted | Superseded | Deprecated]
- **Date**: YYYY-MM-DD
- **Author(s)**: [Name(s)]

## Context
Describe the problem, requirements, constraints, and forces motivating this architectural decision.

## Decision
State the architectural decision clearly and unambiguously.

## Consequences
- **Positive**: Benefits, improvements, and problems resolved.
- **Negative / Trade-offs**: Added complexity, potential overhead, or operational requirements.
```

---

## Index of Recorded Decisions

| ADR | Title | Status | Date |
|---|---|---|---|
| [ADR-001](Decisions) | Adoption of Vue 3 Composition API and IBM Carbon Web Components for Frontend | Accepted | 2024-03-10 |
| [ADR-002](Decisions) | Reactive Architecture with Spring Boot 4 WebFlux and GraalVM Native Image | Accepted | 2024-05-15 |
| [ADR-003](Decisions) | Spring Integration Message Channel Architecture for Background Processor | Accepted | 2024-08-20 |
| [ADR-004](Decisions) | Dual-Database Model (PostgreSQL Modern Store + Oracle THE Schema Legacy) | Accepted | 2024-09-01 |
| [ADR-005](Decisions) | Gherkin / Cucumber BDD Automation Strategy for Community-Driven Cypress E2E Tests | Accepted | 2024-11-12 |

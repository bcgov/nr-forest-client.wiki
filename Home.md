# Forest Client Management System (FCMS)

Welcome to the **Forest Client Management System (FCMS)** documentation wiki.

Client is the official repository of client information for the British Columbia Ministry of Forests. The ministry uses it to manage its business relationships with corporations, First Nations, and individuals. It enables staff to identify clients who do business with the ministry under [the Forest Act](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/96157_00).

---

## User Groups & Usage

### Ministry Staff (IDIR) Use It To:
- **Register new clients** and assign authoritative Forest Client numbers.
- **Process corporate amalgamations** and create consolidated client records.
- **Understand business relationships** between corporations, subsidiaries, and contacts.
- **Update client contact, billing, and address information** across multiple locations.
- **Manage client lifecycle and status** (e.g. active, suspended, deactivated, deceased).
- **Verify standing and eligibility** before contracts, permits, or sales are awarded.
- **Search for private timber marks**, range and cutting permits, and billing records.
- **Audit client history** through detailed transaction and modification logs.

### External Clients Use It To:
- **BCeID Business**: Apply for a Forest Client number as an incorporated entity, sole proprietorship, or partnership.
- **BC Services Card (BCSC)**: Apply for a Forest Client number as an individual applicant.
- **Associate addresses & contacts**: Specify primary, billing, and field office locations.

### Modernization Vision
- **First & Authoritative Choice**: The primary (and single) application for searching and maintaining client records across natural resource ministries.
- **Self-Service Capabilities**: Digital, accessible, user-friendly onboarding for external applicants.
- **Integrated Identity**: Seamless SSO integration via BC Gov FAM (Keycloak / AWS Cognito) for IDIR, BCeID, and BCSC.
- **Automated Validation**: Instant verification against BC Registry corporate data and automated duplicate checking.
- **Streamlined Sync**: Automated bi-directional data flow between modern PostgreSQL storage and the legacy Oracle Forest Tenures (`THE`) database.

---

## Quick Links

### [Architecture](Architecture)
- [Architecture Overview](Architecture) — Full system topography, component interaction, and security flows.
- [Frontend Architecture](Frontend-Architecture-Overview) — Vue 3 SPA architecture, routing guards, and state.
- [Frontend Structure](Frontend-Structure) — Source directory taxonomy and component breakdown.
- [Backend Architecture](Backend-Architecture-Overview) — Spring Boot 4 WebFlux reactive stack, GraalVM native build, and security.
- [Backend Structure](Backend-Structure) — Source layout, DTOs, controllers, and services.
- [Processor Architecture](Processor-Architecture-Overview) — Spring Integration queue-like channels (#1–#10) for automated submission processing.
- [Legacy Architecture](Legacy-Architecture-Overview) — Oracle database integration and legacy sync adapter.
- [Data Model](Data-Model) — PostgreSQL & Oracle schema documentation, Flyway migrations, and SchemaSpy ER diagrams.

### [Development](DevelopmentIndex)
- [Development Overview](DevelopmentIndex) — Developer workflows, guidelines, and environment setup.
- [Local Setup & Docker](Docker) — Multi-container orchestration (PostgreSQL, Oracle Free, Flyway) via Docker Compose.
- [Frontend Setup](Frontend-Setup) — Node.js setup, npm scripts, WireMock stubs (`npm run stub`), and feature flags.
- [Backend Setup](Backend-Setup) — Java 17/21 setup, Maven developer profiles (`dev-<name>`), IDE Google Code Style, and Lombok.
- [Project Conventions](Project-Conventions) — Git Conventional Commits, branch naming standards, and PR workflows.

### [Testing](TestingIndex)
- [Testing Overview](TestingIndex) — Quality thresholds (80% minimum coverage) and testing taxonomy.
- [Frontend Testing](Frontend-Testing) — Vitest and Vue Test Utils unit and component testing.
- [Backend Testing](Backend-Testing) — JUnit, Mockito, and Testcontainers integration tests.
- [Cypress BDD Guide](Cypress-E2E-Testing) — Cucumber / Gherkin BDD testing, pre-defined step reference, and issue-to-feature workflow.

### [Knowledge Base](KnowledgeBaseIndex)
- [Knowledge Base](KnowledgeBaseIndex) — How-to guides and integration reference materials.
- [FAM Authentication](FAM-Authentication) — Roles (`CLIENT_VIEWER`, `CLIENT_EDITOR`, etc.) and JWT token parsing.
- [BC Registry & Canada Post](BC-Registry-and-Canada-Post) — External API lookups for corporate status and address resolution.
- [CHES Notifications](CHES-and-Notifications) — Common Hosted Email Service integration and event triggers.
- [Mail Format Templates](Mail-Format-for-Notifications) — Email template specifications.
- [Troubleshooting](Troubleshooting) — Solutions for common local environment and database issues.

### [About](Team-Info)
- [Team Delivery Framework](Team-Info) — 3-week sprints, Scrum ceremonies, story point estimation (Fibonacci), Definition of Done, and the Developer Contract.

### [Decisions & Changes](Decisions)
- [Architecture Decision Records (ADRs)](Decisions) — Formal record of architectural decisions and trade-offs.
- [Frontend Architecture Changelog](Frontend-Architecture-Changelog) — Versioned history of frontend architectural evolution.
- [Changes Index](ChangesIndex) — Summary of project releases and refactors.

---

## External Resources

- **GitHub Repository**: [bcgov/nr-forest-client](https://github.com/bcgov/nr-forest-client)
- **Issue Tracker**: [GitHub Issues](https://github.com/bcgov/nr-forest-client/issues)
- **Interactive ER Diagram**: [SchemaSpy Relationships](https://bcgov.github.io/nr-forest-client/nrfc/relationships.html)
- **Full Database Documentation**: [SchemaSpy DB Docs](https://bcgov.github.io/nr-forest-client/)

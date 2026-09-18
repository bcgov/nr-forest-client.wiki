# Data Model & Database Architecture

This document describes the database design, schemas, versioning strategy, and entity-relationship models for the **Forest Client Management System (FCMS)**.

---

## Dual-Database Architecture

Forest Client operates on a dual-database model:

1. **PostgreSQL (Modern Primary Store)**: Stores all web application submissions, drafts, fuzzy match scores, match reasons, and modern client management data.
2. **Oracle Database (Enterprise Legacy Store)**: Houses the historic Ministry of Forests `THE` schema, recording authoritative client numbers, timber marks, forest tenures, and billing accounts.

```mermaid
erDiagram
    SUBMISSION ||--o{ SUBMISSION_LOCATION : "has"
    SUBMISSION ||--o{ SUBMISSION_CONTACT : "has"
    SUBMISSION ||--o{ SUBMISSION_MATCH : "generates"
    SUBMISSION_LOCATION ||--o{ SUBMISSION_CONTACT : "associates"

    SUBMISSION {
        bigint submission_id PK
        varchar submission_status_code
        varchar client_type_code
        varchar name
        timestamp created_at
        timestamp updated_at
    }

    SUBMISSION_LOCATION {
        bigint submission_location_id PK
        bigint submission_id FK
        varchar street_address
        varchar city_name
        varchar province_code
        varchar postal_code
        varchar country_code
    }

    SUBMISSION_CONTACT {
        bigint submission_contact_id PK
        bigint submission_id FK
        varchar contact_type_code
        varchar first_name
        varchar last_name
        varchar email_address
        varchar phone_number
    }

    SUBMISSION_MATCH {
        bigint match_id PK
        bigint submission_id FK
        varchar matching_field
        numeric match_score
        varchar legacy_client_number
    }
```

---

## Database Schema Documentation (SchemaSpy)

The database schema is fully documented and automatically visualized using [SchemaSpy](https://schemaspy.org/), generating interactive Entity-Relationship (ER) diagrams:

- **[Interactive Relationships Diagram](https://bcgov.github.io/nr-forest-client/nrfc/relationships.html)**: Visualizes foreign key connections, table dependencies, and schema constraints.
- **[Full Database Documentation](https://bcgov.github.io/nr-forest-client/)**: Complete table dictionaries, column types, default values, and index definitions.

---

## Database Versioning with Flyway

To guarantee reproducibility and eliminate manual schema drift across development, test, and production environments, Team Alliance uses **Flyway** for database versioning:

### PostgreSQL Migrations
- Migration scripts reside in [`backend/src/main/resources/db/migration/`](https://github.com/bcgov/nr-forest-client/tree/main/backend/src/main/resources/db/migration).
- Files follow the standard naming convention: `V<version>__<description>.sql` (e.g., `V1__initializing_data.sql`, `V6__fcms_v2_changes.sql`).
- On backend startup, Spring Boot checks the `flyway_schema_history` table and applies unapplied scripts within a transactional boundary.

### Oracle Migrations (Local & CI)
- Scripts reside in [`legacy/src/test/resources/db/migration/`](https://github.com/bcgov/nr-forest-client/tree/main/legacy/src/test/resources/db/migration).
- Executed automatically by the `legacyflyway` container in Docker Compose to seed the local Oracle Free 23 instance with tables, constraints, and mock legacy data.

---

## Key Tables Overview

### Modern Store (`nrfc` schema)

| Table | Description |
|---|---|
| `nrfc.submission` | Root entity for every client registration submission created by external or staff users. |
| `nrfc.submission_detail` | Detailed metadata for a submission (incorporation number, legal name, business type). |
| `nrfc.submission_location` | Location records associated with a submission (physical, mailing, and branch addresses). |
| `nrfc.submission_contact` | Contact persons, roles, emails, phone numbers, and location associations. |
| `nrfc.submission_match_detail`| Stores fuzzy match outcomes comparing new submissions against existing legacy records. |

### Legacy Store (`THE` schema)

| Table | Description |
|---|---|
| `THE.FOREST_CLIENT` | Authoritative client entity storing the 8-digit client number, legal name, client status, and type. |
| `THE.CLIENT_LOCATION` | Location codes (`00`, `01`, etc.) and postal address records associated with a client number. |
| `THE.CLIENT_CONTACT` | Contact details, phone numbers, and roles linked to specific client locations. |

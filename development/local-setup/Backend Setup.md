# Backend Local Setup Guide

This guide details how to configure, run, and debug the Java backend services (`backend/`, `legacy/`, and `processor/`) on your local machine.

---

## Prerequisites

- **Java Development Kit (JDK)**: JDK 17 LTS (required for `backend` and `processor`) or JDK 21 LTS (for `legacy`). [Eclipse Temurin](https://adoptium.net/) is recommended.
- **Apache Maven**: Version 3.9+ installed and added to your `PATH`.
- **Running Databases**: Ensure PostgreSQL and Oracle services are started via `docker compose up -d database legacydb legacyflyway`.

---

## Developer Profiles (`dev-<name>`)

Each developer maintains an isolated configuration profile so local settings and credentials are never checked into Git.

1. Navigate to the service configuration directory:
   - `backend/config/`
   - `legacy/config/`
   - `processor/config/`

2. Create a YAML configuration file named `application-dev-<yourname>.yml` (e.g., `application-dev-jsmith.yml`):

```yml
ca:
  bc:
    gov:
      nrs:
        # PostgreSQL Connection Details
        postgres:
          database: ${POSTGRESQL_DATABASE:postgres}
          host: ${POSTGRESQL_HOST:localhost}:5432
          username: ${POSTGRESQL_USER:postgres}
          password: ${POSTGRESQL_PASSWORD:default}

        # Frontend URL for CORS
        frontend:
          url: ${FRONTEND_URL:http://localhost:3000}

        # CHES (Common Hosted Email Service) Mock / Stub URL
        ches:
          uri: http://127.0.0.1:10010/chess/uri
          tokenUrl: http://127.0.0.1:10010/token/uri
          clientId: dev-client
          clientSecret: dev-secret
          scope: openid

        # BC Registry Sandboxed API
        bcregistry:
          uri: https://bcregistry-sandbox.apigee.net
          apiKey: dev-key
          accountId: account dev-account
```

---

## Running Services via Command Line

Run the desired service with your active profile:

```bash
# 1. Main Backend Service (port 8080)
cd backend
mvn spring-boot:run -Dspring-boot.run.profiles=dev-<yourname>

# 2. Legacy Oracle Connector (port 8081 / configured port)
cd legacy
mvn spring-boot:run -Dspring-boot.run.profiles=dev-<yourname>

# 3. Background Submission Processor
cd processor
mvn spring-boot:run -Dspring-boot.run.profiles=dev-<yourname>
```

---

## IDE Setup

### IntelliJ IDEA Configuration

1. **Google Java Code Style**:
   - Open **Settings** / **Preferences** (`Ctrl+Alt+S` or `Cmd+,`).
   - Navigate to **Editor** > **Code Style** > **Java**.
   - Click the gear icon next to *Scheme* and select **Import Scheme** > **CheckStyle Configuration**.
   - Select [`backend/docs/google_checks.xml`](https://github.com/bcgov/nr-forest-client/blob/main/backend/docs/google_checks.xml).

2. **Run / Debug Configurations**:
   - Open `ca.bc.gov.app.BootApplication.java`.
   - In the run configuration, set **Active Profiles** to `dev-<yourname>`.
   - Ensure the JDK is set to Java 17 or 21.

### Eclipse Configuration

1. **Google Style Formatter**:
   - Go to **Window** > **Preferences** > **Java** > **Code Style** > **Formatter**.
   - Import [`backend/docs/eclipse-java-google-style.xml`](https://github.com/bcgov/nr-forest-client/blob/main/backend/docs/eclipse-java-google-style.xml).
   - Set active profile to **GoogleStyle**.

2. **Project Lombok**:
   - If using Eclipse, install Project Lombok by executing:
     ```bash
     java -jar ~/.m2/repository/org/projectlombok/lombok/<version>/lombok-<version>.jar
     ```
   - Follow installer prompts, select your Eclipse executable, and restart the IDE.

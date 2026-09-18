# Troubleshooting & FAQ

This guide collects common local development errors, container diagnostic steps, and their resolutions.

---

## 1. Database & Container Issues

### Problem: PostgreSQL connection refused on port 5432
- **Symptoms**: `Connection refused: localhost/127.0.0.1:5432` or backend fails to boot.
- **Resolution**:
  1. Check if the container is running:
     ```bash
     docker compose ps
     ```
  2. If the container exited, inspect logs:
     ```bash
     docker compose logs database
     ```
  3. Ensure no local PostgreSQL service is already bound to port 5432. If so, remap the host port in `docker-compose.override.yml`.

### Problem: Oracle Database slow startup or health check failure
- **Symptoms**: `legacydb` container remains unhealthy or takes several minutes to start.
- **Resolution**:
  - The `gvenzl/oracle-free` image requires at least 2GB of RAM allocated to Docker.
  - In Docker Desktop settings, increase allocated RAM to 4GB+ for optimal performance.
  - Inspect Oracle container logs:
    ```bash
    docker compose logs -f legacydb
    ```

### Problem: Flyway migration checksum mismatch
- **Symptoms**: `FlywayException: Validate failed: Migration checksum mismatch for migration version X`.
- **Cause**: An existing SQL migration script was edited after it had already been executed in the local database.
- **Resolution**:
  - In local development, you can reset the database volume:
    ```bash
    docker compose down -v
    docker compose up -d database legacydb legacyflyway
    ```
  - **Never** modify applied migration scripts in shared environments (test/prod); always create a new versioned script (`V<next>__...sql`).

---

## 2. Frontend & Stub Issues

### Problem: Port 8080 already in use when running `npm run stub`
- **Symptoms**: `java.net.BindException: Address already in use` when launching WireMock.
- **Cause**: Either a local Spring Boot backend is already running on port 8080, or a previous WireMock process did not terminate cleanly.
- **Resolution**:
  - Stop the local Spring Boot service if you intend to use stubs.
  - Find and terminate the process holding port 8080:
    ```powershell
    Get-NetTCPConnection -LocalPort 8080 | Select-Object OwningProcess
    Stop-Process -Id <PID>
    ```

### Problem: CORS errors in browser console
- **Symptoms**: `Access to XMLHttpRequest from origin 'http://localhost:3000' has been blocked by CORS policy`.
- **Resolution**:
  - Verify that `ca.bc.gov.nrs.frontend.url` in your backend `application-dev-<name>.yml` matches your frontend origin (`http://localhost:3000`).
  - Verify that `VITE_BACKEND_URL` in `frontend/.env` matches your backend port (`http://localhost:8080`).

---

## 3. Authentication & Tokens

### Problem: Infinite redirect loop between `/landing` and `/dashboard`
- **Cause**: The local storage token is expired or the user profile could not be parsed from Cognito.
- **Resolution**:
  - Open Browser DevTools > Application > Local Storage and clear all keys under `http://localhost:3000`.
  - Reload the page to initiate a clean authentication flow.

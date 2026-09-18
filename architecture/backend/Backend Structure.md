# Backend Structure — nr-forest-client

## Overview

This page documents the directory layout and package taxonomy for the `backend/src/main/java/ca/bc/gov/app/` source tree. Each package entry outlines its architectural role and primary responsibilities.

---

## Package Hierarchy

```text
backend/src/main/java/ca/bc/gov/app/
│
├── BootApplication.java               # Main entry point; bootstrapping Spring Boot 4 WebFlux application
│
├── config/                            # Core Spring configuration classes (Jackson, OpenAPI, R2DBC)
├── configuration/                     # Service-level properties and settings
│   └── flags/                         # Feature flag configuration classes
│
├── controller/                        # Reactive REST controllers handling HTTP requests
│   ├── client/                        # Client registration, search, and submission endpoints
│   ├── ches/                          # Email triggering endpoints
│   ├── opendata/                      # Public lookups (countries, provinces, legal types)
│   └── filters/                       # Reactive WebFilter components (security, headers, audit)
│
├── service/                           # Business logic layer (returns Mono / Flux publishers)
│   ├── client/                        # Client creation, submission processing, and review orchestration
│   │   └── matches/                   # Fuzzy matching algorithms and match scoring logic
│   ├── bcregistry/                    # BC Registry REST client and corporate validation logic
│   ├── ches/                          # Common Hosted Email Service communication and templating
│   └── opendata/                      # Reference data lookup services
│
├── repository/                        # Reactive R2DBC repository interfaces
│   └── client/                        # Submissions, clients, locations, contacts, and match entities
│
├── entity/                            # R2DBC persistent entities mapping PostgreSQL tables
│   └── client/                        # SubmissionEntity, ClientEntity, LocationEntity, etc.
│
├── dto/                               # Data Transfer Objects across API boundaries
│   ├── client/                        # Client detail models, search responses, summaries
│   ├── submissions/                   # Submission request payloads from frontend wizards
│   ├── bcregistry/                    # Payloads received from BC Registry APIs
│   ├── ches/                          # Email request and response structures
│   ├── legacy/                        # Data exchanged with legacy Oracle services
│   └── opendata/                      # Standardized code/description reference items
│
├── security/                          # Security filters, JWT decoding, role extraction
│
├── validator/                         # Reactive request payload validators
│   ├── address/                       # Address format and postal code validation
│   ├── business/                      # Business number, corporate name validation
│   ├── contact/                       # Email, phone number, contact details validation
│   ├── location/                      # Location group consistency rules
│   └── patch/                         # RFC 6902 JSON patch validation for updates
│
├── converters/                        # Spring WebFlux and R2DBC type converters
├── exception/                         # Custom domain exceptions and GlobalExceptionHandler
├── health/                            # Spring Boot Actuator custom health indicators
├── job/                               # Scheduled tasks and periodic cleanup jobs
├── models/                            # Internal domain models and transfer records
├── predicates/                        # Reusable reactive filtering predicates
└── util/                              # Shared utility helpers and string formatters
```

---

## Key Design Rules

1. **Non-Blocking Execution**: Methods in `controller/` and `service/` must return `Mono<T>` or `Flux<T>`. Never invoke blocking calls (e.g. `Thread.sleep()`, `.block()`) inside the reactive pipeline.
2. **DTO Layering**: Controllers receive and return DTOs from `dto/`. Entities from `entity/` are restricted to the `repository/` and `service/` layers.
3. **Dedicated Validators**: Complex business validation rules are encapsulated within the `validator/` sub-packages rather than inlining validation logic into controller methods.
4. **Configuration Separation**: Sensitive properties (database passwords, API keys) are bound to strongly typed `@ConfigurationProperties` and injected via environment variables.

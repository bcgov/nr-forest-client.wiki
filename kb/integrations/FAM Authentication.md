# FAM Authentication & Security Guide

Forest Client uses **Forest Access Management (FAM)** to broker single sign-on (SSO) authentication across BC Government identity providers.

---

## Identity Providers

The system accepts three distinct identity providers through AWS Cognito user pools:

| Identity Provider | User Persona | Assigned Capabilities |
|---|---|---|
| **IDIR** | Ministry of Forests Staff | Search, review, edit, suspend, and administer client records based on RBAC roles. |
| **BCeID Business** | Corporate Applicants | Register businesses, associate locations, and submit corporate client requests. |
| **BC Services Card (BCSC)**| Individual Applicants | Submit verified individual applications with verified personal identifiers. |

---

## Staff RBAC Roles

For IDIR staff users, access controls are governed by FAM roles mapped into JWT token claims:

- `CLIENT_VIEWER`: Read-only access to client search, details, locations, and contacts.
- `CLIENT_EDITOR`: Create new clients, update details, add locations, and associate contacts.
- `CLIENT_SUSPEND`: Authority to change client lifecycle status (active vs. suspended).
- `CLIENT_ADMIN`: Full administrative power, including manual submission review, approvals, and rejections.

---

## Frontend Session Management

In the frontend, user authentication is managed via `ForestClientUserSession.ts` and exposed globally as `$session`:

- **Token Storage**: JWT ID and Access tokens are parsed and maintained in local storage.
- **Session Refresh**: A scheduled timer automatically checks token expiry and refreshes credentials via AWS Amplify before expiration.
- **Route Protection**: The Vue Router navigation guard (`beforeEach` in `routes.ts`) validates that the user possesses the necessary provider or role before granting access.

---

## Backend Token Validation

1. Incoming requests must contain an `Authorization: Bearer <token>` header.
2. Spring Security's `SecurityConfiguration` utilizes **Nimbus JOSE** to verify the signature against AWS Cognito's public JWKS endpoint.
3. Custom converters parse user claims (`custom:idp_name`, `cognito:groups`, `roles`) into Spring `Authentication` and `GrantedAuthority` collections.

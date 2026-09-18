# BC Registry & Canada Post Integrations

Forest Client integrates with external government and commercial APIs to automate data validation, accelerate form completion, and eliminate user data-entry errors.

---

## 1. BC Registry Integration

The **BC Registry API** provides real-time verification of corporations registered under the BC *Business Corporations Act*.

### Purpose
- Validate incorporation numbers entered by external applicants during BCeID registration.
- Confirm corporate legal name, legal type (e.g. BC Limited Company, Extra-Provincial Company), and operational status.
- Ensure only businesses in good standing can complete registration.

### Configuration
In `application.yml` or your local profile:

```yml
ca:
  bc:
    gov:
      nrs:
        bcregistry:
          uri: ${BCREGISTRY_URI:https://bcregistry-sandbox.apigee.net}
          apiKey: ${BCREGISTRY_KEY:your-api-key}
          accountId: account ${BCREGISTRY_ACCOUNT:your-account-id}
```

---

## 2. Canada Post AddressComplete Integration

**Canada Post AddressComplete** accelerates address entry and ensures standardization across client records.

### Purpose
- Powers the `AutoCompleteInputComponent.vue` used on address entry forms.
- As the user types their street address or PO box, suggestions are retrieved dynamically.
- Selecting an address auto-populates city, province, postal code, and country with standardized spelling and postal codes.

### Frontend Usage
Components interact with the address autocomplete service via the `useFetch` composable:

```typescript
const { data, fetch } = useFetchTo(
  `/api/addresses/autocomplete?query=${encodeURIComponent(query)}`
)
```

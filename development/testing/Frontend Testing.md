# Frontend Testing Guide

The frontend testing suite validates Vue 3 components, composables, utility functions, and form validators using **Vitest** and **Vue Test Utils**.

---

## Test Organization

Test files are colocated within the `frontend/tests/` directory or alongside components with the `.spec.ts` / `.test.ts` extension:

- **Component Tests**: Mount components, simulate DOM events, verify emitted events, and assert rendered HTML or Shadow DOM elements.
- **Composable Tests**: Validate reactive state returned by custom composables (`useFetch`, `useScreenSize`, `useElementVisibility`).
- **Validator Tests**: Assert input validation rules against valid and invalid edge-case data.

---

## Running Frontend Tests

Execute commands from the `frontend/` directory:

```bash
cd frontend

# Run all unit and component tests once
npm test

# Run tests in interactive watch mode (reruns on file save)
npm run test:unit

# Generate Vitest coverage report
npm run test:coverage
```

---

## Writing Component Tests with Vue Test Utils

```typescript
import { mount } from '@vue/test-utils'
import { describe, it, expect } from 'vitest'
import TextInputComponent from '@/components/forms/TextInputComponent.vue'

describe('TextInputComponent', () => {
  it('renders label and handles v-model update', async () => {
    const wrapper = mount(TextInputComponent, {
      props: {
        id: 'first-name',
        label: 'First Name',
        modelValue: ''
      }
    })

    expect(wrapper.text()).toContain('First Name')

    // Simulate input update
    const input = wrapper.find('cds-text-input')
    await input.trigger('input', { target: { value: 'John' } })

    expect(wrapper.emitted('update:modelValue')?.[0]).toEqual(['John'])
  })
})
```

---

## Testing Form Validators

Validators are pure functions that return an error message string or an empty string `""` on success. Test both happy and boundary cases:

```typescript
import { describe, it, expect } from 'vitest'
import { isEmail, isPhoneNumber } from '@/helpers/validators/GlobalValidators'

describe('GlobalValidators', () => {
  it('validates correct email addresses', () => {
    expect(isEmail('user@gov.bc.ca')).toBe('')
    expect(isEmail('invalid-email')).toBe('Please provide a valid email address')
  })

  it('validates Canadian phone numbers', () => {
    expect(isPhoneNumber('(250) 555-0199')).toBe('')
    expect(isPhoneNumber('123')).toBe('Please provide a valid 10-digit phone number')
  })
})
```

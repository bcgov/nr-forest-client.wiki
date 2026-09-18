# Project Conventions & Standards

This document establishes the project conventions, naming standards, Git workflows, and code review expectations for contributors to `bcgov/nr-forest-client`.

---

## Naming Conventions

### Directories & Files
- **Directories**: Always lowercase, separated by hyphens where applicable (e.g., `client-details/`, `bceidform/`).
- **Java Files**: Follow standard Java PascalCase with expressive, role-specific suffixes (e.g., `ClientService.java`, `SubmissionController.java`, `ClientEntity.java`).
- **Vue Components**: PascalCase ending in `Component.vue` or `Page.vue` (e.g., `AutoCompleteInputComponent.vue`, `ClientDetailsPage.vue`).
- **Composables**: camelCase prefixed with `use` (e.g., `useFetch.ts`, `useScreenSize.ts`).
- **Avoid Acronyms**: Choose descriptive, self-documenting names over opaque acronyms.

---

## Git Workflow & Conventional Commits

### 1. Commit Messages
All commits must follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification:

```text
<type>(<scope>): <summary>

- Optional detailed bullet points explaining the why behind the change.
- refs: #<issue-number>
```

#### Allowed Types:
- `feat`: A new feature or user-facing functionality.
- `fix`: A bug fix.
- `docs`: Documentation changes only (README, wiki, comments).
- `style`: Formatting, whitespace, semicolon fixes (no logic change).
- `refactor`: Code refactoring without behavioral alterations.
- `test`: Adding or correcting tests.
- `chore`: Tooling, dependency upgrades, build script modifications.

#### Scope Examples:
- `fe`: Frontend (`feat(fe): add client search autocomplete`)
- `be`: Backend API (`fix(be): handle empty address payload in validation`)
- `processor`: Processor service (`feat(processor): handle auto-approval channel`)
- `legacy`: Oracle legacy module (`fix(legacy): update sequence generator`)
- `cypress`: End-to-end tests (`test(cypress): add individual client journey test`)

---

## Branching Strategy

Branches must follow structured prefixes:

- Features: `feature/fe/<issue-name>` or `feature/be/<issue-name>`
- Bug Fixes: `fix/fe/<issue-name>` or `fix/be/<issue-name>`
- Chores / Dependencies: `chore/deps/<package-name>`
- Documentation: `docs/<description>`

---

## Issues & Pull Requests

### GitHub Issues
- Format title as: `[Jira/Topic]: <concise description>`
- Always provide clear problem context, reproduction steps, or acceptance criteria.

### Pull Requests
- Format title as: `Merge #<github_issue>: <concise description>` or `<type>(<scope>): <short description>`
- PR body must include:
  - What changed and why.
  - Links to relevant GitHub issues / Jira tickets.
  - Confirmation that unit tests and linting pass locally.
  - Verification steps for the reviewer.
- All PRs require at least one approving review and all automated CI status checks passing before merging into `main`.

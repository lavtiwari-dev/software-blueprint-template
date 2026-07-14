# Testing Strategy: [Project Name]

This document defines testing goals, tools, coverage expectations, test types, quality gates, manual QA, accessibility testing, performance testing, and release validation.

## Testing Goals

Testing should:

- Protect critical user flows.
- Catch regressions early.
- Validate business logic.
- Increase confidence before release.
- Document expected behavior.
- Support safe refactoring.
- Reduce manual checking over time.

## Testing Principles

- Test behavior, not implementation details.
- Focus strongest coverage on highest-risk areas.
- Prefer deterministic tests.
- Keep tests readable.
- Avoid excessive mocking when integration behavior matters.
- Add regression tests for important bugs.
- Do not chase arbitrary coverage numbers at the expense of useful tests.

## Test Pyramid

```text
        E2E Tests
      Integration Tests
    Unit and Component Tests
 Static Checks and Type Checks
```

Recommended balance:

- Many unit tests for pure logic.
- Enough component tests for UI behavior.
- Integration tests for module boundaries.
- A focused set of end-to-end tests for critical flows.

## Tools

| Test Type | Recommended Tools |
| --- | --- |
| Type checking | TypeScript, mypy, pyright, compiler checks |
| Linting | ESLint, ruff, golangci-lint, framework linter |
| Formatting | Prettier, black, gofmt |
| Unit tests | Vitest, Jest, pytest, Go test |
| Component tests | Testing Library, Cypress component testing |
| E2E tests | Playwright, Cypress, Detox for mobile |
| API tests | Supertest, Postman/Newman, Pact |
| Accessibility | axe, Playwright accessibility checks, manual keyboard testing |
| Performance | Lighthouse, WebPageTest, k6, autocannon |

## Quality Gates

Before merge:

- [ ] Formatting passes.
- [ ] Linting passes.
- [ ] Type checks pass.
- [ ] Unit tests pass.
- [ ] Relevant integration tests pass.
- [ ] No secrets detected.
- [ ] Documentation updated.

Before release:

- [ ] Full test suite passes.
- [ ] End-to-end critical flows pass.
- [ ] Accessibility checklist completed.
- [ ] Performance smoke test completed.
- [ ] Security checklist completed.
- [ ] Changelog updated.

## Unit Testing

Use for:

- Pure functions
- Validation logic
- Formatters
- Calculations
- State reducers
- Permission helpers
- Error mapping

Unit test checklist:

- [ ] Happy path tested.
- [ ] Invalid input tested.
- [ ] Edge cases tested.
- [ ] Error behavior tested.
- [ ] Test names describe behavior.

Example test naming:

```text
formatDate returns a readable date for valid ISO input
validateTask rejects empty titles
canEditProject returns false for users without access
```

## Component Testing

Use for:

- Form behavior
- Buttons and menus
- Loading states
- Empty states
- Error states
- Accessibility labels
- Conditional rendering

Component checklist:

- [ ] Renders required content.
- [ ] Handles user interaction.
- [ ] Shows validation errors.
- [ ] Supports keyboard interaction.
- [ ] Uses accessible labels.

## Integration Testing

Use for:

- Feature hooks with services.
- API client with mocked server.
- Storage adapters.
- Auth flows.
- Database repository methods.
- Third-party integration adapters.

Integration checklist:

- [ ] Boundary behavior is tested.
- [ ] Error mapping is tested.
- [ ] Data normalization is tested.
- [ ] Permissions are tested where relevant.

## End-To-End Testing

Use E2E tests for critical user flows only.

Examples:

- User signs up and completes onboarding.
- User creates core resource.
- User updates settings.
- User connects integration.
- User completes purchase.
- User uses Chrome extension new tab flow.
- User calls API with valid and invalid credentials.

E2E checklist:

- [ ] Test starts from a known state.
- [ ] Test does not depend on random ordering.
- [ ] Test cleans up after itself.
- [ ] Test uses stable selectors.
- [ ] Test covers real browser behavior.

## API Testing

API tests should verify:

- Auth required endpoints reject missing credentials.
- Permission checks work.
- Validation errors are correct.
- Success response schemas match docs.
- Error response schemas match docs.
- Pagination works.
- Rate limits work if practical.
- Idempotency works where required.

## Database Testing

Database tests should verify:

- Migrations run.
- Constraints work.
- Index-backed queries work.
- Repository methods return expected data.
- Tenant boundaries are enforced.
- Deletion behavior is correct.

## Accessibility Testing

Manual checklist:

- [ ] Core flows work with keyboard only.
- [ ] Focus order is logical.
- [ ] Focus indicators are visible.
- [ ] Interactive icons have accessible names.
- [ ] Form fields have labels.
- [ ] Errors are announced or associated.
- [ ] Color contrast is acceptable.
- [ ] Reduced motion is respected.

Automated checks help but do not replace manual accessibility review.

## Performance Testing

Performance targets:

| Area | Target |
| --- | --- |
| Initial load | [Target] |
| Interaction latency | [Target] |
| API p95 latency | [Target] |
| Memory usage | [Target] |
| Bundle size | [Target] |

Performance tests:

- Lighthouse check for web apps.
- Bundle analysis.
- API load test for important endpoints.
- Large-data rendering test.
- Mobile device smoke test.
- Extension new tab load timing if applicable.

## Security Testing

Security checks:

- Dependency audit.
- Secret scanning.
- Auth bypass tests.
- Permission tests.
- Input validation tests.
- XSS checks for user-generated content.
- CSRF checks where relevant.
- Webhook signature tests.
- AI prompt injection tests if applicable.

## Test Data

Rules:

- Use realistic but fake data.
- Do not use real user personal data.
- Keep fixtures small and readable.
- Use factories for repeated object creation.
- Reset state between tests.

Test data template:

```text
User:
- ID: user_test_001
- Email: test@example.com
- Role: user

Admin:
- ID: user_admin_001
- Email: admin@example.com
- Role: admin
```

## Manual QA Checklist

Before release:

- [ ] Install or open the app from a clean state.
- [ ] Complete onboarding or login.
- [ ] Complete primary workflow.
- [ ] Test empty state.
- [ ] Test error state by simulating network failure.
- [ ] Test refresh and persistence.
- [ ] Test mobile viewport.
- [ ] Test keyboard navigation.
- [ ] Test logout or disconnect.
- [ ] Verify settings persist.
- [ ] Verify no obvious console errors.

## Bug Regression Template

When fixing a bug:

```text
Bug:
[Description]

Root cause:
[Cause]

Fix:
[Fix]

Regression test:
[Test added]

Manual verification:
[Manual check]
```

## Test Coverage Expectations

| Area | Expected Coverage |
| --- | --- |
| Critical business logic | High |
| Auth and permissions | High |
| Payment or billing | High |
| Data transformations | High |
| UI styling only | Low to medium |
| Experimental features | Documented judgment |

## Testing Review Checklist

- [ ] Tests cover critical flows.
- [ ] Tests are deterministic.
- [ ] Tests are readable.
- [ ] Test data is safe.
- [ ] CI runs required checks.
- [ ] Known test gaps are documented.
- [ ] Manual QA checklist is completed before release.


# Engineering Rules: [Project Name]

This document defines the rules every contributor should follow while building [Project Name]. It covers coding standards, library choices, boundaries, error handling, security, performance, testing, and collaboration.

## Rule Philosophy

Rules exist to make the project easier to understand, safer to change, and more consistent across contributors.

Good rules are:

- Specific
- Enforceable
- Useful
- Documented
- Updated when the project changes

Avoid rules that only express personal preference without improving quality.

## Golden Rules

- Always prefer clarity over cleverness.
- Keep changes small and reviewable.
- Do not introduce a new library without a reason.
- Do not expose secrets in client code, logs, screenshots, or commits.
- Validate data at every trust boundary.
- Handle loading, empty, error, and success states.
- Keep documentation updated with meaningful changes.
- Add tests for logic that can break.
- Respect existing architecture unless there is a documented reason to change it.
- Update `MEMORY.md` after every meaningful change.

## Required Project Standards

| Area | Rule |
| --- | --- |
| Language | Use TypeScript for JavaScript-based projects. |
| Formatting | Use automated formatting. Manual style debates should be avoided. |
| Linting | Linting must run before merge. |
| Validation | Use schema validation for external data and user input. |
| Errors | Convert unknown errors into known app error categories. |
| Accessibility | Core flows must be keyboard accessible. |
| Security | Secrets must never be committed. |
| Documentation | Public behavior changes must be documented. |

## Naming Conventions

### Files

Use consistent file names.

| Type | Convention | Example |
| --- | --- | --- |
| Component | PascalCase | `UserMenu.tsx` |
| Hook | camelCase starting with `use` | `useCurrentUser.ts` |
| Utility | camelCase or kebab-case | `formatDate.ts` |
| Type file | `types.ts` | `types.ts` |
| Test file | `[name].test.ts` | `formatDate.test.ts` |
| E2E test | `[flow].spec.ts` | `login.spec.ts` |
| Constants | `constants.ts` | `constants.ts` |

### Variables And Functions

- Use `camelCase` for variables and functions.
- Use `PascalCase` for components, classes, and types.
- Use `UPPER_SNAKE_CASE` for environment-style constants.
- Use descriptive names over abbreviations.
- Boolean names should read naturally: `isOpen`, `hasAccess`, `canEdit`, `shouldRetry`.

Avoid:

```ts
const d = new Date();
const x = users.filter((u) => u.a);
```

Prefer:

```ts
const currentDate = new Date();
const activeUsers = users.filter((user) => user.isActive);
```

## Folder Rules

- Shared UI belongs in `src/components/ui`.
- App layout belongs in `src/components/layout`.
- Feature-specific code belongs in `src/features/[feature-name]`.
- API clients belong in `src/services` or the feature service folder.
- Shared utilities belong in `src/utils` or `src/lib`.
- Global types belong in `src/types`.
- Feature-specific types stay inside the feature folder.

Avoid:

- Large `helpers.ts` files with unrelated functions.
- Circular imports.
- Components importing from unrelated features.
- Business logic hidden inside UI markup.

## TypeScript Rules

- Prefer explicit types for public functions and API boundaries.
- Avoid `any`. If unavoidable, document why and isolate it.
- Use `unknown` for untrusted data before validation.
- Prefer discriminated unions for state machines.
- Keep types close to the code that owns them.
- Do not use type assertions to silence real uncertainty.

Example:

```ts
type LoadingState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: AppError };
```

## React Rules

Use these rules for React projects.

- Use functional components.
- Keep components focused.
- Extract hooks for reusable stateful logic.
- Do not call hooks conditionally.
- Use controlled components for forms unless there is a reason not to.
- Avoid large components that mix data loading, business logic, and rendering.
- Memoize only when there is a measured or obvious performance need.
- Use error boundaries for risky UI areas.

Component checklist:

- [ ] Props are typed.
- [ ] Loading state is handled.
- [ ] Empty state is handled.
- [ ] Error state is handled.
- [ ] Interactive elements have accessible names.
- [ ] Component does not perform unrelated side effects.

## Styling Rules

Choose one primary styling approach and use it consistently.

Recommended:

- Tailwind CSS with design tokens
- CSS Modules
- Design system components
- Theme variables

Avoid:

- Random inline styles for normal UI.
- Magic spacing values.
- One-off colors outside the design system.
- Unlabeled z-index values.
- UI that only works at one screen size.

Rules:

- Use tokens for color, spacing, typography, radius, and shadows.
- Check text wrapping on mobile.
- Do not rely on color alone to communicate state.
- Keep focus states visible.
- Prefer accessible component primitives.

## State Management Rules

- Local component state for local UI.
- Server cache library for server data.
- Global store only for truly shared client state.
- Persistent storage only for data that must survive reloads.
- Do not duplicate source-of-truth data.
- Version persisted data if schema may change.

Before adding global state, ask:

- Does more than one unrelated area need this state?
- Must the state persist across routes?
- Is it derived from server data?
- Can it be passed as props instead?

## API Rules

All API calls must go through an API client or service layer.

API client must handle:

- Base URL
- Headers
- Authentication
- Timeouts
- Response parsing
- Error normalization
- Retry policy when safe

Do not:

- Call `fetch` or HTTP clients randomly from UI components.
- Assume every response is valid.
- Expose raw third-party response shapes throughout the app.
- Retry non-idempotent requests without an idempotency key.

API response rule:

```ts
type ApiResult<T> =
  | { ok: true; data: T }
  | { ok: false; error: AppError };
```

## Error Handling Rules

Every error should answer:

- What happened?
- Can the user fix it?
- Should the system retry?
- Should the error be logged?
- Does it expose sensitive data?

User-facing error messages should be:

- Clear
- Short
- Actionable
- Non-technical unless the product is developer-facing

Bad:

`TypeError: Cannot read properties of undefined.`

Good:

`We could not load your projects. Check your connection and try again.`

Error checklist:

- [ ] Error is categorized.
- [ ] User sees a safe message.
- [ ] Developer logs have safe diagnostic context.
- [ ] Retry behavior is defined.
- [ ] Sensitive data is not exposed.

## Library Rules

Allowed library categories:

- UI primitives
- Form handling
- Validation
- Data fetching
- Charts
- Date utilities
- Testing
- Accessibility helpers

Before adding a library:

- [ ] It solves a real problem.
- [ ] Native platform APIs are not enough.
- [ ] Bundle size is acceptable.
- [ ] Maintenance status is healthy.
- [ ] License is acceptable.
- [ ] Security risk is acceptable.
- [ ] It fits existing architecture.

Avoid:

- Multiple libraries for the same purpose.
- Abandoned packages.
- Large libraries for tiny needs.
- Libraries that require unsafe permissions.

## Security Rules

- Treat all user input as untrusted.
- Treat all external API responses as untrusted.
- Never commit secrets.
- Never store passwords in plain text.
- Never log tokens or private content.
- Use least-privilege permissions.
- Use HTTPS for network requests.
- Validate server-side even if client validation exists.
- Sanitize user-generated HTML or avoid rendering it.
- Keep dependencies updated.

For Chrome extensions:

- Request only necessary permissions.
- Explain permission rationale.
- Use strict Content Security Policy.
- Avoid remote code execution.
- Do not inject scripts into pages unless required.

For AI apps:

- Do not trust model output blindly.
- Add policy checks for risky actions.
- Keep prompts and context free of unnecessary sensitive data.
- Define fallback behavior when output confidence is low.

## Accessibility Rules

- All interactive elements must be keyboard reachable.
- Focus indicators must be visible.
- Use semantic HTML where possible.
- Provide labels for form fields.
- Provide accessible names for icon buttons.
- Use sufficient color contrast.
- Do not trap keyboard focus except in intentional modal dialogs.
- Respect reduced motion preferences.
- Error messages should be linked to the related input.

Accessibility checklist:

- [ ] Keyboard-only navigation works.
- [ ] Screen reader labels are meaningful.
- [ ] Focus order is logical.
- [ ] Contrast is acceptable.
- [ ] Motion is not required to understand the UI.

## Performance Rules

- Measure before heavy optimization.
- Keep initial bundle small.
- Lazy load non-critical routes and components.
- Avoid unnecessary re-renders.
- Use pagination for large data sets.
- Use virtualization for very large lists.
- Cache stable data.
- Debounce expensive input handling.
- Optimize images and media.
- Avoid blocking the main thread.

Performance checklist:

- [ ] Large dependencies are justified.
- [ ] Slow components are identified.
- [ ] API calls are not duplicated unnecessarily.
- [ ] Images are compressed and correctly sized.
- [ ] Loading states prevent layout confusion.

## Form Rules

- Validate on submit.
- Validate on blur or change when helpful.
- Show field-specific errors.
- Preserve user input after recoverable errors.
- Disable submit only when necessary.
- Show progress during submission.
- Prevent duplicate submissions.

Validation rules:

- Client validation improves UX.
- Server validation enforces correctness.
- Shared schemas are preferred when possible.

## Data Rules

- Define source of truth for every data type.
- Avoid storing derived data unless it improves performance and can be invalidated.
- Add migrations for persisted schema changes.
- Keep personal data collection minimal.
- Support export/delete if required.
- Document retention policy.

## API Boundary Rules

Boundaries:

- UI to service
- Client to server
- Server to database
- Server to third-party API
- App to AI provider
- Extension to browser APIs

At every boundary:

- Validate input.
- Normalize output.
- Handle errors.
- Log safely.
- Respect permissions.

## Git Rules

Branch naming:

```text
feature/[short-description]
fix/[short-description]
docs/[short-description]
refactor/[short-description]
test/[short-description]
release/[version]
```

Commit format:

```text
type(scope): summary
```

Types:

- `feat`
- `fix`
- `docs`
- `refactor`
- `test`
- `chore`
- `perf`
- `security`

Examples:

```text
feat(tasks): add task completion filter
fix(auth): handle expired OAuth session
docs(api): document rate limit errors
```

## Pull Request Rules

Every PR should include:

- Summary
- Motivation
- Screenshots or recordings for UI changes
- Testing performed
- Risk level
- Rollback plan for risky changes
- Documentation updates

PR checklist:

- [ ] Code builds.
- [ ] Tests pass.
- [ ] Lint passes.
- [ ] Types pass.
- [ ] No secrets added.
- [ ] Documentation updated.
- [ ] `MEMORY.md` updated when meaningful.
- [ ] User-facing change added to `CHANGELOG.md`.

## Code Review Rules

Review for:

- Correctness
- Security
- Accessibility
- Performance
- Maintainability
- Test coverage
- Product behavior
- Consistency with architecture

Avoid review comments based only on personal taste unless the project rule supports it.

## Documentation Rules

- Update docs in the same PR as behavior changes.
- Keep examples current.
- Record decisions in `MEMORY.md` or architecture decision records.
- Do not leave stale TODOs without owner or date.
- Prefer checklists for repeatable processes.

## Forbidden Practices

Avoid these unless explicitly approved:

- Committing secrets.
- Using `any` to bypass type errors.
- Adding large dependencies without review.
- Storing sensitive data in local storage.
- Ignoring accessibility for core flows.
- Swallowing errors silently.
- Making direct API calls from many UI components.
- Creating duplicate state sources.
- Rewriting major architecture without an ADR.
- Shipping without a rollback plan for risky releases.


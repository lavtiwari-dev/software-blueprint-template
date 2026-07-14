# Development Phases: [Project Name]

This document breaks the project into clear implementation phases. Each phase should have a goal, scope, tasks, deliverables, dependencies, acceptance criteria, and exit checklist.

## Phase Planning Rules

- Each phase should produce a usable or reviewable increment.
- Avoid phases that are too broad, such as "build app".
- Do not start a phase until its dependencies are known.
- Keep MVP phases focused on real user value.
- Update status as work progresses.
- Update `MEMORY.md` after meaningful changes.

## Phase Status Legend

| Status | Meaning |
| --- | --- |
| Not Started | No implementation work has begun. |
| In Progress | Work is actively happening. |
| Blocked | Work cannot continue until a blocker is resolved. |
| In Review | Implementation is complete and awaiting review. |
| Done | Acceptance criteria are met and documentation is updated. |

## Roadmap Summary

| Phase | Name | Status | Goal |
| --- | --- | --- | --- |
| 0 | Discovery and Planning | Not Started | Define the product, users, requirements, and scope. |
| 1 | Project Setup | Not Started | Initialize repo, tooling, structure, and local environment. |
| 2 | Foundation Architecture | Not Started | Build app shell, routing, state, design system base, and storage/API foundations. |
| 3 | Authentication and Identity | Not Started | Add login, registration, sessions, roles, or extension onboarding as needed. |
| 4 | Core User Workflow | Not Started | Build the main workflow that delivers MVP value. |
| 5 | Feature Modules | Not Started | Add secondary features and integrations. |
| 6 | Settings and Customization | Not Started | Add preferences, account settings, themes, and configuration. |
| 7 | AI or Automation | Not Started | Add AI features, automation, background jobs, or smart suggestions if applicable. |
| 8 | Quality, Testing, and Accessibility | Not Started | Improve reliability, test coverage, accessibility, and performance. |
| 9 | Security and Privacy Review | Not Started | Review permissions, secrets, auth, data handling, and compliance. |
| 10 | Deployment and Release | Not Started | Ship to production, app store, Chrome Web Store, or API consumers. |
| 11 | Post-Launch Iteration | Not Started | Monitor, collect feedback, fix issues, and plan improvements. |

## Phase 0: Discovery And Planning

### Goal

Understand what should be built, why it matters, who it is for, and what version one must include.

### Tasks

- [ ] Write the project overview.
- [ ] Define the problem statement.
- [ ] Identify target users.
- [ ] Write user personas.
- [ ] List user stories.
- [ ] Define MVP scope.
- [ ] Define non-goals.
- [ ] Identify competitors or alternatives.
- [ ] Identify risks and assumptions.
- [ ] Define success metrics.
- [ ] Create first draft of `PRD.md`.

### Deliverables

- Completed `PRD.md`
- Initial `FEATURES.md`
- Initial `MEMORY.md`
- Open questions list

### Acceptance Criteria

- [ ] MVP is clearly defined.
- [ ] Target users are clear.
- [ ] Primary user flow is written.
- [ ] Risks and assumptions are documented.
- [ ] Stakeholders agree on scope.

### Exit Checklist

- [ ] Product owner approval.
- [ ] Technical lead review.
- [ ] Design direction identified.
- [ ] No critical open questions blocking setup.

## Phase 1: Project Setup

### Goal

Create the base project with tooling, conventions, and local development commands.

### Tasks

- [ ] Initialize repository.
- [ ] Add package manager configuration.
- [ ] Install framework and core dependencies.
- [ ] Add TypeScript or equivalent typing.
- [ ] Add linting.
- [ ] Add formatting.
- [ ] Add testing framework.
- [ ] Add basic folder structure.
- [ ] Add environment variable template.
- [ ] Add Git ignore rules.
- [ ] Add project README.
- [ ] Add CI pipeline if applicable.

### Deliverables

- Working local development environment
- `README.md` with setup commands
- `.env.example`
- Lint and format commands
- Initial test command

### Acceptance Criteria

- [ ] New contributor can install and run the project using documented steps.
- [ ] Build command succeeds.
- [ ] Lint command succeeds.
- [ ] Test command runs.
- [ ] Folder structure matches `Architecture.md`.

### Example Commands

```bash
npm install
npm run dev
npm run build
npm run lint
npm run test
```

## Phase 2: Foundation Architecture

### Goal

Build the application foundation before feature work begins.

### Tasks

- [ ] Create app shell.
- [ ] Add routing or navigation.
- [ ] Add layout system.
- [ ] Add design tokens.
- [ ] Add base UI components.
- [ ] Add state management foundation.
- [ ] Add API client foundation.
- [ ] Add error handling foundation.
- [ ] Add logging foundation.
- [ ] Add persistent storage adapter.
- [ ] Add loading, empty, and error patterns.
- [ ] Add test utilities.

### Deliverables

- App shell
- Shared layout
- Base components
- Service layer
- Storage layer
- Error model
- Test setup

### Acceptance Criteria

- [ ] App can render a real shell.
- [ ] Navigation works.
- [ ] Basic UI components follow design rules.
- [ ] API calls go through a single client or service pattern.
- [ ] Errors have a standard shape.
- [ ] Persistent settings can be saved and loaded if required.

## Phase 3: Authentication And Identity

Use this phase only if the project requires accounts, OAuth, roles, or connected services. For local-only tools or simple extensions, replace this with onboarding and permissions.

### Goal

Allow users to establish identity or complete onboarding safely.

### Tasks For Auth-Based Apps

- [ ] Add login page.
- [ ] Add registration page.
- [ ] Add password reset or magic link flow if required.
- [ ] Add session handling.
- [ ] Add protected routes.
- [ ] Add logout.
- [ ] Add current user endpoint or equivalent.
- [ ] Add role checks.
- [ ] Add auth error states.

### Tasks For Chrome Extensions

- [ ] Add onboarding page.
- [ ] Explain requested permissions.
- [ ] Add settings storage.
- [ ] Add optional integration connection flow.
- [ ] Add new tab, popup, or options page routing.

### Tasks For APIs

- [ ] Add token authentication.
- [ ] Add API key creation if required.
- [ ] Add scope validation.
- [ ] Add unauthorized and forbidden error responses.

### Acceptance Criteria

- [ ] Users can authenticate or complete onboarding.
- [ ] Protected areas are protected.
- [ ] Logout or disconnect works.
- [ ] Auth state survives refresh when expected.
- [ ] Expired sessions are handled.
- [ ] Permission errors are clear.

## Phase 4: Core User Workflow

### Goal

Implement the primary workflow that delivers MVP value.

### Template

Replace this with the product-specific workflow.

Example workflows:

- Create and manage tasks.
- Search resources from a dashboard.
- Create and publish content.
- Upload and process a file.
- Connect an account and view data.
- Call an API and view results.
- Ask an AI assistant and receive a safe answer.

### Tasks

- [ ] Build main page or screen.
- [ ] Build primary input form.
- [ ] Add validation.
- [ ] Add create/read/update/delete behavior if applicable.
- [ ] Add persistence.
- [ ] Add loading states.
- [ ] Add empty states.
- [ ] Add error states.
- [ ] Add success feedback.
- [ ] Add tests for core logic.
- [ ] Add feature documentation.

### Acceptance Criteria

- [ ] User can complete the primary workflow end to end.
- [ ] Data is persisted or submitted correctly.
- [ ] Errors are recoverable.
- [ ] UI works on supported viewport sizes.
- [ ] Tests cover meaningful business logic.

## Phase 5: Feature Modules And Integrations

### Goal

Add secondary features and integrations after the core workflow is stable.

### Candidate Features

- Dashboard widgets
- Notes
- Search
- Bookmarks
- Notifications
- Reports
- Calendar
- Payments
- File upload
- Import/export
- Third-party account connection
- GitHub/GitLab integration
- Weather or news integration
- AI assistant

### Feature Module Template

For each feature:

| Field | Value |
| --- | --- |
| Feature Name | [Name] |
| Owner | [Owner] |
| Priority | Must / Should / Could |
| Dependencies | [Dependencies] |
| Data Needed | [Data] |
| Risks | [Risks] |

Tasks:

- [ ] Write feature spec in `FEATURES.md`.
- [ ] Define UI states.
- [ ] Define API or storage behavior.
- [ ] Implement feature.
- [ ] Add tests.
- [ ] Update documentation.

Acceptance criteria:

- [ ] Feature meets documented requirements.
- [ ] Edge cases are handled.
- [ ] Failure states are handled.
- [ ] Feature does not break core workflow.

## Phase 6: Settings And Customization

### Goal

Let users control relevant preferences and account or app behavior.

### Common Settings

- Profile
- Theme
- Notifications
- Integrations
- Privacy
- Data export
- Data deletion
- Language
- Accessibility preferences
- API keys or developer settings

### Tasks

- [ ] Create settings page or screen.
- [ ] Add settings storage.
- [ ] Add validation.
- [ ] Add save feedback.
- [ ] Add reset behavior if needed.
- [ ] Add privacy controls.
- [ ] Add integration management.

### Acceptance Criteria

- [ ] Settings persist correctly.
- [ ] Invalid settings are rejected safely.
- [ ] Sensitive settings are protected.
- [ ] User receives clear feedback after changes.

## Phase 7: AI Or Automation

Use this phase only when the product includes AI, automation, background jobs, recommendations, or scheduled workflows.

### Goal

Add intelligent or automated behavior safely and measurably.

### Tasks

- [ ] Define use cases.
- [ ] Define model/provider.
- [ ] Define prompt templates.
- [ ] Define safety rules.
- [ ] Define token and cost limits.
- [ ] Add output validation.
- [ ] Add fallback behavior.
- [ ] Add logging and evaluation.
- [ ] Add human review when required.
- [ ] Add tests or eval cases.

### Acceptance Criteria

- [ ] AI feature has clear boundaries.
- [ ] Unsafe or low-confidence output is handled.
- [ ] User understands when AI is being used.
- [ ] Sensitive data handling is documented.
- [ ] Cost controls exist.

## Phase 8: Quality, Testing, And Accessibility

### Goal

Make the product reliable, usable, and maintainable.

### Tasks

- [ ] Add unit tests.
- [ ] Add integration tests.
- [ ] Add end-to-end tests for core flows.
- [ ] Test loading, empty, error, and success states.
- [ ] Test keyboard navigation.
- [ ] Test screen reader basics.
- [ ] Test responsive layouts.
- [ ] Test performance.
- [ ] Fix flaky tests.
- [ ] Document known test gaps.

### Acceptance Criteria

- [ ] Critical paths are covered.
- [ ] Tests pass in CI.
- [ ] Accessibility checklist passes for core flows.
- [ ] Performance targets are met or documented.
- [ ] No critical known bugs remain.

## Phase 9: Security And Privacy Review

### Goal

Ensure the product handles data, permissions, authentication, and dependencies safely.

### Tasks

- [ ] Review authentication.
- [ ] Review authorization.
- [ ] Review secrets.
- [ ] Review logging.
- [ ] Review data retention.
- [ ] Review dependency risk.
- [ ] Review browser or mobile permissions.
- [ ] Review Content Security Policy.
- [ ] Review API rate limits.
- [ ] Review AI data handling if applicable.
- [ ] Document accepted risks.

### Acceptance Criteria

- [ ] No known critical security issue remains.
- [ ] Permissions are minimal and justified.
- [ ] Secrets are not exposed.
- [ ] Sensitive data is not logged.
- [ ] Security documentation is updated.

## Phase 10: Deployment And Release

### Goal

Ship the product safely.

### Tasks

- [ ] Configure production environment variables.
- [ ] Run production build.
- [ ] Run tests.
- [ ] Run migrations if applicable.
- [ ] Create release notes.
- [ ] Update changelog.
- [ ] Prepare rollback plan.
- [ ] Deploy to production or package release.
- [ ] Verify release.
- [ ] Monitor logs and metrics.

### Release Targets

| Project Type | Release Destination |
| --- | --- |
| Web app | Vercel, Netlify, Cloudflare, custom server |
| Mobile app | App Store, Google Play, internal distribution |
| Chrome extension | Chrome Web Store |
| SaaS | Production environment |
| API | Public or private API gateway |
| AI app | Product environment with monitoring and evals |

### Acceptance Criteria

- [ ] Release artifact is created.
- [ ] Deployment succeeds.
- [ ] Smoke tests pass.
- [ ] Monitoring shows healthy behavior.
- [ ] Rollback plan is available.
- [ ] Changelog is updated.

## Phase 11: Post-Launch Iteration

### Goal

Learn from real usage and improve the product.

### Tasks

- [ ] Monitor errors.
- [ ] Review analytics.
- [ ] Collect user feedback.
- [ ] Prioritize bug fixes.
- [ ] Identify usability issues.
- [ ] Review performance.
- [ ] Review security events.
- [ ] Plan next roadmap cycle.

### Acceptance Criteria

- [ ] Launch issues are triaged.
- [ ] Critical fixes are scheduled or completed.
- [ ] Feedback is converted into roadmap items.
- [ ] Documentation reflects production reality.

## Phase Entry Checklist

Before starting any phase:

- [ ] Goal is clear.
- [ ] Tasks are listed.
- [ ] Dependencies are known.
- [ ] Acceptance criteria are defined.
- [ ] Required designs or API contracts are available.
- [ ] Risks are documented.

## Phase Exit Checklist

Before marking a phase done:

- [ ] All acceptance criteria are met.
- [ ] Tests are added or gaps documented.
- [ ] Documentation is updated.
- [ ] `MEMORY.md` is updated.
- [ ] Known bugs are documented.
- [ ] Next phase is unblocked.


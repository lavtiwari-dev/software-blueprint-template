# Software Project Blueprint

Reusable documentation template for planning, building, maintaining, and shipping software projects.

This blueprint can be copied into any repository before implementation begins. It is designed for:

- Web applications
- Mobile applications
- Chrome and browser extensions
- SaaS products
- AI applications
- Backend APIs
- Internal tools
- Open-source projects

The goal is to give every project a professional foundation: clear requirements, stable architecture, coding rules, phased delivery, design standards, testing strategy, deployment process, and project memory.

## How To Use This Blueprint

1. Copy the full folder into the root of a new project, usually as `docs/`.
2. Replace every placeholder written like `[Project Name]`, `[Owner]`, or `[Decision]`.
3. Delete sections that do not apply, but keep the decision recorded in `MEMORY.md`.
4. Complete `PRD.md` before writing application code.
5. Complete `Architecture.md`, `RULES.md`, `PHASES.md`, and `DESIGN.md` before building the first feature.
6. Update `MEMORY.md` after every meaningful change.
7. Update `CHANGELOG.md` for every release or user-visible change.
8. Keep documentation synchronized with code. Documentation that is not maintained becomes misleading technical debt.

## Recommended Folder Placement

```text
project-root/
├── docs/
│   ├── README.md
│   ├── PRD.md
│   ├── Architecture.md
│   ├── RULES.md
│   ├── PHASES.md
│   ├── DESIGN.md
│   ├── MEMORY.md
│   ├── FEATURES.md
│   ├── API.md
│   ├── DATABASE.md
│   ├── SECURITY.md
│   ├── TESTING.md
│   ├── DEPLOYMENT.md
│   ├── ENVIRONMENT.md
│   ├── CONTRIBUTING.md
│   └── CHANGELOG.md
├── src/
├── public/
├── package.json
└── README.md
```

## Documentation Map

| File | Purpose | Update Frequency |
| --- | --- | --- |
| `PRD.md` | Defines what to build, who it is for, why it matters, and how success is measured. | At project start and when product scope changes. |
| `Architecture.md` | Defines app flow, system design, folder structure, data flow, and technical decisions. | Before major technical changes. |
| `RULES.md` | Defines engineering rules, libraries, boundaries, coding standards, and error handling. | When team standards change. |
| `PHASES.md` | Breaks the project into implementation phases with tasks and acceptance criteria. | Every sprint or milestone. |
| `DESIGN.md` | Defines visual language, theme, typography, components, accessibility, and UX rules. | When UI design changes. |
| `MEMORY.md` | Tracks current work, completed work, decisions, blockers, and recent changes. | After every meaningful change. |
| `FEATURES.md` | Documents each feature in detail: requirements, behavior, states, edge cases, and tests. | Before or during feature implementation. |
| `API.md` | Documents endpoints, contracts, authentication, errors, rate limits, and examples. | Whenever API behavior changes. |
| `DATABASE.md` | Documents data models, storage choices, schema, indexes, migrations, and retention. | Whenever data shape changes. |
| `SECURITY.md` | Documents authentication, authorization, secrets, privacy, permissions, and threat model. | Before release and after security changes. |
| `TESTING.md` | Defines test strategy, tools, coverage expectations, test data, and QA checklist. | Before and during implementation. |
| `DEPLOYMENT.md` | Defines build, release, environments, CI/CD, rollback, monitoring, and release checklist. | Every release process update. |
| `ENVIRONMENT.md` | Defines local setup, required tooling, environment variables, services, and troubleshooting. | When setup changes. |
| `CONTRIBUTING.md` | Defines collaboration workflow, issue process, branch rules, PR standards, and reviews. | When team workflow changes. |
| `CHANGELOG.md` | Records user-visible changes by version and date. | Every release. |

## Recommended Workflow

### Phase 0: Project Kickoff

- Define the project idea in one paragraph.
- Write the problem statement.
- Identify the target users.
- Decide the MVP scope.
- List risks and assumptions.
- Fill the first version of `PRD.md`.

### Phase 1: Technical Planning

- Choose the tech stack.
- Define app architecture and folder structure.
- Decide state management and storage strategy.
- Define API contracts and security boundaries.
- Fill `Architecture.md`, `RULES.md`, `API.md`, `DATABASE.md`, and `SECURITY.md`.

### Phase 2: Product Planning

- Break work into phases.
- Define acceptance criteria for each feature.
- Create design tokens and UI rules.
- Fill `PHASES.md`, `FEATURES.md`, and `DESIGN.md`.

### Phase 3: Implementation

- Build one phase at a time.
- Update `MEMORY.md` after each meaningful change.
- Add tests with each feature.
- Keep docs in sync with the implementation.

### Phase 4: Release

- Complete the release checklist.
- Run quality gates.
- Update `CHANGELOG.md`.
- Deploy or package the application.
- Monitor logs, metrics, and user feedback.

## Definition Of Ready

A feature is ready to implement when:

- The user problem is clearly described.
- Acceptance criteria are written.
- UI states are defined.
- API or storage changes are documented.
- Security and privacy implications are considered.
- Dependencies are known.
- Test cases are identified.

## Definition Of Done

A feature is done when:

- It meets the acceptance criteria.
- It works across supported devices and browsers.
- Loading, empty, error, and success states are handled.
- Tests are added or the test gap is explicitly documented.
- Accessibility basics are satisfied.
- Security and validation rules are followed.
- Documentation and `MEMORY.md` are updated.
- The change is included in `CHANGELOG.md` when user-visible.

## Placeholder Convention

Use square brackets for replaceable values:

```text
[Project Name]
[Owner]
[Target User]
[API Provider]
[Environment Variable]
[Release Version]
```

Do not leave placeholders in production documentation unless they are intentionally unresolved and listed under blockers in `MEMORY.md`.

## Good Documentation Rules

- Be specific. Replace "fast" with a measurable goal such as "largest contentful paint below 2.5 seconds".
- Separate facts from assumptions.
- Link decisions to reasons.
- Explain tradeoffs, not just choices.
- Keep examples realistic.
- Update living documents when the code changes.
- Prefer checklists for repeated workflows.
- Prefer tables for comparisons and requirements.

## Project Types And How To Adapt

### Web App

Focus on routes, components, API integration, browser compatibility, accessibility, SEO when applicable, deployment, and monitoring.

### Mobile App

Add platform support, permissions, device APIs, offline behavior, push notifications, app store release process, and native build requirements.

### Chrome Extension

Add Manifest V3, extension permissions, new tab or popup flow, background service worker, content scripts, storage, content security policy, Chrome Web Store packaging, and permission rationale.

### SaaS Product

Add tenants, billing, roles, onboarding, audit logs, subscription states, analytics, customer support, SLAs, and compliance requirements.

### AI Application

Add model provider, prompt strategy, safety boundaries, evaluation, token budget, fallback behavior, data retention, privacy rules, hallucination handling, and human review flows.

### API Project

Add endpoint contracts, versioning, authentication, rate limits, request validation, response shape, observability, backward compatibility, and SDK/client examples.

## Maintenance Schedule

| Schedule | Action |
| --- | --- |
| Daily during active work | Update `MEMORY.md`. |
| Weekly | Review `PHASES.md`, open blockers, risks, and technical debt. |
| Before each release | Review `SECURITY.md`, `TESTING.md`, `DEPLOYMENT.md`, and `CHANGELOG.md`. |
| After each release | Record lessons learned and production issues. |
| Monthly | Prune outdated assumptions, update dependencies, and review architecture decisions. |

## Copy Checklist For New Projects

- [ ] Copy all Markdown files into the new repository.
- [ ] Replace project placeholders.
- [ ] Choose applicable project type sections.
- [ ] Remove irrelevant examples.
- [ ] Fill PRD MVP scope.
- [ ] Fill architecture and folder structure.
- [ ] Define rules and boundaries.
- [ ] Create phase plan.
- [ ] Define design system.
- [ ] Initialize memory log.
- [ ] Begin implementation only after Phase 1 is clear.

# software-blueprint-template

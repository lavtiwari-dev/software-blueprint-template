# Architecture: [Project Name]

This document defines how [Project Name] is structured internally: system design, app flow, folder structure, state management, data flow, API boundaries, storage, performance, and deployment architecture.

## Document Control

| Field | Value |
| --- | --- |
| Project | [Project Name] |
| Owner | [Technical Lead] |
| Status | Draft / Approved / Deprecated |
| Last Updated | [YYYY-MM-DD] |
| Version | [0.1.0] |

## Architecture Goals

The architecture should support:

- Clear separation of concerns.
- Predictable data flow.
- Testable modules.
- Secure handling of data and secrets.
- Fast local development.
- Incremental feature delivery.
- Maintainable folder structure.
- Reusable UI and business logic.
- Graceful error handling.
- Scalable deployment path.

## Architecture Principles

- Keep the domain model independent from UI details.
- Keep external API clients isolated in services.
- Keep reusable components separate from feature-specific components.
- Prefer explicit data contracts over implicit object shapes.
- Validate data at trust boundaries.
- Avoid global state for data that only belongs to one component.
- Prefer boring, proven architecture over clever patterns.
- Design for replacement of third-party services.
- Log useful diagnostic information without leaking sensitive data.

## High-Level System Diagram

```text
User
 |
 v
Client Application
 |
 +--> UI Layer
 |     +--> Pages / Screens
 |     +--> Layouts
 |     +--> Components
 |
 +--> State Layer
 |     +--> Local UI state
 |     +--> Server cache
 |     +--> Persistent app settings
 |
 +--> Domain Layer
 |     +--> Feature logic
 |     +--> Validation
 |     +--> Business rules
 |
 +--> Service Layer
 |     +--> API clients
 |     +--> Storage adapters
 |     +--> Auth provider
 |
 +--> External Systems
       +--> Backend API
       +--> Third-party APIs
       +--> Database
       +--> Browser APIs
       +--> AI provider
```

## Recommended Tech Stack

Choose only what the project needs.

| Layer | Recommended Options | Notes |
| --- | --- | --- |
| Frontend | React + TypeScript, Next.js, Vue, Svelte | Use a framework that matches routing and rendering needs. |
| Mobile | React Native, Expo, Flutter, native Swift/Kotlin | Choose based on team skill and platform requirements. |
| Styling | Tailwind CSS, CSS Modules, design system tokens | Avoid one-off inline styles for complex apps. |
| Components | shadcn/ui, Radix UI, custom design system | Use accessible primitives when possible. |
| State | Zustand, Redux Toolkit, TanStack Query, framework state | Separate server state from client UI state. |
| Backend | Node.js, Fastify, Express, NestJS, Django, Rails, Go | Choose based on team and product needs. |
| Database | PostgreSQL, SQLite, MongoDB, Redis | Choose based on data shape and scaling needs. |
| Auth | Auth.js, Clerk, Supabase Auth, Firebase Auth, custom OAuth | Avoid custom auth unless required. |
| Testing | Vitest, Jest, Playwright, Testing Library | Cover units, integration, and end-to-end flows. |
| Deployment | Vercel, Netlify, Cloudflare, Render, Fly.io, AWS, GCP, Azure | Match infrastructure complexity to project maturity. |
| Observability | Sentry, OpenTelemetry, Logtail, Datadog | Capture errors and production signals early. |

## Application Types

### Web Application Architecture

```text
Browser
 |
 v
Frontend App
 |
 +--> Routes
 +--> Components
 +--> State
 +--> API Client
 |
 v
Backend API
 |
 +--> Auth
 +--> Business Logic
 +--> Database
 +--> Background Jobs
```

Use this when:

- Users access through a browser.
- SEO or public pages may matter.
- The app uses server APIs.
- Multi-user collaboration may exist.

### Mobile Application Architecture

```text
Mobile App
 |
 +--> Screens
 +--> Navigation
 +--> Local Storage
 +--> Device APIs
 +--> Sync Engine
 |
 v
Backend API
 |
 +--> Auth
 +--> User Data
 +--> Push Notifications
```

Mobile-specific concerns:

- Offline mode
- App lifecycle
- Push notifications
- Permissions
- App store release process
- Native performance

### Chrome Extension Architecture

```text
Chrome Extension
 |
 +--> Manifest V3
 +--> New Tab Page
 +--> Popup Page
 +--> Options Page
 +--> Background Service Worker
 +--> Content Scripts
 +--> Chrome Storage
 +--> Chrome APIs
 |
 +--> External APIs
```

Manifest V3 concepts:

- `manifest.json` declares permissions and extension surfaces.
- New tab override replaces Chrome's new tab page.
- Popup is opened from the extension icon.
- Options page stores settings.
- Background service worker handles events.
- Content scripts interact with web pages when required.
- Chrome storage persists settings and user data.

### SaaS Architecture

```text
Client App
 |
 v
API Gateway / Backend
 |
 +--> Auth and Sessions
 +--> Tenant Resolver
 +--> Role Authorization
 +--> Billing
 +--> Domain Services
 +--> Database
 +--> Background Jobs
 +--> Email / Notifications
```

SaaS-specific concerns:

- Tenancy model
- Roles and permissions
- Billing lifecycle
- Audit logs
- Data isolation
- Subscription limits
- Admin tools

### AI Application Architecture

```text
Client
 |
 v
Backend Orchestrator
 |
 +--> Prompt Builder
 +--> Policy Checks
 +--> Retrieval / Context
 +--> Model Provider
 +--> Output Validation
 +--> Logging and Evaluation
```

AI-specific concerns:

- Prompt versioning
- Model selection
- Token budget
- Safety rules
- Data privacy
- Evaluation datasets
- Human review flows
- Fallback responses

### API-Only Architecture

```text
API Client
 |
 v
API Server
 |
 +--> Router
 +--> Middleware
 +--> Validation
 +--> Controller
 +--> Service
 +--> Repository
 +--> Database
```

API-specific concerns:

- Versioning
- Authentication
- Authorization
- Rate limiting
- Idempotency
- Pagination
- Error contracts
- SDK support

## Recommended Folder Structure

Use this as a starting point and adapt it to your framework.

```text
project-root/
├── docs/
├── public/
├── src/
│   ├── app/
│   ├── assets/
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   └── common/
│   ├── features/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── settings/
│   │   └── [feature-name]/
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   ├── store/
│   ├── styles/
│   ├── types/
│   ├── utils/
│   └── main.tsx
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── scripts/
├── .env.example
├── package.json
└── README.md
```

## Feature Folder Structure

Each feature should own its own logic where possible.

```text
src/features/[feature-name]/
├── components/
├── hooks/
├── services/
├── schemas/
├── types.ts
├── constants.ts
├── utils.ts
├── api.ts
├── store.ts
├── tests/
└── index.ts
```

Rules:

- Feature components can import shared UI components.
- Shared UI components must not import feature code.
- Feature services should call shared API clients.
- Feature types should be exported only when needed by other features.
- Avoid circular dependencies.

## Component Architecture

| Component Type | Purpose | Examples |
| --- | --- | --- |
| UI primitives | Reusable, style-focused components | Button, Input, Dialog |
| Layout components | Page structure | Sidebar, Header, Shell |
| Feature components | Feature-specific UI | TaskList, RepoCard |
| Page components | Route or screen containers | DashboardPage, SettingsPage |
| Provider components | Context and app setup | AuthProvider, QueryProvider |

Component checklist:

- [ ] Has a clear responsibility.
- [ ] Receives data through props unless global state is justified.
- [ ] Handles loading, empty, error, and success states when needed.
- [ ] Uses accessible labels and keyboard support.
- [ ] Does not directly call unrelated services.
- [ ] Is covered by tests when behavior is meaningful.

## Data Flow

Recommended default:

```text
User Action
 |
 v
UI Component
 |
 v
Feature Hook or Action
 |
 v
Validation
 |
 v
Service / API Client / Storage Adapter
 |
 v
State Update
 |
 v
UI Feedback
```

Rules:

- Validate user input before calling APIs.
- Normalize external data before storing or rendering.
- Keep API response types separate from internal domain types if the API is unstable.
- Use optimistic updates only when rollback behavior is defined.
- Treat local storage and browser APIs as unreliable external systems.

## State Management

Separate state into categories.

| State Type | Examples | Recommended Storage |
| --- | --- | --- |
| Local UI state | Modal open, selected tab, input draft | Component state |
| Shared UI state | Theme, sidebar collapsed | Lightweight store or context |
| Server state | User profile, repositories, records | TanStack Query or equivalent |
| Persistent local state | Settings, drafts, offline data | IndexedDB, local storage, Chrome storage |
| Sensitive state | Tokens, secrets | Secure storage/server session |

State rules:

- Do not store server data in a client store if a server cache library is used.
- Avoid duplicating the same state in multiple places.
- Store only serializable data in persistent stores.
- Version persisted state when schema may change.
- Define migration behavior before changing persisted data.

## API Layer

Recommended API structure:

```text
src/services/api/
├── client.ts
├── errors.ts
├── types.ts
├── auth.ts
├── endpoints/
│   ├── users.ts
│   ├── projects.ts
│   └── [resource].ts
└── index.ts
```

API client responsibilities:

- Set base URL.
- Attach auth headers.
- Apply request timeout.
- Parse responses.
- Convert errors to app-specific error types.
- Handle retries only when safe.
- Avoid leaking implementation details to UI.

## Error Handling Architecture

Error categories:

| Error Type | Example | User Response | Developer Response |
| --- | --- | --- | --- |
| Validation | Invalid email | Show field error | Fix schema if wrong |
| Auth | Expired session | Ask user to sign in | Check auth refresh |
| Permission | Access denied | Explain missing access | Check role policy |
| Network | Offline | Show retry option | Log frequency |
| Server | 500 error | Generic friendly error | Alert and inspect logs |
| Third-party | API limit | Show fallback | Monitor limits |
| AI output | Unsafe or low confidence | Ask user to revise | Improve prompt/eval |

Rules:

- Never show raw stack traces to users.
- Always provide a recovery path when possible.
- Log enough context to debug.
- Do not log secrets, tokens, passwords, or personal content.
- Convert unknown errors into a safe generic error.

## Authentication Flow

Choose the applicable flow.

### Session-Based Web Auth

```text
Login Form
 -> Backend validates credentials
 -> Backend creates session
 -> Client receives secure cookie
 -> Client requests current user
 -> App renders authenticated routes
```

### OAuth

```text
User clicks connect
 -> Redirect to provider
 -> Provider returns authorization code
 -> Backend exchanges code for tokens
 -> Backend stores tokens securely
 -> Client receives connected status
```

### API Token

```text
Client sends token
 -> API validates token
 -> API checks scopes
 -> Request proceeds or fails
```

Auth requirements:

- [ ] Token/session expiration is handled.
- [ ] Logout clears local sensitive state.
- [ ] Refresh behavior is defined.
- [ ] Unauthorized and forbidden states are distinct.
- [ ] Auth state is not guessed from local storage alone.

## Storage Architecture

Storage options:

| Storage | Use For | Avoid For |
| --- | --- | --- |
| Component state | Temporary UI state | Persistent data |
| Local storage | Small non-sensitive settings | Tokens, large data |
| IndexedDB | Larger local-first data | Highly sensitive secrets |
| Chrome storage | Extension settings and sync data | Large relational data |
| Server database | Shared, durable user data | Data that should stay local-only |
| Cache | Derived or temporary data | Source of truth |

Storage rules:

- Define source of truth for each data type.
- Encrypt sensitive data when required.
- Do not store secrets in frontend code.
- Provide data deletion behavior.
- Version local schemas.

## Background Jobs And Async Work

Use background jobs for:

- Email sending
- Report generation
- Scheduled sync
- AI processing
- Webhook handling
- Data import/export

Rules:

- Jobs must be idempotent where possible.
- Retry policies must be explicit.
- Failed jobs must be observable.
- Long-running work should not block user requests.

## Routing And Navigation

Define route strategy.

| Route | Access | Purpose |
| --- | --- | --- |
| `/` | Public / private | [Purpose] |
| `/login` | Public | Authentication |
| `/dashboard` | Private | Main app |
| `/settings` | Private | User settings |

Route checklist:

- [ ] Protected routes enforce auth.
- [ ] Missing routes show a useful 404 page.
- [ ] Loading states exist during auth checks.
- [ ] Deep links work.
- [ ] Browser back and forward behavior is sane.

## Permissions And Roles

| Role | Capabilities | Restrictions |
| --- | --- | --- |
| Guest | [Capabilities] | [Restrictions] |
| User | [Capabilities] | [Restrictions] |
| Admin | [Capabilities] | [Restrictions] |

Authorization rules:

- Enforce permissions on the server, not only the client.
- Keep role names stable.
- Use explicit policy checks for sensitive actions.
- Log administrative actions when needed.

## Performance Architecture

Performance patterns:

- Route-level code splitting.
- Lazy load heavy modules.
- Cache stable server data.
- Debounce expensive user input.
- Virtualize large lists.
- Use pagination.
- Optimize images.
- Avoid unnecessary global re-renders.
- Move expensive work to background jobs or workers.

Performance budgets:

| Metric | Target |
| --- | --- |
| Initial JavaScript | [Target] |
| Largest Contentful Paint | [Target] |
| Interaction latency | [Target] |
| API p95 latency | [Target] |
| Extension new tab load | [Target] |

## Observability

Minimum observability:

- Application errors
- API errors
- Auth failures
- Slow requests
- Background job failures
- Deployment version
- Key feature usage

Log fields:

- Timestamp
- Environment
- Version
- Request ID
- User ID or anonymous ID when allowed
- Error category
- Safe context

Do not log:

- Passwords
- Tokens
- API keys
- Private messages
- Prompt content unless explicitly allowed
- Personal data not required for debugging

## Security Architecture

Security boundaries:

- Browser/client is untrusted.
- External APIs are untrusted.
- User input is untrusted.
- Webhooks are untrusted until verified.
- AI model output is untrusted until validated.

Minimum requirements:

- Validate input.
- Sanitize output when rendering user content.
- Use HTTPS.
- Use secure cookies when applicable.
- Keep secrets server-side.
- Minimize permissions.
- Apply Content Security Policy.
- Review dependencies.

## Deployment Architecture

Describe how code moves from development to production.

```text
Local Development
 -> Pull Request
 -> CI Checks
 -> Preview Environment
 -> Staging
 -> Production
 -> Monitoring
```

Release checklist:

- [ ] Tests pass.
- [ ] Build passes.
- [ ] Security checks pass.
- [ ] Environment variables configured.
- [ ] Database migrations reviewed.
- [ ] Rollback plan exists.
- [ ] Changelog updated.
- [ ] Monitoring confirms healthy release.

## Architecture Decision Records

Use this format for important choices.

```text
ADR-[Number]: [Decision Title]

Status: Proposed / Accepted / Superseded
Date: [YYYY-MM-DD]

Context:
[What problem required a decision?]

Decision:
[What did we choose?]

Consequences:
[Positive and negative outcomes]

Alternatives Considered:
- [Alternative 1]
- [Alternative 2]
```

## Architecture Review Checklist

- [ ] Architecture supports MVP requirements.
- [ ] Folder structure is clear.
- [ ] State ownership is defined.
- [ ] API boundaries are clear.
- [ ] Storage source of truth is defined.
- [ ] Auth and permissions are documented.
- [ ] Error handling is consistent.
- [ ] Performance risks are known.
- [ ] Security risks are addressed.
- [ ] Testing strategy matches architecture.
- [ ] Deployment path is realistic.


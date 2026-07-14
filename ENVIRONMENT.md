# Environment Setup: [Project Name]

This document explains how to set up, configure, run, and troubleshoot [Project Name] locally and across environments.

## Supported Development Platforms

| Platform | Supported | Notes |
| --- | --- | --- |
| macOS | Yes / No | [Notes] |
| Windows | Yes / No | [Notes] |
| Linux | Yes / No | [Notes] |

## Required Tools

| Tool | Version | Required? | Purpose |
| --- | --- | --- | --- |
| Node.js | [Version] | Yes / No | JavaScript runtime |
| npm/yarn/pnpm | [Version] | Yes / No | Package manager |
| Python | [Version] | Yes / No | Scripts/backend |
| Docker | [Version] | Yes / No | Local services |
| Git | [Version] | Yes | Version control |
| Browser | [Version] | Yes / No | Web/extension testing |
| Mobile tooling | [Version] | If mobile | Native builds |

## Quick Start

```bash
git clone [repository-url]
cd [project-folder]
[install command]
[copy env command]
[dev command]
```

Example:

```bash
npm install
cp .env.example .env.local
npm run dev
```

## Environment Variables

Never commit real secrets.

| Variable | Required | Example | Description |
| --- | --- | --- | --- |
| `APP_ENV` | Yes | `development` | Current environment. |
| `APP_URL` | Yes | `http://localhost:3000` | App URL. |
| `API_BASE_URL` | Yes | `http://localhost:3001` | Backend API URL. |
| `DATABASE_URL` | If backend | `postgres://...` | Database connection. |
| `AUTH_SECRET` | If auth | `[secret]` | Auth signing secret. |
| `OPENAI_API_KEY` | If AI | `[secret]` | AI provider key. |
| `GITHUB_CLIENT_ID` | If OAuth | `[id]` | GitHub OAuth client ID. |
| `GITHUB_CLIENT_SECRET` | If OAuth | `[secret]` | GitHub OAuth client secret. |

## Environment File Rules

Recommended files:

```text
.env.example
.env.local
.env.development
.env.test
.env.production
```

Rules:

- `.env.example` contains variable names and safe examples only.
- Local secret files are ignored by Git.
- Production secrets are set in the deployment platform.
- Client-exposed variables must be intentionally public.
- Validate environment variables at startup.

## Local Services

| Service | Port | Required | Start Command |
| --- | --- | --- | --- |
| Frontend | [Port] | Yes | `[command]` |
| Backend | [Port] | If applicable | `[command]` |
| Database | [Port] | If applicable | `[command]` |
| Redis | [Port] | If applicable | `[command]` |
| Worker | N/A | If applicable | `[command]` |

## Common Commands

| Command | Purpose |
| --- | --- |
| `[install command]` | Install dependencies. |
| `[dev command]` | Start development server. |
| `[build command]` | Build production artifact. |
| `[test command]` | Run tests. |
| `[lint command]` | Run lint checks. |
| `[format command]` | Format files. |
| `[typecheck command]` | Run type checks. |
| `[db migrate command]` | Run database migrations. |
| `[db seed command]` | Seed local database. |

## Web App Setup Notes

- Confirm API base URL points to the correct environment.
- Confirm browser supports required APIs.
- Confirm HTTPS is used for features requiring secure context.
- Confirm CORS is configured for local development.

## Mobile App Setup Notes

- Install platform SDKs.
- Configure simulator/emulator.
- Configure signing credentials only when needed.
- Store secrets outside source control.
- Document native permissions.

## Chrome Extension Setup Notes

Local install steps:

1. Run the extension build command.
2. Open Chrome extension management page.
3. Enable developer mode.
4. Click "Load unpacked".
5. Select the build output folder.
6. Test new tab, popup, options, and content scripts as applicable.

Extension environment checklist:

- [ ] `manifest.json` exists.
- [ ] Icons are present.
- [ ] Build output includes all required assets.
- [ ] Permissions match actual feature usage.
- [ ] Content Security Policy is valid.

## Backend/API Setup Notes

- Start database.
- Run migrations.
- Seed local data.
- Start API server.
- Verify health endpoint.
- Verify auth configuration.

Health check example:

```bash
curl http://localhost:[port]/health
```

## AI App Setup Notes

- Configure model provider keys.
- Configure model names.
- Configure token limits.
- Configure safety rules.
- Use test prompts before production.
- Avoid real sensitive data in local testing unless approved.

## Database Setup

Steps:

```bash
[start database command]
[migration command]
[seed command]
```

Checklist:

- [ ] Database is running.
- [ ] Connection string is correct.
- [ ] Migrations applied.
- [ ] Seed data loaded if needed.
- [ ] Test user exists if needed.

## Test Accounts

Use fake data only.

| Role | Email | Password | Purpose |
| --- | --- | --- | --- |
| User | `user@example.com` | `[local-only password]` | Standard user testing |
| Admin | `admin@example.com` | `[local-only password]` | Admin testing |

Do not use real production credentials in docs.

## Troubleshooting

### Install Fails

Checklist:

- [ ] Correct runtime version is installed.
- [ ] Lockfile is present.
- [ ] Package manager matches project.
- [ ] Network access is available.
- [ ] Native build tools are installed if required.

### App Does Not Start

Checklist:

- [ ] Environment variables are set.
- [ ] Required ports are available.
- [ ] Database is running if needed.
- [ ] Dependencies are installed.
- [ ] Logs are checked.

### API Requests Fail

Checklist:

- [ ] API server is running.
- [ ] API base URL is correct.
- [ ] Auth token/session exists.
- [ ] CORS allows local origin if browser app.
- [ ] Request payload matches API docs.

### Database Connection Fails

Checklist:

- [ ] Database service is running.
- [ ] Connection string is correct.
- [ ] User has permissions.
- [ ] Database exists.
- [ ] Firewall or container network is not blocking connection.

### Chrome Extension Does Not Load

Checklist:

- [ ] Build folder selected, not source folder unless expected.
- [ ] Manifest is valid JSON.
- [ ] Required files exist.
- [ ] Service worker has no syntax errors.
- [ ] Permissions are valid.
- [ ] Chrome extension page shows no errors.

## Environment Review Checklist

- [ ] Setup instructions work from a clean machine.
- [ ] Required tools and versions are documented.
- [ ] Environment variables are documented.
- [ ] `.env.example` is safe.
- [ ] Common commands are documented.
- [ ] Troubleshooting covers common failures.
- [ ] Platform-specific setup is documented.


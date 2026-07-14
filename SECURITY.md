# Security And Privacy: [Project Name]

This document defines security requirements, privacy rules, threat model, authentication, authorization, secret management, permissions, data protection, and release security checks.

## Security Principles

- Security is part of product quality.
- The client is not trusted.
- User input is not trusted.
- External APIs are not trusted.
- AI model output is not trusted.
- Permissions should be minimal.
- Secrets should never be exposed.
- Sensitive data should be collected only when necessary.
- Security failures should be logged safely and handled clearly.

## Security Owner

| Field | Value |
| --- | --- |
| Security Owner | [Name] |
| Backup Owner | [Name] |
| Last Review | [YYYY-MM-DD] |
| Next Review | [YYYY-MM-DD] |

## Data Classification

| Data Type | Classification | Examples | Protection |
| --- | --- | --- | --- |
| Public content | Public | Public docs, marketing copy | Normal integrity controls |
| Account data | Personal | Name, email | Auth required |
| Credentials | Secret | Passwords, tokens, API keys | Hash/encrypt/store securely |
| User content | Personal or sensitive | Notes, files, messages | Access control and retention |
| Payment data | Sensitive | Billing info | Use compliant provider |
| AI inputs | Depends | Prompts, documents | Minimize and protect |

## Threat Model

| Threat | Impact | Mitigation |
| --- | --- | --- |
| Unauthorized access | Data exposure | Strong auth, authorization checks |
| XSS | Account or data compromise | Escape output, CSP, sanitize HTML |
| CSRF | Unwanted user action | SameSite cookies, CSRF tokens |
| Token leakage | Account compromise | Secure storage, no logs |
| Dependency vulnerability | Code execution or data exposure | Audit dependencies |
| Overbroad extension permissions | User distrust or abuse risk | Least privilege |
| Prompt injection | Unsafe AI behavior | Context isolation, output validation |
| Rate limit abuse | Cost or downtime | Rate limiting and quotas |

## Authentication

Authentication options:

- Session cookies
- OAuth
- Magic links
- Password login
- API keys
- JWTs
- SSO/SAML for enterprise

Rules:

- Use established auth providers where practical.
- Passwords must be hashed with a modern password hashing algorithm.
- Sessions must expire.
- Logout must invalidate session or token where possible.
- Multi-factor authentication should be supported for sensitive products.
- Auth errors should not reveal whether an account exists unless intentional.

Checklist:

- [ ] Login is protected against brute force.
- [ ] Password reset is safe.
- [ ] Session expiration is handled.
- [ ] Logout clears local sensitive state.
- [ ] Auth state is verified server-side.

## Authorization

Authorization answers: "What is this authenticated user allowed to do?"

Rules:

- Enforce authorization server-side.
- Do not rely on hidden UI as security.
- Check ownership for every user-owned resource.
- Check tenant boundaries for SaaS.
- Keep admin actions auditable.

Permission template:

| Role | Resource | Can Create | Can Read | Can Update | Can Delete |
| --- | --- | --- | --- | --- | --- |
| Guest | [Resource] | No | Limited | No | No |
| User | Own [Resource] | Yes | Yes | Yes | Yes |
| Admin | All [Resource] | Yes | Yes | Yes | Yes |

## Secrets Management

Secrets include:

- API keys
- OAuth client secrets
- Database URLs
- JWT signing keys
- Webhook signing secrets
- Private certificates

Rules:

- Never commit secrets.
- Use environment variables or managed secret stores.
- Rotate secrets after exposure.
- Use separate secrets per environment.
- Restrict secret access.
- Do not log secrets.
- Do not expose server secrets to client bundles.

Secret review checklist:

- [ ] `.env.example` contains names but no real values.
- [ ] `.gitignore` excludes local env files.
- [ ] Production secrets are stored in platform secret manager.
- [ ] Client-exposed variables are intentionally public.

## Input Validation

Validate:

- Request bodies
- Query parameters
- Path parameters
- File uploads
- Webhooks
- Environment variables
- AI tool/function arguments
- Browser extension messages

Rules:

- Validate at the server boundary.
- Validate client-side for user experience.
- Reject unexpected types.
- Limit string lengths.
- Limit file size and type.
- Normalize data before storage.

## Output Safety

Rules:

- Escape user-generated content.
- Sanitize HTML if rendering rich text.
- Avoid dangerous DOM APIs.
- Use Content Security Policy.
- Do not render untrusted Markdown without sanitization.
- Avoid exposing internal errors.

## Web Security

Recommended headers:

```http
Content-Security-Policy: [policy]
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: [policy]
```

Cookie rules:

- Use `HttpOnly`.
- Use `Secure` in production.
- Use `SameSite=Lax` or stricter where possible.
- Set appropriate expiration.

## Chrome Extension Security

Rules:

- Use Manifest V3.
- Request minimum permissions.
- Avoid remote code execution.
- Use strict CSP.
- Validate messages between extension contexts.
- Treat content script data as untrusted.
- Avoid injecting scripts unless necessary.
- Document why each permission is required.

Permission table:

| Permission | Required? | Purpose | Risk | Alternative |
| --- | --- | --- | --- | --- |
| `storage` | Yes | Save settings | Low | None |
| `tabs` | Optional | [Purpose] | Medium | Use activeTab |
| `bookmarks` | Optional | [Purpose] | Medium | Manual shortcuts |

## Mobile Security

Rules:

- Store tokens in secure storage/keychain.
- Avoid logging sensitive data.
- Use certificate pinning only when justified.
- Protect local databases when required.
- Handle lost or shared devices.
- Respect platform permission guidelines.

## API Security

Rules:

- Authenticate protected endpoints.
- Authorize every resource access.
- Apply rate limits.
- Validate request size.
- Use idempotency for retryable mutations.
- Verify webhook signatures.
- Use request IDs for tracing.
- Return safe error messages.

## AI Security

AI-specific risks:

- Prompt injection
- Data leakage
- Hallucinated facts
- Unsafe tool use
- Insecure generated code
- Overtrust in model output

Rules:

- Minimize sensitive context.
- Keep system instructions separate from user content.
- Validate model output before using it.
- Require user confirmation for destructive actions.
- Add allowlists for tools and external actions.
- Log AI failures safely.
- Evaluate prompts before production release.

## Privacy Requirements

Questions:

- What personal data is collected?
- Why is it needed?
- Where is it stored?
- How long is it retained?
- Can users export it?
- Can users delete it?
- Is third-party processing involved?

Privacy checklist:

- [ ] Data collection is documented.
- [ ] Data retention is documented.
- [ ] Third-party processors are listed.
- [ ] Analytics avoid sensitive content.
- [ ] User consent is collected when required.
- [ ] Delete/export path exists where required.

## Logging Rules

Do log:

- Request ID
- Error category
- Environment
- App version
- Safe diagnostic context

Do not log:

- Passwords
- Tokens
- API keys
- Private user content unless explicitly approved
- Full payment data
- Sensitive AI prompts

## Dependency Security

Checklist:

- [ ] Dependencies are actively maintained.
- [ ] License is acceptable.
- [ ] Known vulnerabilities are reviewed.
- [ ] Lockfile is committed.
- [ ] Dependency updates are tested.
- [ ] Build scripts are reviewed for risky packages.

## Incident Response

Incident template:

```text
Incident ID: [ID]
Date Detected: [YYYY-MM-DD]
Severity: Low / Medium / High / Critical
Summary: [What happened]
Impact: [Users/data affected]
Immediate Action: [Containment]
Root Cause: [Cause]
Resolution: [Fix]
Follow-up: [Prevention]
Owner: [Owner]
```

Severity:

- Critical: Active data breach, credential leak, major unauthorized access.
- High: Serious vulnerability or limited exposure.
- Medium: Security weakness without confirmed exposure.
- Low: Minor hardening issue.

## Security Review Checklist

- [ ] Auth is implemented correctly.
- [ ] Authorization checks exist server-side.
- [ ] Secrets are protected.
- [ ] Inputs are validated.
- [ ] Outputs are escaped or sanitized.
- [ ] Dependencies are reviewed.
- [ ] Permissions are minimal.
- [ ] Logs do not expose sensitive data.
- [ ] Rate limits exist where needed.
- [ ] Data deletion/export is defined where required.
- [ ] AI safety boundaries exist if applicable.
- [ ] Release security checks pass.


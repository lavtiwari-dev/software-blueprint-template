# API Documentation: [Project Name]

This document defines API contracts, authentication, request and response formats, error handling, versioning, rate limits, webhooks, SDK guidance, and integration rules.

Use this file for backend APIs, frontend-to-backend contracts, third-party integrations, browser extension API usage, mobile app APIs, and AI provider calls.

## API Overview

| Field | Value |
| --- | --- |
| API Name | [API Name] |
| Base URL | [https://api.example.com] |
| API Style | REST / GraphQL / gRPC / WebSocket |
| Current Version | [v1] |
| Auth Method | [Session / OAuth / JWT / API Key] |
| Owner | [Owner] |
| Last Updated | [YYYY-MM-DD] |

## API Principles

- Contracts must be explicit.
- Errors must be predictable.
- Breaking changes require versioning.
- Requests must be validated.
- Responses must not expose sensitive data.
- Pagination is required for large lists.
- Mutations should be idempotent where possible.
- Rate limits should be documented.
- API behavior should be testable.

## Base URLs

| Environment | Base URL |
| --- | --- |
| Local | `http://localhost:[port]` |
| Development | `[development URL]` |
| Staging | `[staging URL]` |
| Production | `[production URL]` |

## Authentication

### Supported Methods

| Method | Usage | Notes |
| --- | --- | --- |
| Session Cookie | Web apps | Use secure, HTTP-only cookies. |
| Bearer Token | APIs/mobile | Tokens must expire and use scopes. |
| OAuth | Third-party access | Store provider tokens securely. |
| API Key | Developer APIs | Hash stored keys where possible. |

### Auth Header Example

```http
Authorization: Bearer [token]
```

### Authentication Errors

| Status | Code | Meaning |
| --- | --- | --- |
| 401 | `UNAUTHENTICATED` | Missing or invalid credentials. |
| 403 | `FORBIDDEN` | Authenticated but not allowed. |

## Request Format

Default content type:

```http
Content-Type: application/json
Accept: application/json
```

Request rules:

- Use JSON for structured request bodies.
- Use query parameters for filtering, sorting, and pagination.
- Validate all input server-side.
- Reject unknown fields when strict contracts are required.
- Include idempotency keys for retryable mutations when needed.

## Response Format

Recommended success response:

```json
{
  "data": {},
  "meta": {
    "requestId": "req_123"
  }
}
```

Recommended list response:

```json
{
  "data": [],
  "pagination": {
    "nextCursor": "cursor_value",
    "hasMore": true
  },
  "meta": {
    "requestId": "req_123"
  }
}
```

Recommended error response:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields.",
    "details": [
      {
        "field": "email",
        "message": "Enter a valid email address."
      }
    ],
    "requestId": "req_123"
  }
}
```

## Error Codes

| HTTP Status | Code | Description | Retry? |
| --- | --- | --- | --- |
| 400 | `BAD_REQUEST` | Request is malformed. | No |
| 401 | `UNAUTHENTICATED` | Missing or invalid auth. | After auth |
| 403 | `FORBIDDEN` | User lacks permission. | No |
| 404 | `NOT_FOUND` | Resource does not exist. | No |
| 409 | `CONFLICT` | Request conflicts with current state. | Maybe |
| 422 | `VALIDATION_ERROR` | Input failed validation. | After fix |
| 429 | `RATE_LIMITED` | Too many requests. | Yes, after delay |
| 500 | `INTERNAL_ERROR` | Unexpected server error. | Yes |
| 503 | `SERVICE_UNAVAILABLE` | Temporary outage. | Yes |

## Pagination

Recommended cursor pagination:

```http
GET /v1/items?limit=20&cursor=[cursor]
```

Response:

```json
{
  "data": [],
  "pagination": {
    "nextCursor": "next_cursor",
    "hasMore": true
  }
}
```

Rules:

- Default limit: [number]
- Maximum limit: [number]
- Cursor pagination is preferred for changing data.
- Offset pagination is acceptable for simple admin tables.

## Filtering And Sorting

Example:

```http
GET /v1/items?status=active&sort=createdAt:desc
```

Rules:

- Document supported filters.
- Reject unsupported sort fields.
- Use stable sorting for paginated results.

## Rate Limits

| Client Type | Limit | Window | Notes |
| --- | --- | --- | --- |
| Anonymous | [Limit] | [Window] | [Notes] |
| Authenticated | [Limit] | [Window] | [Notes] |
| API Key | [Limit] | [Window] | [Notes] |

Rate limit headers:

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 42
X-RateLimit-Reset: 1720000000
```

## Idempotency

Use idempotency keys for operations that may be retried safely.

```http
Idempotency-Key: [unique-key]
```

Use for:

- Payments
- Order creation
- File processing jobs
- Expensive AI runs
- External API mutations

## Versioning

Recommended:

```text
/v1/resources
/v2/resources
```

Rules:

- Additive changes are usually non-breaking.
- Removing fields is breaking.
- Changing field meaning is breaking.
- Changing error shape is breaking.
- New required request fields are breaking.
- Deprecations must include migration guidance.

## Endpoint Template

```text
## [METHOD] /v1/[resource]

Purpose:
[What this endpoint does.]

Auth:
Required / Optional / None

Permissions:
[Role or scope required.]

Request:
[Path params, query params, body.]

Response:
[Success response.]

Errors:
[Possible error codes.]

Notes:
[Important behavior.]
```

## Example Endpoints

### GET /v1/me

Purpose:

Return the current authenticated user.

Auth:

Required.

Response:

```json
{
  "data": {
    "id": "user_123",
    "name": "Example User",
    "email": "user@example.com",
    "role": "user"
  }
}
```

Errors:

- 401 `UNAUTHENTICATED`

### GET /v1/items

Purpose:

Return a paginated list of items.

Query parameters:

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | No | Number of items to return. |
| `cursor` | string | No | Pagination cursor. |
| `status` | string | No | Filter by status. |

Response:

```json
{
  "data": [
    {
      "id": "item_123",
      "title": "Example item",
      "status": "active",
      "createdAt": "2026-07-14T00:00:00.000Z"
    }
  ],
  "pagination": {
    "nextCursor": null,
    "hasMore": false
  }
}
```

### POST /v1/items

Purpose:

Create a new item.

Request:

```json
{
  "title": "Example item",
  "description": "Optional description"
}
```

Response:

```json
{
  "data": {
    "id": "item_123",
    "title": "Example item",
    "description": "Optional description",
    "createdAt": "2026-07-14T00:00:00.000Z"
  }
}
```

Errors:

- 400 `BAD_REQUEST`
- 401 `UNAUTHENTICATED`
- 422 `VALIDATION_ERROR`

## Webhooks

Use webhooks when external systems need to notify this system.

Webhook requirements:

- Verify signature.
- Use replay protection.
- Store event ID for idempotency.
- Return quickly.
- Process long work asynchronously.
- Log failures safely.

Webhook template:

```text
Event: [event.name]
Source: [Provider]
Purpose: [Purpose]
Signature Header: [Header]
Retry Policy: [Policy]
Payload: [Example]
```

## Third-Party API Integrations

| Provider | Purpose | Auth | Rate Limit | Fallback |
| --- | --- | --- | --- | --- |
| [Provider] | [Purpose] | [Method] | [Limit] | [Fallback] |

Integration rules:

- Keep provider clients isolated.
- Normalize provider errors.
- Do not expose provider secrets to client code.
- Cache responses when allowed.
- Handle rate limits gracefully.
- Document required scopes.

## Browser Extension APIs

For Chrome extensions, document APIs used.

| Chrome API | Permission | Purpose | Required? |
| --- | --- | --- | --- |
| `chrome.storage` | `storage` | Persist settings | Yes |
| `chrome.tabs` | `tabs` | Read or manage tabs | Optional |
| `chrome.bookmarks` | `bookmarks` | Manage bookmarks | Optional |

Rules:

- Request only necessary permissions.
- Prefer optional permissions for advanced features.
- Explain why each permission is needed.

## AI Provider API Rules

If using AI:

- Define provider and model.
- Define prompt templates.
- Define input limits.
- Define output validation.
- Define retry policy.
- Define safety refusal behavior.
- Define token and cost limits.
- Never send unnecessary sensitive data.

AI request template:

```json
{
  "task": "[task name]",
  "model": "[model]",
  "input": "[sanitized input]",
  "maxOutputTokens": 800
}
```

## API Testing Checklist

- [ ] Auth required endpoints reject unauthenticated requests.
- [ ] Permissions are enforced.
- [ ] Validation errors are specific.
- [ ] Success responses match documented schema.
- [ ] Error responses match documented schema.
- [ ] Pagination works.
- [ ] Rate limits work.
- [ ] Idempotency works where required.
- [ ] Sensitive fields are not exposed.
- [ ] Third-party failures are handled.


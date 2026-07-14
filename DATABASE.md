# Database And Storage: [Project Name]

This document defines data models, storage strategy, schemas, relationships, migrations, indexes, retention, backups, and local storage rules.

Use this file for SQL databases, NoSQL databases, local storage, IndexedDB, Chrome storage, mobile storage, caches, queues, object storage, and vector databases.

## Storage Overview

| Field | Value |
| --- | --- |
| Primary Database | [PostgreSQL / MongoDB / SQLite / Firestore / Other] |
| Local Storage | [localStorage / IndexedDB / SQLite / Chrome storage / AsyncStorage] |
| Cache | [Redis / memory / CDN / browser cache] |
| Object Storage | [S3 / Cloudflare R2 / GCS / local] |
| Vector Store | [Pinecone / pgvector / Chroma / none] |
| Owner | [Owner] |
| Last Updated | [YYYY-MM-DD] |

## Data Principles

- Define one source of truth for each data type.
- Keep schemas explicit.
- Validate before writing.
- Use migrations for schema changes.
- Index for real queries.
- Avoid storing sensitive data unless necessary.
- Document retention and deletion.
- Back up important server-side data.
- Version local persisted data.

## Data Classification

| Classification | Examples | Storage Rules |
| --- | --- | --- |
| Public | Marketing content, public docs | Can be cached widely. |
| Internal | App configuration, non-sensitive metadata | Limit access to app/team. |
| Personal | Name, email, preferences | Store only when needed. |
| Sensitive | Tokens, private messages, financial data | Encrypt or protect strongly. |
| Secret | API keys, passwords | Never expose to client. |

## Entity List

| Entity | Description | Source Of Truth | Sensitive? |
| --- | --- | --- | --- |
| User | Person using the app | Database / auth provider | Yes |
| Account | Connected auth account | Database / auth provider | Yes |
| Project | User-created project | Database | Depends |
| Setting | User preferences | Local or database | Usually no |
| AuditLog | Important actions | Database | Depends |

## Entity Template

```text
## Entity: [Entity Name]

Purpose:
[Why this entity exists.]

Fields:
| Field | Type | Required | Unique | Description |
| --- | --- | --- | --- | --- |
| id | string | Yes | Yes | Primary identifier |

Relationships:
- [Relationship]

Indexes:
- [Index]

Retention:
[Retention policy]

Security:
[Access rules and sensitivity]
```

## Example Entity: User

Purpose:

Represents an authenticated user.

Fields:

| Field | Type | Required | Unique | Description |
| --- | --- | --- | --- | --- |
| `id` | string | Yes | Yes | Primary user ID. |
| `email` | string | Yes | Yes | User email address. |
| `name` | string | No | No | Display name. |
| `role` | string | Yes | No | User role. |
| `createdAt` | datetime | Yes | No | Creation timestamp. |
| `updatedAt` | datetime | Yes | No | Last update timestamp. |

Relationships:

- User has many sessions.
- User has many projects.
- User has many settings.

Indexes:

- Unique index on `email`.
- Index on `createdAt` if admin sorting is needed.

Security:

- Users can read their own profile.
- Admins can read user records when authorized.
- Email should not be exposed publicly.

## SQL Schema Example

```sql
CREATE TABLE users (
  id TEXT PRIMARY KEY,
  email TEXT NOT NULL UNIQUE,
  name TEXT,
  role TEXT NOT NULL DEFAULT 'user',
  created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_created_at ON users (created_at);
```

## NoSQL Document Example

```json
{
  "id": "user_123",
  "email": "user@example.com",
  "name": "Example User",
  "role": "user",
  "createdAt": "2026-07-14T00:00:00.000Z",
  "updatedAt": "2026-07-14T00:00:00.000Z"
}
```

## Local Storage Strategy

Use local storage carefully.

| Data | Storage | Reason | Expiration |
| --- | --- | --- | --- |
| Theme preference | localStorage / Chrome storage | Small non-sensitive setting | None |
| Draft content | IndexedDB | Larger user-generated content | User controlled |
| Auth token | Avoid localStorage | Sensitive | N/A |
| Cached API data | Query cache / IndexedDB | Offline or speed | [TTL] |

Rules:

- Do not store secrets in local storage.
- Do not rely on local storage as secure storage.
- Version persisted local data.
- Add migration behavior for shape changes.
- Provide clear reset behavior.

## Chrome Extension Storage

Options:

- `chrome.storage.local`: Device-local extension data.
- `chrome.storage.sync`: Small settings synced across Chrome profiles.
- IndexedDB: Larger structured extension data.

Rules:

- Use `chrome.storage.sync` only for small settings.
- Use `chrome.storage.local` for extension preferences and moderate data.
- Use IndexedDB for larger local-first data.
- Document storage limits and fallback behavior.

## Mobile Storage

Common options:

- SQLite
- AsyncStorage
- Secure storage/keychain
- File system

Rules:

- Store tokens in secure storage when available.
- Plan offline sync carefully.
- Handle app upgrades and migrations.
- Protect data on shared devices when required.

## Cache Strategy

| Data | Cache Location | TTL | Invalidation |
| --- | --- | --- | --- |
| [Data] | [Cache] | [TTL] | [Rule] |

Cache rules:

- Cache only when it improves UX or reduces cost.
- Do not cache sensitive data unless protected.
- Define TTL.
- Define invalidation.
- Avoid stale data for critical workflows.

## Indexing Strategy

Create indexes based on query patterns.

Query pattern template:

| Query | Fields | Frequency | Index Needed |
| --- | --- | --- | --- |
| Find user by email | `email` | High | Unique index |
| List projects by user | `userId`, `createdAt` | High | Compound index |

Index rules:

- Do not add indexes blindly.
- Review write cost.
- Add unique indexes for uniqueness constraints.
- Monitor slow queries.

## Migrations

Migration rules:

- Migrations must be versioned.
- Migrations must be reviewed.
- Destructive migrations require backup and rollback plan.
- Migrations should be tested on staging data.
- Large migrations may need background jobs.

Migration template:

```text
Migration: [name]
Date: [YYYY-MM-DD]
Purpose: [Why]
Forward change: [What changes]
Rollback: [How to rollback]
Data risk: Low / Medium / High
```

## Data Retention

| Data | Retention Period | Deletion Method | Owner |
| --- | --- | --- | --- |
| User account | Until deletion request | Hard/soft delete | [Owner] |
| Logs | [Duration] | Automatic expiry | [Owner] |
| Analytics | [Duration] | Aggregation/deletion | [Owner] |
| AI prompts | [Duration] | [Policy] | [Owner] |

Rules:

- Keep data only as long as needed.
- Provide deletion path when required.
- Document legal or compliance requirements.
- Do not retain AI inputs longer than necessary.

## Backup And Recovery

Backup requirements:

- Frequency: [daily/hourly/continuous]
- Retention: [duration]
- Storage location: [location]
- Encryption: Yes / No
- Restore test frequency: [frequency]

Recovery objectives:

| Metric | Target |
| --- | --- |
| RPO | [Recovery Point Objective] |
| RTO | [Recovery Time Objective] |

Checklist:

- [ ] Backups are automated.
- [ ] Restore process is tested.
- [ ] Backups are encrypted if needed.
- [ ] Access to backups is restricted.

## Data Access Rules

- Enforce access on the server.
- Users can access only their authorized data.
- Admin access should be logged.
- Avoid exposing internal IDs if that creates risk.
- Use row-level security where appropriate.
- Validate tenant ownership for SaaS products.

## Audit Logging

Audit important actions:

- Login failures
- Permission changes
- Billing changes
- Data exports
- Data deletion
- Admin actions
- Security-sensitive settings changes

Audit log fields:

- Actor
- Action
- Resource
- Timestamp
- IP or device when appropriate
- Safe metadata

## Vector Database Notes For AI Apps

If using retrieval-augmented generation:

- Document source data.
- Document chunking strategy.
- Store source references.
- Define embedding model.
- Define refresh strategy.
- Define deletion behavior.
- Avoid embedding sensitive data unless approved.

Vector record example:

```json
{
  "id": "chunk_123",
  "sourceId": "doc_123",
  "text": "Chunk text",
  "embeddingModel": "embedding-model-name",
  "metadata": {
    "ownerId": "user_123",
    "createdAt": "2026-07-14T00:00:00.000Z"
  }
}
```

## Database Review Checklist

- [ ] Entities are documented.
- [ ] Source of truth is clear.
- [ ] Sensitive data is identified.
- [ ] Indexes match query patterns.
- [ ] Migrations are planned.
- [ ] Retention policy is defined.
- [ ] Backup strategy is defined.
- [ ] Access rules are documented.
- [ ] Local storage is versioned.
- [ ] Deletion/export behavior is documented where required.


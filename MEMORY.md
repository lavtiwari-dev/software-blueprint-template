# Project Memory: [Project Name]

This is the living memory for [Project Name]. Update it after every meaningful change. It records current work, completed work, decisions, blockers, files being changed, technical debt, and next steps.

Do not treat this as a polished report. Treat it as a practical project log that helps any person or AI assistant continue work without losing context.

## Memory Rules

- Update after every meaningful code, design, or documentation change.
- Keep entries factual and dated.
- Do not delete important history.
- Move stale items to archived notes instead of removing them silently.
- Record decisions with reasons.
- Record blockers clearly.
- Link to relevant files when useful.
- Keep "Current State" updated at the top.

## Current State

| Field | Value |
| --- | --- |
| Current Phase | [Phase name or number] |
| Current Task | [What is being worked on now] |
| Current Owner | [Name] |
| Last Updated | [YYYY-MM-DD] |
| Project Status | Not Started / In Progress / Blocked / In Review / Released |
| Next Milestone | [Milestone] |

## Current Focus

[Write 2 to 5 sentences describing what is happening right now.]

Example:

`The project is currently in Phase 1: Project Setup. The repository structure, linting, formatting, and development commands are being configured. No product features have been implemented yet.`

## Completed Work

| Date | Work Completed | Files Changed | Notes |
| --- | --- | --- | --- |
| [YYYY-MM-DD] | [Completed item] | [Files] | [Notes] |

## Work In Progress

| Task | Owner | Started | Status | Notes |
| --- | --- | --- | --- | --- |
| [Task] | [Owner] | [Date] | In Progress | [Notes] |

## Next Tasks

| Priority | Task | Reason | Dependencies |
| --- | --- | --- | --- |
| High | [Task] | [Why next] | [Dependency] |
| Medium | [Task] | [Why next] | [Dependency] |
| Low | [Task] | [Why next] | [Dependency] |

## Files Currently Being Worked On

| File | Purpose | Owner | Status |
| --- | --- | --- | --- |
| [path/to/file] | [Why it is being changed] | [Owner] | [Status] |

## Important Decisions

Use this section for product, architecture, design, security, and process decisions.

| Date | Decision | Reason | Alternatives Considered | Owner |
| --- | --- | --- | --- | --- |
| [YYYY-MM-DD] | [Decision] | [Why] | [Alternatives] | [Owner] |

Decision entry template:

```text
Date: [YYYY-MM-DD]
Decision: [What was decided]
Reason: [Why it was decided]
Alternatives: [Other options considered]
Impact: [What changes because of this]
Follow-up: [Any action required]
```

## Open Questions

| Question | Owner | Needed By | Status |
| --- | --- | --- | --- |
| [Question] | [Owner] | [Date] | Open / Answered |

## Blockers

| Blocker | Impact | Owner | Required Action | Status |
| --- | --- | --- | --- | --- |
| [Blocker] | [What it blocks] | [Owner] | [Action] | Open |

Blocker rules:

- Be specific about what is blocked.
- Name who can unblock it.
- Name the next action.
- Do not mark a task blocked if there is still useful work that can continue.

## Known Bugs

| ID | Bug | Severity | Area | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| BUG-001 | [Bug description] | Low / Medium / High / Critical | [Area] | Open | [Notes] |

Severity guide:

- Critical: Data loss, security issue, app unusable.
- High: Core workflow broken.
- Medium: Important feature impaired.
- Low: Minor issue or polish.

## Technical Debt

| Debt Item | Impact | Proposed Fix | Priority |
| --- | --- | --- | --- |
| [Debt] | [Impact] | [Fix] | Low / Medium / High |

Technical debt examples:

- Temporary workaround needs replacement.
- Duplicate code should be extracted.
- Test coverage is missing for risky logic.
- API contract needs stronger validation.
- Component has too many responsibilities.

## Risks

| Risk | Likelihood | Impact | Mitigation | Status |
| --- | --- | --- | --- | --- |
| [Risk] | Low / Medium / High | Low / Medium / High | [Mitigation] | Open |

## Environment Notes

Use this section for setup details discovered during development.

| Date | Note |
| --- | --- |
| [YYYY-MM-DD] | [Environment note] |

Examples:

- Node version required.
- Local service must be running.
- API key required for integration.
- Browser extension must be loaded unpacked during development.

## Recent Changes Log

Append new entries at the top.

### [YYYY-MM-DD]

Changed:

- [Change]

Why:

- [Reason]

Files:

- [File path]

Validation:

- [Test/build/manual check]

Next:

- [Next task]

## Session Handoff Template

Use this when pausing work.

```text
Current phase:
[Phase]

Just completed:
[Completed work]

Currently working on:
[Current task]

Next recommended step:
[Next step]

Important files:
[Files]

Commands run:
[Commands]

Tests:
[Results]

Known issues:
[Issues]

Do not forget:
[Important reminder]
```

## Release Memory

| Version | Date | Summary | Known Issues | Rollback Notes |
| --- | --- | --- | --- | --- |
| [0.1.0] | [YYYY-MM-DD] | [Summary] | [Issues] | [Rollback] |

## Archive

Move old but still useful notes here.

### [Archived Date]

[Archived note]


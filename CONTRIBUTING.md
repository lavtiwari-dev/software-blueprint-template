# Contributing Guide: [Project Name]

Thank you for contributing to [Project Name]. This guide explains how to propose changes, set up the project, create branches, write commits, open pull requests, review code, and keep documentation updated.

## Contribution Principles

- Be respectful and clear.
- Keep changes focused.
- Explain why a change is needed.
- Follow the project rules.
- Add tests for meaningful behavior.
- Update documentation when behavior changes.
- Prefer small pull requests over large mixed changes.

## Getting Started

1. Read `README.md`.
2. Read `PRD.md` to understand product goals.
3. Read `Architecture.md` to understand system structure.
4. Read `RULES.md` before writing code.
5. Set up the local environment using `ENVIRONMENT.md`.
6. Check `MEMORY.md` for current work and known issues.

## Ways To Contribute

- Report bugs.
- Suggest features.
- Improve documentation.
- Add tests.
- Fix accessibility issues.
- Improve performance.
- Refactor code within existing architecture.
- Build approved roadmap features.

## Issue Guidelines

### Bug Report Template

```text
Title:
[Short bug title]

Environment:
[Browser/device/OS/version]

Steps to reproduce:
1. [Step]
2. [Step]
3. [Step]

Expected behavior:
[What should happen]

Actual behavior:
[What happened]

Screenshots/logs:
[Attach if useful]

Severity:
Low / Medium / High / Critical
```

### Feature Request Template

```text
Title:
[Short feature title]

Problem:
[What problem does this solve?]

Proposed solution:
[Suggested feature]

Alternatives:
[Other possible solutions]

Users affected:
[Who benefits]

Priority:
Must / Should / Could
```

## Branch Naming

Use:

```text
feature/[short-description]
fix/[short-description]
docs/[short-description]
test/[short-description]
refactor/[short-description]
chore/[short-description]
release/[version]
```

Examples:

```text
feature/task-filters
fix/oauth-expiry
docs/api-errors
```

## Commit Messages

Use:

```text
type(scope): summary
```

Types:

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `test`: Tests
- `refactor`: Internal code change without behavior change
- `perf`: Performance improvement
- `chore`: Tooling or maintenance
- `security`: Security improvement

Examples:

```text
feat(search): add provider selector
fix(tasks): persist completed status
docs(security): document extension permissions
```

## Pull Request Process

Before opening a PR:

- [ ] Rebase or update from main branch if needed.
- [ ] Run formatting.
- [ ] Run linting.
- [ ] Run type checks.
- [ ] Run relevant tests.
- [ ] Update documentation.
- [ ] Update `MEMORY.md` for meaningful changes.
- [ ] Update `CHANGELOG.md` for user-visible changes.

PR template:

```text
## Summary
[What changed?]

## Why
[Why was this change needed?]

## Changes
- [Change 1]
- [Change 2]

## Testing
- [Test or command]
- [Manual check]

## Screenshots
[Add for UI changes]

## Risks
[Risks or none]

## Rollback
[How to revert or disable]

## Checklist
- [ ] Tests pass
- [ ] Docs updated
- [ ] No secrets
- [ ] Accessibility considered
- [ ] Security considered
```

## Code Review Guidelines

Review for:

- Correctness
- Product behavior
- Security
- Privacy
- Accessibility
- Performance
- Maintainability
- Test coverage
- Consistency with docs

Good review comments:

- Explain the risk.
- Suggest a direction.
- Reference project rules.
- Distinguish blocking issues from suggestions.

Avoid:

- Personal preference without project rule.
- Large unrelated redesign requests.
- Vague comments like "clean this up" without explanation.

## Documentation Expectations

Update documentation when:

- Product behavior changes.
- Architecture changes.
- API contracts change.
- Data model changes.
- Security behavior changes.
- Environment setup changes.
- Deployment process changes.
- A user-visible feature changes.

Docs to check:

- `PRD.md`
- `Architecture.md`
- `RULES.md`
- `FEATURES.md`
- `API.md`
- `DATABASE.md`
- `SECURITY.md`
- `TESTING.md`
- `DEPLOYMENT.md`
- `ENVIRONMENT.md`
- `CHANGELOG.md`
- `MEMORY.md`

## Testing Expectations

Contributors should add tests for:

- New business logic.
- Bug fixes.
- Auth and permission behavior.
- Data transformations.
- API contracts.
- Critical UI flows.

When not adding tests, explain why in the PR.

## Security Reporting

Do not open a public issue for sensitive security problems.

Security contact:

```text
[security contact or email]
```

Security report should include:

- Summary
- Impact
- Steps to reproduce
- Affected versions
- Suggested mitigation if known

## Development Workflow

Recommended workflow:

1. Pick an approved issue or phase task.
2. Create a branch.
3. Make focused changes.
4. Add or update tests.
5. Update docs.
6. Run checks.
7. Open PR.
8. Address review.
9. Merge after approval.
10. Update memory/changelog if not already done.

## Contributor Checklist

- [ ] I understand the product goal.
- [ ] I followed architecture and rules.
- [ ] I kept the change focused.
- [ ] I tested the change.
- [ ] I updated docs.
- [ ] I avoided secrets.
- [ ] I considered accessibility.
- [ ] I considered security.


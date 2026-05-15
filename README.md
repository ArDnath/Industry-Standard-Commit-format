# Git Commit Message Formats

The most widely used standard for GitHub commit messages is **Conventional Commits**, which gives commits a predictable structure that works well for changelogs, semantic versioning, and team collaboration.[1]

## Standard format

```text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

This format separates the commit into a short subject line, an optional explanation body, and optional footers for issue links or breaking changes.[1]

## Standard commit types

| Type | Use case |
|---|---|
| `feat` | A new feature.[2] |
| `fix` | A bug fix.[2] |
| `docs` | Documentation-only changes.[2] |
| `style` | Formatting changes that do not affect code behavior.[2] |
| `refactor` | Code changes that neither fix a bug nor add a feature.[2] |
| `perf` | A performance improvement.[2] |
| `test` | Adding or updating tests.[2] |
| `build` | Build system or dependency changes.[2] |
| `ci` | Continuous integration or workflow changes.[2] |
| `chore` | Maintenance work that does not fit the other types.[2] |
| `revert` | Reverting a previous commit.[2] |

## Scope examples

A scope is optional and helps show which part of the codebase changed.[1]

```text
feat(auth): add Google login
fix(api): handle null Prisma response
chore(deps): bump Next.js version
```

## Breaking changes

Breaking changes can be marked with `!` after the type or by adding a `BREAKING CHANGE:` footer.[1]

```text
feat!: remove legacy v1 endpoints

BREAKING CHANGE: /api/v1 routes have been removed
```

## Footer examples

Common footers link issues or add contributor metadata.[3]

```text
Closes #42
Fixes #17
Co-authored-by: Name <email@example.com>
BREAKING CHANGE: config format changed
```

## Common writing rules

- Use the imperative mood, such as `add`, `fix`, or `update`, instead of past tense.[4]
- Keep the subject line short; a common guideline is around 50 characters.[2]
- Wrap body lines around 72 characters for readability in Git tools.[3]
- Do not end the subject line with a period.[3]
- Explain **what** changed and **why** in the body when extra context is needed.[3]

## Quick examples

```text
feat(ui): add dark mode toggle
fix(auth): prevent redirect loop after login
docs(readme): update setup instructions
refactor(api): split user service into smaller modules
ci(github): add pull request workflow
```

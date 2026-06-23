# Changelog

All notable changes to this project will be documented in this file.

This project follows a Commitizen-friendly style based on Conventional Commits. Keep entries grouped by change type and write them in plain language.

## [Unreleased]

### Added

- Add initial repository documentation with `README.md`.
- Add `AGENTS.md` with working instructions for Codex and other language model agents.
- Add base source and test directories for future components.
- Add changelog structure for future releases.
- Add operating agreement for sequencing changes, updating documentation, and keeping `AGENTS.md` as living repository memory.

### Changed

- Clarify documentation update expectations in `README.md`.

## Commitizen Reference

Recommended commit format:

```text
type(scope): short description
```

Examples:

```text
feat(components): add card component
fix(components): correct button disabled state
docs(readme): update setup instructions
chore(repo): bootstrap repository structure
```

Common types:

- `feat`: new functionality.
- `fix`: bug fixes.
- `docs`: documentation-only changes.
- `style`: formatting or style changes without behavior changes.
- `refactor`: code changes without new behavior or bug fixes.
- `test`: tests added or changed.
- `chore`: maintenance, tooling, or repository tasks.

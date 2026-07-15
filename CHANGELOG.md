# Changelog

All notable changes to this project will be documented in this file.

This project follows a Commitizen-friendly style based on Conventional Commits. Keep entries grouped by change type and write them in plain language.

## [Unreleased]

### Chores

- **project:** add a minimal `pyproject.toml` with Python metadata and development tools.
- **repo:** bootstrap repository structure and documentation.
- **repo:** add base source and test directories for future components.
- **changelog:** add Commitizen-friendly changelog structure for future releases.

### Documentation

- **agents:** add working instructions for Codex and other language model agents.
- **agents:** add operating agreement for sequencing changes, updating documentation, and keeping `AGENTS.md` as living repository memory.
- **agents:** document the required explicit approval step before repository-changing actions.
- **readme:** clarify documentation update expectations.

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

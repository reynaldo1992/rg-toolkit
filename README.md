# rg-toolkit

rg-toolkit is a personal toolkit repository intended to grow into a reusable collection of components, utilities, patterns, and supporting documentation.

The project is intentionally starting small. This repository structure is designed to make future additions easier to document, test, review, and maintain.

## Goals

- Provide a clear home for reusable technical assets.
- Keep implementation, tests, and documentation close enough to evolve together.
- Use predictable Git workflows and conventional commit messages.
- Maintain a changelog that can be read by humans and automated by tooling later.
- Preserve our working conventions so future changes start from the right context.

## Repository Structure

```text
rg-toolkit/
|-- src/
|   `-- components/
|-- tests/
|   `-- components/
|-- AGENTS.md
|-- CHANGELOG.md
|-- LICENSE
`-- README.md
```

## Directories

| Path | Purpose |
| --- | --- |
| `src/components/` | Source code for reusable components. |
| `tests/components/` | Tests that validate components in `src/components/`. |
| `AGENTS.md` | Working instructions, guardrails, and durable project memory for Codex and other language model agents. |
| `CHANGELOG.md` | Human-readable release and change history using a Commitizen-friendly style. |
| `pyproject.toml` | Basic project metadata, dependencies, and development tool configuration. |

## Getting Started

This project requires Python 3.11 or newer. Create and activate a virtual environment, then install the development tools:

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
```

The main dependency list is currently empty. Add libraries to `dependencies` in `pyproject.toml` when the project starts using them.

## Development Workflow

Use `developer` as the base branch for new work unless a specific task requires a different base.

Suggested branch naming:

```text
feat/<short-description>
fix/<short-description>
docs/<short-description>
test/<short-description>
refactor/<short-description>
chore/<short-description>
```

Examples:

```text
feat/add-button-component
docs/update-component-guidelines
chore/bootstrap-repo-structure
```

## Change Tracking

Each task should leave a clear trail:

1. Start from `developer` unless agreed otherwise.
2. Create a focused branch with a Conventional Commits-style prefix.
3. Make the code, structure, or documentation change.
4. Update the relevant documentation files.
5. Add a `CHANGELOG.md` entry under `[Unreleased]`.
6. Verify Git status and summarize the result.

## Commit Style

This repository follows Conventional Commits, which works well with Commitizen:

```text
type(scope): short description
```

Examples:

```text
feat(components): add button component
docs(readme): document repository workflow
test(components): add button rendering tests
```

Common commit types:

- `feat`: a new feature.
- `fix`: a bug fix.
- `docs`: documentation-only changes.
- `style`: formatting or code style changes without behavior changes.
- `refactor`: code changes that neither fix a bug nor add a feature.
- `test`: adding or updating tests.
- `chore`: maintenance tasks.

## Documentation Expectations

Documentation is part of the work, not a separate afterthought. Every meaningful change should be reflected in the relevant documentation in the same branch.

For each change, check whether these files need updates:

- `README.md`
- `AGENTS.md`
- `CHANGELOG.md`
- Any feature-specific documentation added in the future.

Use this rule of thumb:

- Update `README.md` when the public purpose, usage, setup, structure, or workflow changes.
- Update `AGENTS.md` when we learn or decide something that should guide future Codex/LM work in this repository.
- Update `CHANGELOG.md` for every notable change, using the `Unreleased` section until a release exists.
- If a change is intentionally not documented, mention why in the final work summary.

## License

This project is licensed under the terms included in `LICENSE`.

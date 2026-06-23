# AGENTS.md

This file is the entry point for Codex and other language model agents working in this repository.

## Repository Intent

`rg-toolkit` is a personal toolkit repository for reusable components, utilities, and supporting documentation. The project is currently in its bootstrap phase, so favor simple, explicit structure over premature abstraction.

## Current Structure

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

## Working Rules

- Treat `developer` as the base branch for new work unless the user explicitly says otherwise.
- Before making changes, check the current branch and working tree with Git.
- Before performing any repository-changing action, explain the intended approach and wait for explicit user approval.
- If starting new work from `developer`, create a dedicated branch using a Conventional Commits-style prefix:
  - `feat/<short-description>`
  - `fix/<short-description>`
  - `docs/<short-description>`
  - `test/<short-description>`
  - `refactor/<short-description>`
  - `chore/<short-description>`
- Keep changes scoped to the user request.
- Do not revert user changes unless the user explicitly asks for that.
- Prefer small, readable files and clear names.
- Add comments only when they explain non-obvious decisions.

## Operating Agreement

This repository should preserve the working context of the project as it evolves. Treat documentation as a living system that records both what changed and how we work.

## Approval Before Changes

The user wants an explicit approval step before any meaningful action is executed.

Before changing files, creating commits, switching or creating branches, pushing, installing dependencies, running migrations, or executing any action that materially changes repository state:

- Explain the proposed approach in plain language.
- List the files, directories, branch, commit message, or commands that are expected to be affected when relevant.
- Ask for explicit approval before proceeding.
- Wait for the user's approval before executing the change.

Small read-only inspection commands are allowed without prior approval when they are needed to understand the repository. If a request is urgent or ambiguous, still prefer asking before modifying state.

For every task:

- Start by reading the relevant files and checking Git status.
- Present the plan and request approval before making changes.
- Confirm whether the current branch is appropriate.
- Prefer starting from `developer` for new work.
- Create a task branch when the work is more than a tiny documentation typo.
- Use a branch name that describes the work clearly, for example `docs/update-agent-workflow` or `feat/add-card-component`.
- Keep each change sequenced and understandable: one task, one branch, one clear changelog entry.
- Update `CHANGELOG.md` under `[Unreleased]` for every notable change.
- Update `README.md` when the repository structure, usage, setup, workflow, or public-facing explanation changes.
- Update `AGENTS.md` whenever a new repository convention, repeated preference, workflow rule, or useful project memory is established.
- If a strong architectural, tooling, naming, or workflow decision is made, document it in the file where future maintainers and agents are most likely to look.
- Before finishing, review the changed files and report the current branch, changed files, and whether tests were run.

Do not treat this file as static. If the user asks for a new durable working preference, or if the repository gains a convention that future agents should follow, add it here in the same branch.

## Documentation Guardrails

When making changes, review whether documentation needs to be updated:

- Update `README.md` when repository usage, structure, setup, or workflow changes.
- Update `CHANGELOG.md` for user-visible or repository-structure changes.
- Update `AGENTS.md` when agent workflow, guardrails, or repository conventions change.
- Add local documentation near future features when it helps maintainability.

If documentation is not updated, be ready to explain why it was not necessary.

## Changelog Policy

Follow a Commitizen-friendly Conventional Commits style. Group changes under sections that map to commit types:

- `Features` for `feat`.
- `Bug Fixes` for `fix`.
- `Documentation` for `docs`.
- `Tests` for `test`.
- `Refactoring` for `refactor`.
- `Chores` for `chore`.
- `Styles` for `style`.

Keep the top section as `Unreleased` until a version tag exists.

Write entries with a bold scope followed by a concise description, for example:

```text
- **repo:** bootstrap repository structure and documentation.
- **agents:** document approval-before-change workflow.
```

Every notable change should have exactly one concise changelog entry unless the work naturally spans multiple commit-type categories. Prefer user-facing language over implementation detail.

## Testing Expectations

- Add or update tests when behavior changes.
- Place component tests under `tests/components/`.
- If tests cannot be run, state that clearly in the final response and explain why.

## Quality Checklist

Before finishing a task:

- Confirm the working tree state.
- Confirm the current branch.
- Verify files changed are intentional.
- Confirm `CHANGELOG.md` was updated for notable changes.
- Confirm `README.md` and `AGENTS.md` were considered and updated when needed.
- Run available tests or explain why there are none.
- Summarize what changed and mention any follow-up decisions the user should make.

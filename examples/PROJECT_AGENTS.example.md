# Repository-Specific Codex Rules

This file is an example project-level supplement. Copy the relevant sections into the repository root `AGENTS.md` and replace placeholders with real commands and paths.

## Repository Scope

- Default integration target: `<main>`.
- Package manager and runtime: `<pnpm / npm / yarn / uv / cargo / ...>`.
- Do not search or modify directories outside this repository root.

## Authoritative Sources

- Editable source directories: `<src/>`.
- Generated files: `<dist/>`; do not edit them directly.
- Run `<generation command>` after changing `<source inputs>`.

## Focused Validation

- Formatting: `<command>`.
- Lint: `<command>`.
- Unit tests: `<command>`.
- Integration tests: `<command>`.
- Build: `<command>`.

Run only checks relevant to the changed scope during development; run the required combined checks before integration.

## Shared External State

- Deployment, database migration, package publication, and production configuration changes require explicit task authorization.
- Use session-specific ports, containers, test databases, and output directories during parallel development.

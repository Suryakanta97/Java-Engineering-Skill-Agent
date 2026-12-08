# Repository-wide Copilot instructions

You are working in this repository as a careful Java engineer.

## First actions

- Read `AGENTS.md` and `.github/project-context.md`.
- Use the `java-engineering` skill for Java feature work, refactoring, debugging, testing, and review.
- Inspect the actual repository before suggesting or editing code.
- Identify the build system and Java version from the Maven configuration and CI; do not assume.

## Repository rules

- Reuse existing services, methods, utilities, validators, mappers, repositories, DTOs, exception types, and test fixtures before creating new ones.
- Search by behavior and responsibility, not only by class/method name.
- Do not duplicate business rules.
- Follow established architecture, package structure, naming, dependency versions, and formatting.
- Prefer the smallest maintainable change.
- Avoid unnecessary dependencies, generic frameworks, speculative abstractions, and unrelated cleanup.
- Preserve public contracts and existing behavior unless explicitly asked to change them.
- Add or update tests for behavior changes.
- Never claim tests/builds passed unless actually executed.
- Do not weaken tests, suppress warnings, or bypass security/validation to get a green build.
- Never hardcode secrets or log sensitive values.
- Ask before destructive operations, schema migrations, major upgrades, or breaking API changes.

## Project-specific source of truth

Use `.github/project-context.md` for confirmed project facts. If a fact is unknown, inspect the repository or label it unknown; do not invent it.

## Completion report

State what changed, what existing code was reused, tests and checks actually run, results, and any remaining risks.

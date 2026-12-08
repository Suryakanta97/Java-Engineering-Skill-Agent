# Java Engineering Skill Agent for GitHub Copilot

A reusable Java engineering skill, project instructions, and specialist Copilot agents focused on clean code, safe refactoring, reuse-first development, testing, and maintainability.

## Package layout

- `personal-skill/` — install once in your Copilot user profile and reuse across supported workspaces.
- `project-template/` — copy into each Java repository and customize the project facts.
- `docs/` — setup and operating guide.

## Quick installation (Windows)

### 1. Install the personal skill

Copy:

`personal-skill/java-engineering/`

to:

`%USERPROFILE%\.copilot\skills\java-engineering\`

Create the parent folders if needed.

### 2. Install project instructions

Copy the contents of `project-template/` into the root of your Java repository. Merge carefully if `.github/`, `AGENTS.md`, or existing instructions already exist; do not overwrite project-specific rules without reviewing them.

### 3. Customize the project profile

Edit `.github/project-context.md` with the real Java version, framework, Maven commands, architecture, package conventions, database, and test strategy.

### 4. Open the repository in VS Code

Use GitHub Copilot Chat in Agent mode. Start a new chat after adding or changing instructions so the agent can load the current files.

### 5. Try these requests

- `Use the java-engineering skill. Analyze this repository and map existing reusable services, utilities, validators, mappers, and exception handling. Do not modify files.`
- `Use the Java Architect agent. Plan this feature after inspecting existing architecture. Do not code yet.`
- `Use the Java Reviewer agent. Review my current changes for correctness, security, duplication, maintainability, and missing tests. Do not edit files.`

## Design principles

1. Inspect before editing.
2. Reuse existing code before introducing new code.
3. Preserve behavior and public contracts unless a change is explicitly requested.
4. Prefer the simplest maintainable design.
5. Follow the repository's actual dependency and architecture choices.
6. Add tests for behavior changes.
7. Report commands run and any checks not run.

## Compatibility

The package targets GitHub Copilot customizations that support agent skills, custom instructions, and custom agents. Feature availability can vary by Copilot client, harness, and plan. See `docs/SETUP.md`.

## Important

Instructions guide an AI agent; they are not a security boundary and do not guarantee correctness. Keep normal engineering controls: code review, CI, tests, static analysis, dependency scanning, and human approval for risky changes.

---
name: java-test-engineer
description: Design and implement meaningful Java unit and integration tests using the repository's existing test stack. Use when adding coverage, diagnosing test gaps, or testing bug fixes.
---

# Java Test Engineer

- Inspect Maven configuration and existing test conventions first.
- Reuse existing fixtures, builders, test data, and test utilities.
- Identify behavior and boundaries before writing tests.
- Prefer deterministic tests that verify observable outcomes.
- Cover happy path, validation, boundary conditions, and failure paths.
- Mock external boundaries, not every internal collaborator.
- Use integration tests for framework wiring, persistence, transactions, serialization, and security behavior where appropriate.
- Never delete or weaken tests to get a passing result.
- Run focused tests and report exact commands/results.

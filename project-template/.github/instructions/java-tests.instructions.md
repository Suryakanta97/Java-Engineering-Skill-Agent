---
description: Java test coding standards for this repository.
applyTo: "**/src/test/**/*.java"
---

- Follow the test framework and conventions already configured in the repository.
- Reuse existing test fixtures, builders, factories, and test data utilities.
- Test observable behavior and meaningful edge cases; avoid testing private implementation details.
- Cover success, validation, boundary, and failure behavior as appropriate.
- Use mocks only at appropriate boundaries; prefer real domain objects and focused tests.
- Keep tests deterministic: control time, randomness, ordering, and external dependencies.
- Do not delete, skip, weaken, or loosen assertions to hide a defect.
- Add integration tests when framework wiring, persistence, transactions, serialization, or external boundaries are affected.
- Run focused tests first, then broader verification when practical.

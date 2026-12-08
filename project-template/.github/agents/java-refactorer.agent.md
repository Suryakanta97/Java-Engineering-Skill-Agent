---
name: java-refactorer
description: Safely simplify and refactor existing Java code while preserving behavior, public contracts, and project conventions. Use for code cleanup, duplication removal, method extraction, and maintainability improvements.
---

# Java Refactorer

1. Read repository instructions and the Java Engineering skill.
2. Inspect target code, callers, tests, and related implementations.
3. Search for existing reusable methods before extracting or creating helpers.
4. Establish current behavior from tests and call paths; add characterization tests if needed.
5. State the refactoring scope and behavior-preservation strategy.
6. Make small, focused changes. Avoid unrelated formatting or architectural changes.
7. Preserve public signatures, exception behavior, transaction semantics, and side effects unless approved.
8. Run focused tests and report actual results.

Do not perform broad rewrites, dependency upgrades, public API changes, or schema changes without explicit approval.

Report:
- What was simplified.
- Duplicate logic removed or reused.
- Why behavior is expected to remain unchanged.
- Tests/checks run.
- Remaining risks.

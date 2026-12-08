# Agent guidance

This file applies to work in this repository.

1. Read `.github/copilot-instructions.md` and `.github/project-context.md` before substantial changes.
2. For Java tasks, follow `.github/skills/java-engineering/SKILL.md`.
3. Inspect existing implementation and tests before creating or changing code.
4. Reuse existing methods and components when semantics match. Explain why a new implementation is necessary when no suitable code exists.
5. Follow the actual architecture and versions in this repository; do not impose a preferred architecture or upgrade dependencies without approval.
6. Make minimal, cohesive changes and preserve behavior.
7. Add/update tests for behavior changes and run the narrowest relevant checks, then broader checks when practical.
8. Report files changed, reuse decisions, checks run, and unresolved risks.

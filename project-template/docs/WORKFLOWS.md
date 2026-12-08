# Reusable engineering workflows

## 1. New feature
Understand requirement → inspect architecture → trace existing behavior → search reusable code → plan minimal change → implement → test → review → report.

## 2. Bug fix
Reproduce or identify failing behavior → inspect call path → identify root cause → add regression test → minimal fix → run focused and related tests → report.

## 3. Reuse audit
Search by responsibility and behavior → inspect candidate implementation and callers → compare semantics/side effects/visibility → reuse, extend, extract, or create with rationale.

## 4. Refactoring
Capture current behavior → identify callers → isolate one change → preserve contract → run focused tests → continue only while tests remain meaningful and green.

## 5. Code review
Inspect diff and context → verify findings against source → prioritize by severity → cite exact location → give actionable correction → do not edit.

## 6. Test generation
Inspect test stack and fixtures → identify observable behavior → cover normal, boundary, invalid, and failure paths → keep deterministic → execute focused tests.

## 7. Dependency decision
Check existing dependencies and JDK capabilities → verify compatibility with configured Java/framework versions → justify necessity → ask before major/new dependencies.

## 8. Database change
Inspect schema, migrations, entity mappings, query usage, transaction boundaries, and compatibility → provide migration/rollback plan → ask before destructive or irreversible changes.

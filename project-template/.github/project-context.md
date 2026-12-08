# Project context — maintain this file

Copilot must verify these facts against repository files. Treat blank or `TBD` values as unknown.

## Project identity
- Project name: TBD
- Business purpose: TBD
- Repository/module layout: TBD

## Technology
- Java version/toolchain: TBD — verify `pom.xml` and CI
- Build tool: Maven (verify wrapper and effective configuration)
- Spring Boot/framework version: TBD — verify dependency management
- Persistence technology: TBD
- Database: TBD
- Messaging/integration: TBD
- API style and versioning: TBD
- Deployment/runtime: TBD

## Architecture
- Architectural style: TBD — describe what the code actually uses
- Package conventions: TBD
- Module boundaries: TBD
- Transaction conventions: TBD
- DTO/mapping conventions: TBD
- Exception/error response conventions: TBD
- Security/authentication/authorization: TBD

## Commands
Replace these with commands verified for this repository.

- Build: `./mvnw clean verify` (Windows: `mvnw.cmd clean verify`) if wrapper exists
- Unit tests: `./mvnw test`
- Package: `./mvnw package`
- Static analysis: TBD
- Formatting: TBD

Do not assume these commands are valid until the Maven wrapper, plugins, profiles, and CI configuration have been inspected.

## Existing reusable components
Copilot should discover these from source rather than relying on a stale hand-maintained list:
- Shared utilities: discover
- Validation: discover
- Mapping: discover
- Error handling: discover
- Persistence helpers: discover
- Security helpers: discover
- Test fixtures: discover

## Constraints
- Backward compatibility requirements: TBD
- Performance constraints: TBD
- Security/privacy constraints: TBD
- Migration constraints: TBD
- Coding exceptions approved by maintainers: TBD

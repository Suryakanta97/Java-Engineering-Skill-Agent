# Setup guide — Windows and VS Code

## A. Personal reusable skill

1. Extract the package.
2. Open File Explorer and enter `%USERPROFILE%\.copilot\skills`.
3. Create the `java-engineering` folder if it does not exist.
4. Copy `personal-skill/java-engineering/SKILL.md` into:
   `%USERPROFILE%\.copilot\skills\java-engineering\SKILL.md`
5. The skill is now in the personal Copilot skill location documented by GitHub/VS Code. Restart or start a new Copilot chat if it is not detected.

## B. Project template

1. Open your Java project root in VS Code.
2. Copy the contents of `project-template/` into that root.
3. Merge with existing `.github` files; do not overwrite custom instructions or agents without reviewing them.
4. Edit `.github/project-context.md` and replace `TBD` with verified project facts.
5. Keep `.github/skills/java-engineering/SKILL.md` in the repository if the whole team should share the skill.
6. Commit the instructions so the team receives the same baseline.

## C. Use the agents

Open Copilot Chat, switch to Agent mode, and select the available custom agent:
- Java Architect — analyze and plan.
- Java Reviewer — review without editing.
- Java Refactorer — simplify safely.
- Java Test Engineer — build test coverage.

Agent discovery depends on the Copilot client/harness. If an agent does not appear, verify its `.github/agents/*.agent.md` path and frontmatter, then reload the workspace or start a new chat.

## D. First-run audit prompt

Paste this into Copilot Chat:

> Use the java-engineering skill. Perform a read-only audit of this repository. Identify Java version, Maven modules, framework versions, architecture, package conventions, test stack, build commands, and CI checks. Map existing reusable services, methods, validators, mappers, repositories, exception handlers, configuration, and test fixtures. Identify duplicate logic and maintainability risks. Do not edit files. Cite paths and explain uncertainty.

After the audit, update `.github/project-context.md` with confirmed facts only.

## E. Feature implementation prompt

> Use the java-engineering skill. First inspect the existing implementation and tests. Search for reusable methods and components by behavior. Present a short plan and identify files to change. Then implement the smallest maintainable change, add/update tests, run focused tests and relevant build checks, and report what was reused and what was newly created. Preserve existing behavior and contracts.

## F. Refactoring prompt

> Use the java-refactorer agent. Analyze the selected code and its callers. Identify duplication and existing reusable methods. Propose a behavior-preserving refactor. Do not change public contracts or unrelated code. Add characterization tests if needed, implement in small steps, and run focused tests.

## G. Review prompt

> Use the java-reviewer agent. Review the current diff and relevant surrounding code. Report only actionable findings with severity, file/line, scenario, impact, and correction. Check reuse, security, correctness, performance, compatibility, and tests. Do not modify files.

## H. Verify setup

- Confirm Copilot Chat is using the Copilot harness/Agent mode appropriate to the client.
- Start a fresh chat after installing customizations.
- Check that the Java Engineering skill is discovered when asking a Java task.
- Check that custom agents appear in the agent picker.
- Verify the agent follows repository instructions on a small, low-risk task.
- Keep human review and CI enabled.

## Notes

- Skills and instructions are guidance, not enforcement or a sandbox.
- Personal skill discovery can differ by client and harness.
- Repository instructions do not automatically apply to inline code completions.
- Do not assume an agent ran Maven commands unless it shows the command and result.

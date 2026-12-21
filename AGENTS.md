# ScriptFlow Repository Agent Instructions

## Source of Truth

- Follow [docs/requirements.md](docs/requirements.md) for approved product behavior.
- Follow [docs/architecture.md](docs/architecture.md) for system boundaries and implementation design.
- Use [docs/database-design.md](docs/database-design.md), [docs/api-design.md](docs/api-design.md), [docs/security-architecture.md](docs/security-architecture.md), and [docs/deployment-design.md](docs/deployment-design.md) for detailed implementation guidance.
- Implement tasks from [docs/tasks.md](docs/tasks.md) one at a time.
- Respect [docs/open-questions.md](docs/open-questions.md) and unresolved Architecture Decision Records under [docs/decisions/](docs/decisions/). If a task depends on a blocked decision, do not implement the dependent behavior. Implement only unblocked parts, list the blocking question or ADR in the completion report, and stop.

## Working Rules

- If rules conflict, apply them in this order:
  1. Blocked-decision rules in this file.
  2. Task scope and approval rules.
  3. Security and production rules.
  4. Testing and documentation rules.
  5. Coding conventions.
- Implement only the task whose ID the user names in the request. If no task ID is given, stop and ask which task in [docs/tasks.md](docs/tasks.md) to implement.
- Use the selected task's requirement IDs, dependencies, scope and acceptance criteria as the implementation contract.
- Use PowerShell for Windows development commands.
- Do not modify files outside the scope of the assigned task without approval.
- If approval is needed and not provided in the current request, do not make the change. List the file, the reason and the proposed edit in the completion report.
- Documentation changes are allowed only when a file is named in the selected task scope or the user explicitly requests it. [docs/requirements.md](docs/requirements.md), [docs/architecture.md](docs/architecture.md), and [docs/decisions/](docs/decisions/) are read-only unless the user explicitly approves the scope change.
- If a task depends on a blocked decision in [docs/open-questions.md](docs/open-questions.md) or an unresolved ADR, do not implement the dependent behavior. Implement only unblocked parts, list the blocking question or ADR in the completion report, and stop.
- Preserve modular monolith control-plane boundaries and keep execution workers independently deployable.
- Never hardcode credentials or secrets.
- If a task needs a credential or secret, use a named placeholder or environment-variable reference, document the required setting in the completion report, and do not request or store the secret value.
- Do not add a dependency unless the selected task documentation or an ADR in [docs/decisions/](docs/decisions/) approves it. If no such approval exists, write the justification in the completion report and stop before adding the dependency.
- Do not bypass tests to make a build pass.
- If tests or the build fail and the fix is outside the task scope or unclear, stop and report the failing test names and error output. Do not mark the task complete.
- Add or update tests for every functional change.
- Follow the repository's established coding conventions.
- Do not make breaking API or database changes without documenting the migration and compatibility impact.
- Never execute infrastructure-changing scripts against production.
- Update documentation when behavior or configuration changes.
- At completion, report all modified files, tests executed and known limitations.
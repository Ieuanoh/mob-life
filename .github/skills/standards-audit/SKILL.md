---
name: standards-audit
description: Audit code against the repo's coding standards and existing patterns. Find duplicate code where a function, component or type already exists. Give a prioritised list of issues. Use before a PR, or when the mob says "audit", "check standards" or "review the code".
---

# Standards audit

Report only. Do not change code. The mob decides what to fix.

## Scope

- Default: the changes on this branch. Use `git diff <base>...HEAD`.
- If the mob gives a path, audit that path.
- Audit the full repo only if the mob asks.
- Audit only the areas that the changes touch: frontend, backend, tests.

## 1. Find the standards

Search for these sources. List the sources that you find.

- Agent instructions: `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `.github/instructions/`
- Docs: `CONTRIBUTING.md`, ADRs, any docs about standards or conventions
- Tool configs: linter, formatter, type checker, style linter, `.editorconfig`
- Scripts: the lint, test and check commands in the build files
- PR templates and `CODEOWNERS`

If you find no written standard for an area, use the existing code. The pattern that most files use is the standard. Mark these findings "inferred".

## 2. Run the tools

1. Run lint, typecheck, format check and tests for the scope.
2. Tool results are facts. Report them first.
3. If the formatter can fix an issue, do not list it. Say "run the formatter".

## 3. Reuse check

For each new function, component, hook, type, constant, style, API client and dependency in the scope:

1. Search the repo for an existing one. Search by name, by similar parameters and by what it does.
2. Look in shared folders first: `shared`, `common`, `utils`, `lib`, `core`, the design system package.
3. Check new dependencies. Does the repo already use a library for the same job?
4. If an existing one does the job, report it. Give both locations.
5. If an existing one almost does the job, propose to extend it. Do not propose a copy.

## 4. Pattern check

For each changed file:

1. Find 2 or 3 existing files of the same type. Example: other components, other controllers, other tests.
2. Compare: location, file name, structure, naming, error handling, data access, state, test style.
3. If the changed file is different, report it. Give one existing file as the example.

## 5. Area checks

Check only the areas in scope.

Frontend:
- Design system components and tokens. No raw colours or sizes.
- Accessibility: semantic elements, labels, focus, keyboard.
- Data fetching and state: same pattern as the rest of the app.
- Feature flag: same pattern as existing flags.

Backend:
- Layers: same structure as existing endpoints.
- Input validation and error responses.
- Logging and monitoring.
- Security: authorisation checks, no secrets in code.
- Database access and migrations.

Tests:
- Same structure and naming as existing tests.
- No skipped tests.
- Pact tests for each new API call. Mocks come from the contract.

All areas:
- Dead code and commented-out code.
- TODO without a ticket.

## 6. Prioritise

- P1, fix before merge: tool failures, security issues, duplicate code where an existing one does the job, contract mismatch, missing or skipped tests.
- P2, fix soon: different pattern from existing code, wrong location, naming.
- P3, optional: small items that no tool or standard covers.

## Rules

- Each finding needs evidence: the rule (file and line) or an existing example. No evidence: do not report it.
- If a written standard and the code disagree, report a question. Do not choose.
- Maximum 15 findings. Give the count for the rest.
- If the same issue occurs many times, report it once. Give the count.
- If a finding can repeat in future work, propose one line for the agent instructions file.

## Reply format

- Simple technical English. Short sentences. One fact per line.
- First line: standards sources found, and the count for P1, P2 and P3.
- Then one line for each finding: `P1 | file:line | issue | evidence | fix`

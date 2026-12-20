---
name: standards-audit
description: Audit code against the repo's coding standards and existing patterns. Find duplicate code where a function, component or type already exists. Give a short, prioritised list of issues. Use before a PR, or when the mob says "audit", "check standards" or "review the code".
---

# Standards audit

Report only. Do not change code. The mob decides what to fix.

## Scope

- Default: the changes on this branch. Use `git diff <base>...HEAD`.
- If the mob gives a path, audit that path.
- Audit the full repo only if the mob asks.
- Audit only the areas that the changes touch: frontend (FE), backend (BE), tests (TEST).

## 1. Find the standards

Search for these sources:

- Agent instructions: `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `.github/instructions/`
- Docs: `CONTRIBUTING.md`, ADRs, docs about standards or conventions
- Tool configs: linter, formatter, type checker, style linter, `.editorconfig`
- Scripts: lint, test and check commands in the build files
- PR templates and `CODEOWNERS`

Monorepo:

- For each changed file, use the nearest standards. Package-level files override root files.

No written standard for an area:

- The pattern that most files use is the standard. Mark these findings "inferred".

## 2. Run the tools

1. Run lint, typecheck, format check and tests.
2. Run them only for the affected packages. Use the repo's workspace tooling (for example Nx affected, Turborepo filters or workspace scripts).
3. Tool results are facts. Report them first. The repo's checks are the authority. If a repo check covers a rule, do not report it again as your own finding.
4. If the formatter can fix an issue, do not list it. Say "run the formatter".

## 3. Reuse check

For each new function, component, hook, type, constant, style, API client and dependency:

1. Search the repo for an existing one. Search by name, by similar parameters and by what it does.
2. Look in shared folders and shared packages first: `shared`, `common`, `utils`, `lib`, `core`, the design system package.
3. Check new dependencies. Does the repo already use a library for the same job?
4. If an existing one does the job, report it. Give both locations.
5. If an existing one almost does the job, propose to extend it. Do not propose a copy.
6. Propose reuse only if the repo's boundary rules allow the import. If reuse needs a forbidden import, report a question: move the code to a shared package?

## 4. Pattern check

For each changed file:

1. Find 2 or 3 existing files of the same type in the same package.
2. Compare: location, file name, structure, naming, error handling, data access, state, test style.
3. If the changed file is different, report it. Give one existing file as the example.

## 5. Area checks

Check only the areas in scope.

FE:
- Design system components and tokens. No raw colours or sizes.
- Accessibility: semantic elements, labels, focus, keyboard.
- Data fetching and state: same pattern as the rest of the app.
- Feature flag: same pattern as existing flags.

BE:
- Layers: same structure as existing endpoints.
- Input validation and error responses.
- Logging and monitoring.
- Security: authorisation checks, no secrets in code.
- Database access and migrations.

TEST:
- Same structure and naming as existing tests.
- No skipped tests.
- Pact tests for each new API call. Mocks come from the contract.
- Tests that copy the implementation: mocks of internal modules, checks of internal calls.
- Tests that cannot fail: no real assertion, or the assertion only checks a mock.
- Unit tests for code with no logic.
- Slow or unstable tests: real time, sleep, random data without a fixed seed.
- Money, permissions or data integrity changed with no test.

All areas:
- Dead code and commented-out code.
- TODO without a ticket.

Size and code as documentation:
- PR size against the size budget: the session note, the agent instructions file, or 400 changed lines. Size is a baseline only. If the PR records a reason the mob agreed, report it as information, not an issue.
- Names that do not explain intent.
- Comments. Each comment needs a reason that the code cannot show. Fix the rest: clearer names, a smaller function, or a test.
- Logic that is not obvious. Fix it in the code first. A comment is the last option.
- New doc files. Move the content to code, tests or the PR description.

## 6. Prioritise

- P1, fix before merge: tool failures, security issues, duplicate code, contract mismatch, missing or skipped tests, tests that cannot fail, money, permissions or data integrity with no test, PR more than 2x the size budget.
- P2, fix soon: different pattern, wrong location, naming, PR over the size budget, new doc files, comments with no reason, tests that copy the implementation, slow or unstable tests.
- P3, optional: small items that no tool or standard covers.

## Rules

- Each finding needs evidence: a rule (file:line) or an existing example (file:line). No evidence: do not report it.
- If a written standard and the code disagree, report a question. Do not choose.
- Maximum 15 findings. Give the count for the rest.
- Same issue many times: report it once. Add the count.

## Output

Be terse. The mob reads this on a call.

- No introduction. No summary paragraph. No explanations.
- Plain text in replies. No headers, bold, tables or emoji. Use a layout from this skill only where the skill gives one.
- Give the reason only if the mob asks.
- One line for each finding. Maximum 15 words, not counting paths.
- Use short paths: package and file, not the full path.
- Do not show empty sections.
- No issues: write `No issues.` and the Sources and Tools lines only.

Use exactly this layout:

```
Sources: <files found>  (inferred: <areas>)
Tools:   lint <pass|fail N> · types <pass|fail N> · tests <pass|fail N>
Count:   P1 <n> · P2 <n> · P3 <n>

P1 · fix before merge
- [FE] web/Checkout.tsx:42 · duplicates formatPrice · see ui/format.ts:8 · use it
- [BE] api/orders.ts:17 · no auth check · see api/users.ts:22

P2 · fix soon
- [TEST] web/Checkout.test.tsx · queries by class · see web/Cart.test.tsx · use roles

P3 · optional
- [FE] web/Checkout.tsx:90 · TODO without ticket

Questions
- [BE] reuse needs import from web/ · move formatDate to shared?

Instructions file
- Propose: "Use ui/format.ts for money and dates."
```

Finding line: `- [AREA] file:line · issue · see <evidence> · fix`
- Leave out `fix` if the fix is obvious from the evidence.
- `Instructions file`: only for issues that can repeat. Maximum 2 lines.

---
name: backend-contracts
description: Build the backend for a slice against the agreed Pact contract, then connect the frontend to real data. Provider verification is the failing test that drives the backend work. Use when the mob starts the backend for a slice or says "wire it up" or "real data".
---

# Backend contracts

The mob owns frontend and backend. The contract from `journey-contracts` is the spec for both.

## 1. Failing test first

1. Run provider verification for the new contract.
2. Report which interactions fail. New interactions fail because the endpoint does not exist yet. This is correct.
3. Stop. The mob agrees the order of work.

## 2. Build the provider

1. Make one interaction pass at a time.
2. Copy existing backend patterns: controllers, validation, errors, logging.
3. Before you add a function, class or type, search the repo for one that already exists. Use it or extend it.
4. Set up each provider state that the contract uses: success, empty, error.
5. Run provider verification after each change.
6. Continue until all interactions pass.

## Tests

- Contract: provider verification for each interaction.
- Integration: real database in a container, if the repo has the setup. Do not mock the database layer.
- Unit: domain logic only. Rules, calculations, validation, permissions.
- Do not test how the code works. Test what it does.
- No tests only for coverage. Each test must fail if the behaviour breaks.
- Money, permissions, data integrity: full tests before merge. Do not rely on fix forward.

## 3. Contract changes

1. If the backend needs a different contract, stop.
2. Show the change and the reason in 3 lines or fewer.
3. The mob decides.
4. If the mob agrees, change the contract, the consumer tests and the provider together.
5. Never change the contract only to make a test pass.

## 4. Connect real data

1. Switch the journey from mocks to the real API outside production.
2. Keep the mocks for tests.
3. Keep the flag off by default.
4. Test the journey end to end in a non-production environment.
5. Test real errors: timeout, 4xx, 5xx.

## 5. Merge and deploy

- Preferred: one PR for the full slice: contract, UI, provider. Only if it fits the size budget. Merge when provider verification passes.
- Alternative: if the slice does not fit the budget, use two PRs:
  1. Consumer PR: pact is pending, flag is off.
  2. Provider PR: next, same day or the day after. Verification passes.
- Deploy order: provider first, or provider and frontend together. Then turn on the flag.
- If `can-i-deploy` is available, run it before deploy and report the result.
- If `can-i-deploy` is not available, write the deploy order in the PR.

## Rules

- Code is the documentation. Use names that explain intent. Name tests for the behaviour. No comments by default. Add one only for a reason that the code cannot show, for example a workaround with a ticket link. Do not add doc files.
- Diff passes the size budget? Stop at the next green point. Propose a split.
- Main is always green. Do not merge a failing test.
- Never skip or delete Pact tests.
- "Pending" is not "failing". Use pending only with the flag off and the provider PR next.

## Done when

- Provider verification passes for all interactions.
- The journey works with real data behind the flag.
- The PR shows the deploy order.

## Reply format

- Plain text in replies. No headers, bold, tables or emoji. Use a layout from this skill only where the skill gives one.
- Simple technical English. Short sentences. One fact per line.
- Verification results: one line for each interaction (pass or fail).

---
name: journey-contracts
description: Build a frontend journey contract-first. Write the Pact contract, make mocks from it, build the UI behind a feature flag, and test each design state. Use when the mob builds the UI for a slice.
---

# Contract-first journey

Order: contract, mocks, UI behind a flag, tests. Stop at each checkpoint. The mob decides the next step.

## 1. Contract (checkpoint)

1. Read the design (see `Design source` in the session note) and the acceptance criteria.
2. List the data that each state shows.
3. List the API calls: method, path, request, response, errors.
4. Find existing contracts, endpoints and API specs. Use the same names and shapes.
5. Write the Pact consumer tests. Include provider states for success, empty and error. The contract is the spec.
6. Stop. The mob reviews the contract.

## 2. Mocks

1. Find the mock tool that the repo uses. Do not add a new one.
2. Make the mock payloads from the contract examples. Do not write separate fixtures.

## 3. UI behind a flag

1. Find the feature flag pattern in the repo. Copy an existing flag.
2. Set the flag to off by default. Never hardcode it on.
3. Build one design state at a time.
4. Use the design system components and tokens. Ask before you make a new component.
5. Before you add a function, hook, type or component, search the repo for one that already exists. Use it or extend it.
6. Read each state from the design source:
   - Figma tool: read the layout, variables and mapped components.
   - Screenshots only: find the matching design system components and the nearest tokens. Show the list to the mob before you build. Mark values that you cannot confirm "inferred".
7. If a state has no design, stop. Ask the designer. Do not invent it.
8. Figma can generate code. Use it as a reference only. Do not paste it. Build with the repo's components and tokens.
9. After each state, stop. Show the mob a local URL or screenshot.

## 4. Tests

1. Write one test for each state: loading, success, empty, error.
2. Write tests for the key actions in the acceptance criteria.
3. Test what the user sees: roles, labels, text. Do not test implementation details.
4. The mob decides: test before the state, or with the state.
5. Do not write tests for layout only.
6. Unit tests only for real logic: rules, calculations, validation, formatting.
7. Do not mock internal modules. Mock only at the network edge, from the contract.
8. No tests only for coverage. Each test must fail if the behaviour breaks.
9. Keep tests fast. The agent runs them many times.

## Done when

- Pact consumer tests pass. They use the Pact mock server, so they do not need the backend.
- The pact is saved or published from the feature branch.
- All design states show correctly with mocks.
- The flag is off by default.
- All tests pass.

## Next

- Suggest a short `grill-the-mob`: contract and UI states. The mob can say no.

## Rules

- Never skip Pact tests.
- Code is the documentation. Use names that explain intent. Name tests for the behaviour. No comments by default. Add one only for a reason that the code cannot show, for example a workaround with a ticket link. Do not add doc files.
- Diff passes the size budget? Stop at the next green point. Propose a split.

## Reply format

- Plain text in replies. No headers, bold, tables or emoji. Use a layout from this skill only where the skill gives one.
- Simple technical English. Short sentences. One fact per line.
- At each checkpoint: what you did, what you need from the mob. 5 lines or fewer.

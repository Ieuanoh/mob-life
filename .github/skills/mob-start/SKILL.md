---
name: mob-start
description: Start a mob session or a new slice. Get context from Jira, GitHub, the designs and the code. Agree the goal and slices with the mob. Use when the mob says "start" or "kick off".
---

# Mob start

The mob owns the goal. You get the context and show it. You do not decide.

## Steps

1. Ask the driver for the ticket key and the goal in one sentence. Do not continue without them.
2. Get the context. Read only. Do not change anything.
   - Jira (twg skill): description, acceptance criteria, design links, linked tickets, comments. If you do not know a command, use `twg help`.
   - GitHub (gh): PRs for this ticket. Use `gh pr list --search "<KEY>" --state all`. If a PR has a "Next slices" section, read it.
   - Design: get each screen and state. Use the first source that is available:
     1. Figma tool: open the linked frames.
     2. Images attached to the ticket (twg).
     3. Browser tool that can open the Figma link: take screenshots of the frames.
     4. Ask the mob for one screenshot of each screen and state. Save them in `.scratch/design/`. Check that `.scratch/` is in `.gitignore`. If not, ask the mob to add it.
   - List the screens and states. Put missing states (for example empty or error) in "Open questions".
   - Code: find where the feature is now. Find recent merged work in that area. Find one good example to copy.
3. Show the context in 12 lines or fewer:
   - Goal (the mob's words)
   - Acceptance criteria
   - Design links
   - API calls and contracts
   - Code to build on. Recent work that must stay.
   - Open questions
4. Ask the mob to correct it. Repeat until the mob agrees.
5. Propose thin slices. Each slice is one PR that can merge on its own, behind the flag, inside the size budget. Give an estimated size for each slice. The mob selects the order.
6. Find the branch naming convention. See "Branch name" below.
7. Propose the branch name for the first slice. The mob confirms.
8. Give the driver the commands:
   1. `git switch main && git pull`
   2. `git switch -c <branch name>`
   3. `mob start --create <minutes>`
9. Write the session note `.mob-session.md`. Maximum 20 lines:
   - Goal, ticket, design links, branch name
   - `Size budget`: <n> changed lines
   - `Design source`: Figma, ticket images, or `.scratch/design/`
   - Slices and status
   - Open questions
   - `Now / Next` line
   - `Grilled` line (empty at start; `grill-the-mob` updates it)
10. Commit the session note with the wip work. `mob next` then moves it to the next driver. `mob-done` deletes it.

## Size budget

- Default: 400 changed lines per PR. If the agent instructions file sets a budget, use it.
- Count added and removed lines. Do not count lockfiles, generated files, snapshots or pact files.
- Each slice must fit the budget and merge within one day.
- The budget is a baseline, not a perfect measure. It keeps changes small enough to review. The mob can agree to go over it. Record the reason in the PR.
- A slice is too big? Split it. Examples: contract and mocks first, one UI state at a time, backend behind the flag.

## Branch name

1. Find the convention. Look in this order:
   - Agent instructions file, `CONTRIBUTING.md`
   - Branch name rules in CI, hooks or branch protection
   - Recent branches: `gh pr list --state all --limit 30 --json headRefName`
2. Show the pattern and 2 real examples. Example pattern: `<type>/<TICKET>-<short-description>`.
3. Add the mob suffix at the end. Default: `-mob`. If the agent instructions file sets a different suffix, use it.
4. Example: `feature/ABC-123-checkout-errors-mob`.
5. If a rule does not allow the suffix, follow the rule. Tell the mob in one line.
6. No convention found: use `<TICKET>-<short-description>-mob`. Mark it "inferred".

`mob start` uses `mob/<branch name>` for its wip branch. `mob done` deletes it. The PR comes from `<branch name>`.

## Rules

- Do not write feature code.
- Do not make up acceptance criteria. Put gaps in "Open questions".
- If you cannot get some context, say so in one line. Do not guess.

## Reply format

- Plain text in replies. No headers, bold, tables or emoji. Use a layout from this skill only where the skill gives one.
- Simple technical English. Short sentences. One fact per line.
- 12 lines or fewer, unless the mob asks for more.

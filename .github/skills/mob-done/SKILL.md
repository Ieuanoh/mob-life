---
name: mob-done
description: Finish a slice or mob session. Run final checks, update the agent instructions, write the PR description, then run mob done. Use when the mob says "wrap up", "done" or "finish".
---

# Mob done

## Before you start

- If `grill-the-mob` did not run for this slice, run it first.
- Do the gap actions that the mob selected.

## Steps

1. Run the `standards-audit` skill on this branch.
2. Fix all P1 issues. The mob decides on P2 and P3.
3. Ask: "What did we correct the agent on more than once?"
4. Propose changes to the agent instructions file:
   - Maximum 3 new lines. One line each.
   - Lines that are now wrong. Remove them.
5. Change the file only when the mob approves. Keep it short: fewer than 60 lines.
6. Write the PR description from the session note and the diff:
   - What and why. Link the ticket and the design.
   - Scope. What is not included.
   - Flag name. How to turn it on.
   - Tests: states and contracts.
   - Design review and product review results.
   - Decisions from `grill-the-mob`, with reasons.
   - Deploy order.
   - Risks.
   - Next slices. The next `mob-start` reads this section.
7. Delete the session note `.mob-session.md` and any scratch files.
8. Give the driver the commands:
   1. `mob done` (changes are staged, not committed)
   2. `git commit` (add a `Co-authored-by:` line for each mob member, if the team uses them)
   3. `git push`
   4. `gh pr create` with the PR description
9. The driver runs each command, or approves it.

## Rules

- Do not push or open a PR without approval.

## Reply format

- Simple technical English. Short sentences. One fact per line.
- PR description: short. One line for each item where possible.

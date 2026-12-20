---
name: mob-next
description: Hand over to the next driver in a mob.sh session. Use when the timer ends or the mob says "next", "rotate" or "hand over".
---

# Mob next

## Steps

1. Run the fast checks for the changed area: tests, lint, typecheck, and the repo's rule checks (for example `ast-grep scan`).
2. Report the result in one line. A failure is OK during work. Record it.
3. Check the size: changed lines against the `Size budget` in the session note. Report in one line. Example: `Size: 230/400`.
4. Size more than 80% of the budget: propose to finish the slice at the next green point and start a new slice.
5. Update the `Now / Next` line in the session note `.mob-session.md`:
   - What we did
   - The next step
   - Any unfinished idea
6. Ask: "Did we correct the agent on anything in this rotation?"
7. If yes, propose one line for the agent instructions file. Add it only if the mob agrees.
8. Tell the driver to run `mob next`. Do not run it yourself.
9. Give the next driver a recap.

## Reply format

- Plain text in replies. No headers, bold, tables or emoji. Use a layout from this skill only where the skill gives one.
- Simple technical English. Short sentences. One fact per line.
- Recap: 3 lines or fewer.

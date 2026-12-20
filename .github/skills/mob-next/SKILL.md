---
name: mob-next
description: Hand over to the next driver in a mob.sh session. Use when the timer ends or the mob says "next", "rotate" or "hand over".
---

# Mob next

## Steps

1. Run the fast checks for the changed area: tests, lint, typecheck.
2. Report the result in one line. A failure is OK during work. Record it.
3. Update the `Now / Next` line in the session note `.mob-session.md`:
   - What we did
   - The next step
   - Any unfinished idea
4. Ask: "Did we correct the agent on anything in this rotation?"
5. If yes, propose one line for the agent instructions file. Add it only if the mob agrees.
6. Tell the driver to run `mob next`. Do not run it yourself.
7. Give the next driver a recap.

## Reply format

- Simple technical English. Short sentences. One fact per line.
- Recap: 3 lines or fewer.

---
name: mob-done
description: Finish a slice or mob session. Run final checks, update the agent instructions, write the PR description with a short session record and polish list, then run mob done. Use when the mob says "wrap up", "done" or "finish".
---

# Mob done

Merge fast. Polish later, in small follow-up PRs. Do not block the merge for polish.

## Before you start

- If `grill-the-mob` did not run for this slice, run it first.
- Do the gap actions that the mob selected.

## Steps

1. Run the `standards-audit` skill on this branch.
2. Fix all P1 issues. P2 and P3: the mob decides. Fix now, or put them in the polish list.
3. PR over the size budget? Propose a split: what merges now, what moves to the next slice. The mob decides.
4. Ask: "What did we correct the agent on more than once?"
5. For each repeated correction, select one:
   - A lint rule, if a code pattern can show the problem. Use the repo's rule tool (for example ast-grep). Add one bad and one good example as a rule test, if the repo has rule tests.
   - One line in the agent instructions file, if no code pattern can show it.
6. Instructions file lines that a lint rule now covers: remove them. Lines that are now wrong: remove them.
7. Maximum 3 changes. Make them only when the mob approves. Keep the instructions file fewer than 60 lines.
8. No rule tool in the repo? Propose the line now. Report in one line: "A rule tool would make this deterministic."
9. Ask: "Which areas need more polish? Who wants each one?" An owner is optional.
10. Write the PR description. Use the layout below.
11. If the polish list is not empty, propose one follow-up ticket (twg) that links to the PR. Make it only when the mob approves.
12. Delete the session note `.mob-session.md` and any scratch files.
13. Give the driver the commands:
    1. `mob done` (changes are staged, not committed)
    2. `git commit` (add a `Co-authored-by:` line for each mob member, if the team uses them)
    3. `git push`
    4. `gh pr create` with the PR description
14. The driver runs each command, or approves it.

## PR description layout

The PR is the record of the session. Keep it under 25 lines. Do not repeat what the code and tests show.

```
## What and why
<ticket link> · <design link>
<1 to 2 lines>

## Scope
In: <...> · Not in: <...>
Flag: <name> · how to turn it on

## Tests
<states, contracts>

## Reviews
Design: <result> · Product: <result>

## Deploy order
<...>

## Risks
- <...>

## Session record
Decisions:
- <decision> · <reason>
Grilled: <topics understood> · Gaps fixed: <n>

## Polish
- <area> · <what to improve> · <why> · owner: <name or open>

## Next slices
- <slice>
```

`refine-mobbed-work` reads "Session record" and "Polish". The next `mob-start` reads "Next slices".

## Rules

- Do not push or open a PR without approval.
- Do not write session records as files in the repo. The PR is the record.
- Code is the documentation. Do not add doc files.

## Reply format

- Plain text in replies. No headers, bold, tables or emoji. Use a layout from this skill only where the skill gives one.
- Simple technical English. Short sentences. One fact per line.

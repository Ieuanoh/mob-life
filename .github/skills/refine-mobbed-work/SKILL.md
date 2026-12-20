---
name: refine-mobbed-work
description: Help one developer polish an area of merged mob work. Read the session record and polish list from the mob's PR, respect the mob's decisions, keep the change small, and feed it back to the team. Use after a mob PR is merged, or when a developer says "refine", "polish" or "tweak" mob work.
---

# Refine mobbed work

One developer. One area. One small PR. The mob's decisions stand unless the mob agrees to change them.

## Start

1. Ask the developer for:
   - The mob PR number or the ticket key
   - The area to polish
   - What "better" means, in one sentence
   - The time box (default: half a day)
2. Get the context. Read only.
   - The mob PR (gh): "Session record", "Polish", "Scope" and the diff.
   - The ticket (twg) and the design source.
   - The current code in the area. It can be different from the PR.
3. Show in 8 lines or fewer:
   - The goal (the developer's words)
   - The polish item that matches, if there is one
   - Mob decisions that affect this area
   - Files in scope
4. Propose a plan. Maximum 5 steps. The developer confirms.

## Work

1. Create a branch from main. Example: `polish/<ticket>-<area>`.
2. Change only the files in scope.
3. Work in small steps. Keep the tests green after each step.
4. Before you add code, search for existing code. Use it or extend it.
5. Keep the contract the same. If it must change, follow `backend-contracts`.
6. Keep the feature flag pattern the same.

## Mob decisions

- If the plan changes a mob decision, stop.
- Show the decision, the reason and the proposed change. 3 lines or fewer.
- The developer can continue only if the mob agrees. Record it in the PR.

## Scope

- New ideas that are not in the goal: add them to the polish list on the ticket. Do not add them to this PR.
- If the change affects what the user sees or does, ask product or design before the PR.
- At the time box, stop. Report what is done and what is left.

## Finish

1. Run the `standards-audit` skill on this branch. Fix all P1 issues.
2. For UI changes, take before and after screenshots.
3. Write the PR description:

```
## Polish
Mob PR: #<n> · Ticket: <key> · Polish item: <item>
Goal: <one sentence>

## Changed
- <one line each>

## Mob decisions
Kept: <...> · Changed: <... and who agreed>

## Before / after
<screenshots, UI only>
```

4. Ask a mob member to review the PR. This shares the change back with the team.
5. Update the polish list on the ticket: done or left.
6. Do not push or open the PR without the developer's approval.

## Reply format

- Simple technical English. Short sentences. One fact per line.
- 8 lines or fewer, unless the developer asks for more.

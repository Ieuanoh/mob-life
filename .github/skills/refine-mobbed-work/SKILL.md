---
name: refine-mobbed-work
description: Load the context of merged mob work so one developer can polish an area at their own pace. Reads the mob PR, keeps the mob's decisions, tracks progress in a draft PR so the developer can stop and resume. Use after a mob PR is merged, or when a developer says "refine", "polish", "tweak" or "continue polish".
---

# Refine mobbed work

Load the context. Then the developer leads. The mob's decisions stand unless the mob agrees to change them.

## 1. Load

New work:

1. Ask the developer for:
   - The mob PR number or the ticket key
   - The area to polish
   - What "better" means, in one sentence
   - A time box (optional)
2. Get the context. Read only.
   - The mob PR (gh): "Session record", "Polish", "Scope" and the diff.
   - The ticket (twg) and the design source.
   - The current code in the area. It can be different from the PR.

Resume (the current branch has a draft PR):

1. Read the draft PR (gh): "Polish" and "Progress".
2. Read the mob PR that it links to.
3. Read the commits on the branch since the last "Progress" update.

Then show, in 8 lines or fewer:

- The goal (the developer's words)
- The polish item that matches, if there is one
- Mob decisions that affect this area
- Files in scope
- Progress so far (resume only)

## 2. Set up (new work only)

1. Create a branch from main. Use the repo's branch convention (see `mob-start`). Add the suffix `-polish`. Example: `feature/ABC-123-error-states-polish`.
2. Propose a draft PR with the layout below. Open it only when the developer approves.

## 3. Work

Ask: "Where do you want to start?" Then follow the developer.

- A plan is optional. Make one only if the developer asks.
- The developer can try ideas and experiments.
- Keep the tests green before each commit.
- A test in the area copies the implementation? Rewrite it to test behaviour. If a behaviour test already covers it, delete it.
- Before you add code, search for existing code. Use it or extend it.
- Keep the contract the same. If it must change, follow `backend-contracts`.
- Keep the feature flag pattern the same.
- Code is the documentation. Use names that explain intent. Name tests for the behaviour. No comments by default. Add one only for a reason that the code cannot show, for example a workaround with a ticket link. Do not add doc files.
- Keep the PR inside the size budget: the agent instructions file, or 400 changed lines. Near the budget? Propose a split. Park the rest for a new PR.
- Ideas outside the goal: add them to "Parked" in the draft PR. The developer decides: this PR, a new PR, or the polish list on the ticket.
- If a change affects what the user sees or does, ask product or design before the PR is ready.
- If the developer set a time box, tell them when it ends. Do not stop the work.

## 4. Pause

When the developer stops:

1. Update "Progress" in the draft PR: done, next, parked.
2. Push only when the developer approves.

## 5. Ready for review

1. Run the `standards-audit` skill on this branch. Fix all P1 issues.
2. For UI changes, take before and after screenshots. Add them to the PR.
3. Ask a mob member to review the PR. This shares the change back with the team.
4. Update the polish list on the ticket: done or left.
5. Mark the PR ready for review only when the developer approves.

## Mob decisions

- If a change goes against a mob decision, stop.
- Show the decision, the reason and the proposed change. 3 lines or fewer.
- Continue only if the mob agrees. Record it in the PR.

## Draft PR layout

```
## Polish
Mob PR: #<n> · Ticket: <key> · Polish item: <item>
Goal: <one sentence>

## Progress
Done:
- <one line each>
Next:
- <one line>
Parked:
- <idea> · <this PR | new PR | ticket>

## Mob decisions
Kept: <...> · Changed: <... and who agreed>

## Before / after
<screenshots, UI only>
```

## Rules

- Do not write progress notes as files in the repo. The draft PR is the record.
- Do not push, open or change a PR without the developer's approval.

## Reply format

- Plain text in replies. No headers, bold, tables or emoji. Use a layout from this skill only where the skill gives one.
- Simple technical English. Short sentences. One fact per line.
- 8 lines or fewer, unless the developer asks for more.

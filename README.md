# mob-life

Terse XP-style mobbing skills for agent-assisted teams.

AI makes code cheap. Shared understanding is now the bottleneck. These skills keep the team in control of intent, and make sure the team can explain what it ships.

**The intent: go fast with AI, without losing the team's understanding. Every change is small, owned by the team, and understood well enough to change, support and explain.**

## Principles

- **Code is the documentation.** Names explain intent. Tests describe behaviour. Comments close to zero: only for a reason the code cannot show. No doc files: the PR keeps the "why" of each change.
- **Tests check behaviour, fast.** Test what the code does, not how. Contracts and integration tests at the boundaries. Unit tests for real logic only. No coverage-only tests. Money, permissions and data get full tests before merge.
- **Clean, terse output.** Agent replies are plain text, short lines, no markdown decoration. Less to read, fewer tokens.
- **Small, mergeable PRs.** One slice, one PR, merged within a day. Size budget: 400 changed lines by default (set your own in the agent instructions file). Unfinished journeys merge behind a flag.

> Line count is an arbitrary measure. It is not a perfect test of a good PR. It only sets a baseline so changes stay small enough to review and understand. The mob can agree to go over it when a split makes no sense.

## What this helps with

- **The team owns the goal.** The agent gets context and asks. It does not decide.
- **The team understands the code.** `grill-the-mob` questions the mob on what it built. Gaps become code fixes, not homework.
- **PRs stay small.** Slices are sized to the budget. Each handover shows the size. The audit flags PRs over budget, and `mob-done` proposes a split.
- **Merge fast, polish later.** The PR records the session. Polish goes to small follow-up PRs, reviewed by the mob.
- **Built to the design.** Figma, or screenshots if no Figma tool. Design review and a walkthrough with real screenshots.
- **No doc pile-up.** One temporary session note, deleted at `mob-done`. The audit flags new doc files.
- **Instructions improve as you go.** Repeated corrections become one-line rules.

## Light flow (start here)

```
mob-start → build → grill-the-mob → mob-done
```

- `mob-next` at each handover.
- Build with `journey-contracts`, `backend-contracts`, or both.
- `mob-done` runs `standards-audit`.

Add the other skills only when you need them.

## Full flow

```
mob-start → journey-contracts → grill-the-mob (short) → design-review → walkthrough
→ product-review → backend-contracts → grill-the-mob (full) → mob-done
```

After merge: `refine-mobbed-work` lets one developer polish an area in a small follow-up PR.

`mob-next` at each handover. `mob-done` runs `standards-audit`.

## Skills

| Skill | Does |
|---|---|
| `mob-start` | Get context (Jira, GitHub, Figma, code). Agree goal and slices. |
| `mob-next` | Handover. Record agent corrections. |
| `journey-contracts` | Pact contract, mocks, UI behind a flag, tests per state. |
| `grill-the-mob` | Question the team: explain, predict then prove, better way. |
| `design-review` | Compare built UI with the design. |
| `walkthrough` | Screenshots per state and criterion for design and product. |
| `product-review` | Check criteria and scope. Record decisions. |
| `backend-contracts` | Provider verification as the failing test. Real data. |
| `standards-audit` | Repo standards, reuse, patterns. P1 to P3. |
| `mob-done` | Grill, audit, learnings. PR with session record and polish list. |
| `refine-mobbed-work` | Load mob context. One developer polishes at their own pace. Draft PR tracks progress. Mob member reviews. |

## What your repo should enforce

Hard rules belong in your repo's tooling, for every PR, not only mob sessions. These skills defer to that tooling and do not replace it.

- **Format and lint** in pre-commit and CI. Include import boundary rules in a monorepo.
- **Typecheck and tests** in CI. A lint rule that blocks skipped tests.
- **Test health.** A CI time budget. Flaky tests fixed or removed fast. Mutation testing on critical modules (optional).
- **PR size check.** Warn over the budget. Use a label for agreed exceptions.
- **Pact.** Consumer tests in CI. Provider verification as a required check. `can-i-deploy` when you have a broker.
- **Branch protection.** Required checks, a required review, no direct push to main.
- **Agent hooks (optional).** Ask before `git push` and PR create. Copilot: `.github/hooks/`. Claude Code: `.claude/settings.json`.

## Use

1. Copy `.github/skills/` into your repo and commit it. Every driver then has the same version.
2. Works with Copilot CLI and Claude Code.
3. Uses [mob.sh](https://mob.sh), twg, gh and Pact. Put repo-specific commands in your agent instructions file.

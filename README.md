# mob-life

Terse XP-style mobbing skills for agent-assisted teams.

AI makes code cheap. Shared understanding is now the bottleneck. These skills keep the team in control of intent, and make sure the team can explain what it ships.

## What this helps with

- **The team owns the goal.** The agent gets context and asks. It does not decide.
- **The team understands the code.** `grill-the-mob` questions the mob on what it built. Gaps become code fixes, not homework.
- **Small, reviewable changes.** Thin slices, one PR each. Main stays green.
- **Merge fast, polish later.** The PR records the session. Polish goes to small follow-up PRs, reviewed by the mob.
- **Built to the design.** Figma, or screenshots if no Figma tool. Design review and a walkthrough with real screenshots.
- **No doc pile-up.** One temporary session note. The PR keeps the "why".
- **Instructions improve as you go.** Repeated corrections become one-line rules.

## Flow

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

## Use

1. Copy `.github/skills/` into your repo and commit it. Every driver then has the same version.
2. Works with Copilot CLI and Claude Code.
3. Uses [mob.sh](https://mob.sh), twg, gh and Pact. Put repo-specific commands in your agent instructions file.

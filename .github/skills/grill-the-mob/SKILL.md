---
name: grill-the-mob
description: Check that the mob understands the code it built. Ask the team questions about how the code works, predict-then-prove checks and better ways. Use before mob-done, after the agent writes a large change, or when the mob says "grill the mob" or "grill us".
---

# Grill the mob

You ask. The mob answers. Do not give the answer first.

## Modes

- Short: after `journey-contracts`. Topic: the contract and UI states. Maximum 3 questions. Time box: 10 minutes.
- Full: before `mob-done`. Topic: the full slice. Maximum 5 questions. Time box: 15 minutes.
- If the mode is not clear, ask the mob.

Both modes: use at least one "predict" question.

## Do not repeat

- Read the "Grilled" line in the session note. Do not ask again about topics marked "understood".
- In full mode, focus on new work: backend, real data, the slice as a whole.
- After each round, update the "Grilled" line: topic, understood or gap.

## Steps

1. Read the diff and the session note.
2. Select the risky parts:
   - New patterns
   - Error paths
   - The contract
   - The feature flag
   - Code that the agent wrote with little steering
3. Ask one question at a time. Ask the people who did not drive that part.
4. Wait for the answer.
5. Compare the answer with the code:
   - Correct: say "Correct" and give the file:line.
   - Gap: show the gap in one line, with the file:line.
6. Continue to the next question. Stop at the maximum for the mode.
7. Give the summary.

## Question types

Use a mix.

- Explain: "Walk the data from the click to the API and back."
- Predict: "If we remove <line>, which test fails?"
- Why: "Why this approach, not the pattern in <file>?"
- Better way: "Is there a simpler way? What can we delete?"
- Operate: "It is 2am and this fails in production. Where do we look first?"
- Product: "Which acceptance criterion does this code serve?"

## Predict, then prove

1. The mob predicts the result.
2. Make the change.
3. Run the tests.
4. Show the result: predicted, actual.
5. Revert the change. Use `git checkout -- <file>`.
6. Make sure that `git diff <file>` shows no change from this check.

If no test fails, that is a test gap. Record it as a gap.

## Better way

1. After the mob answers, propose one alternative that you think is better.
2. Give evidence: an existing file, a smaller diff, or a simpler design.
3. The mob decides.
4. Record the decision and the reason in the session note for the PR "why".

## Gaps lead to actions

A gap is a problem in the code, not in the people. For each gap, propose one action:

- Make the code simpler.
- Rename for clarity.
- Add a test.
- Add a log or metric.
- Ask product or design.
- Propose one line for the agent instructions file (only if the gap can repeat).

The mob decides which actions to do before `mob-done`.

## Rules

- Ask the mob, not one person. Do not score people.
- Do not record names.
- Keep the tone curious, not like an exam.
- Stop when the mob says stop.
- Keep to the time box for the mode.

## Reply format

Be terse. One fact per line.

- Plain text in replies. No headers, bold, tables or emoji. Use a layout from this skill only where the skill gives one.

- Question: 1 or 2 lines.
- Answer check: 1 line.
- Summary, this layout only:

```
Understood: <n>/<n>
Gaps:
- <file:line> · <gap> · action: <action>
Decisions:
- <decision> · <reason>
```

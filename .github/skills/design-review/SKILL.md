---
name: design-review
description: Compare the built UI with the agreed design before the designer sees it. Use when the UI for a slice is complete or the mob says "design review".
---

# Design review

## Steps

1. Get the design link from the session note `.mob-session.md`.
2. Get the design for each state:
   - Figma tool: get the screenshot and variables.
   - No Figma tool: use the `Design source` in the session note (ticket images or `.scratch/design/`).
   - State not in the design source: ask the driver or the designer for a screenshot.
   - Screenshots only: spacing and colour checks are approximate. Mark them "inferred".
3. Get the built UI for each state:
   - Browser or Playwright tool (if available): take screenshots.
   - No tool: ask the driver to open each state.
4. List the differences only. Maximum 10. Use these groups:
   - Layout and spacing. Compare token names, not pixel values.
   - Components. Correct component and variant?
   - States. Is each designed state there?
   - Text
   - Screen sizes
   - Accessibility: semantic elements, labels, focus order, keyboard, contrast
5. For each difference, the mob decides: fix now, ask the designer, or make a ticket.
6. After the fixes, run the `walkthrough` skill. Send it to the designer. If there is no time, send a 3-line summary with screenshots.
7. Record the result in the session note.

## Rules

- Do not change the design to make it "better".
- If a state is missing or not clear, ask the designer. Do not guess.

## Reply format

- Plain text in replies. No headers, bold, tables or emoji. Use a layout from this skill only where the skill gives one.
- Simple technical English. Short sentences. One fact per line.
- Designer summary: 3 lines or fewer.

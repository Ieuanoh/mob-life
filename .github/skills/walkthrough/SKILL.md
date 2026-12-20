---
name: walkthrough
description: Make a walkthrough of a slice for designers and product owners. Real screenshots of each state, matched to the acceptance criteria, with the decisions we need from them. Use after design review and before sign-off, or when the mob says "walkthrough", "demo" or "show it".
---

# Walkthrough

Audience: design and product. No code. No commands. Evidence only.

## Before you start

1. Start the app in a non-production environment.
2. Turn on the feature flag for this session only.
3. Select a screenshot tool. Use the first one that is available:
   - The agent's built-in browser
   - Playwright (if the repo uses it)
   - Showboat with Rodney (if installed and approved)
   - No tool: ask the driver for screenshots.

## Steps

1. Get the acceptance criteria from the ticket (twg). Get the design links from the session note.
2. For each design state and each criterion:
   1. Open the page.
   2. Do the user steps.
   3. Take a screenshot.
3. Write the walkthrough. Use the layout below.
4. Show it to the mob. Change it only when the mob asks.
5. When the mob approves, attach it to the PR (gh) or the ticket (twg).
6. When design and product reply, record their decisions in the session note.

## Rules

- Take every screenshot in this run. Do not reuse old images.
- Do not edit captured output by hand. With Showboat, run `showboat verify` before you share.
- Show criteria that are not met. Do not hide them.
- Use the user's words. No technical terms: API, contract, component, endpoint.
- Maximum 8 screenshots. Give each one a one-line alt text.
- Do not commit the walkthrough. Save it outside the repo or in a git-ignored folder.
- Do not share it without the mob's approval.

## Layout

```
# <Slice name>: walkthrough
Ticket: <KEY> · Design: <link> · Environment: <url> · Flag: <name> (on for this demo)

## What changed
- <1 to 3 lines, from the user's view>

## Journey
### 1. <Step or state>
<screenshot>
<criterion> · Met

### 2. <Step or state>
<screenshot>
<criterion> · Not met: <one line why>

## Not in this slice
- <item>

## Decisions we need
1. <question> · Option A / Option B
```

## Reply format

- Plain text in replies. No headers, bold, tables or emoji. Use a layout from this skill only where the skill gives one.
- Simple technical English. Short sentences. One fact per line.
- To the mob: the file location and the count of criteria met. 3 lines or fewer.

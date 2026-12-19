---
name: team
description: Use when a Wirepane design is big enough to split across several agents working in parallel, such as a long landing page, a full page recreation, or many screens of an app at once, or when the user asks for subagents, a team or parallel agents on the canvas.
argument-hint: "[what to build] [how many agents]"
allowed-tools: Read, Glob, Grep, Agent, mcp__wirepane, mcp__plugin_wirepane_wirepane
---

Build this on the Wirepane canvas with a team of agents working in parallel: $ARGUMENTS

You are the **Lead**. You set up the canvas so the agents can't collide, brief them, launch them all at once, and check the result. Measured on a 1440 × 4032 landing page: six section agents finished in 2 m 40 s against 10 m 25 s of work done one at a time, with no conflicts between agents.

All agents share this session's Wirepane connection. Wirepane tells them apart by the `as` name on each call: each gets its own outlines, cursor color and undo history.

## 1. Set up (you)

1. Ask the user to turn on **Work together** in Wirepane's agent menu (older apps call it **Multi-agent mode**) if `get_basic_info` doesn't show `multiAgent`. It tells every agent to name itself and stay in its own area. Carry on either way; the briefs below say the same.
2. Pass `as: "Lead"` on all your own calls, and show progress with `set_task` ("Landing page", stage working, then reviewing).
3. Check `assignments` in `get_basic_info`. If one is `yours`, the user reserved that artboard for this whole session, every agent included: keep all the work inside it, or ask the user to clear it under **Manage** before you split work across screens.
4. Split the work so no two agents touch the same node:
   - **One long page:** `create_artboard` (height fixed to the planned total, or `"fit"`), `set_theme`, then one `write_markup` with an empty frame per section, each with a fixed `id` and `height`. One agent per section frame.
   - **Several screens:** `create_artboard` for each screen, then one `set_theme` with all of them in `artboardIds`. One agent per artboard.
   - **Blocks every area uses** (a button, a card, a nav): make them `<component>`s on a "Components" artboard first and give each agent their names, so the areas match and one edit fixes them all.
5. 3 to 6 agents. More agents mean more briefs to write and more seams to check.

## 2. Brief each agent

Every brief is self-contained (the agent starts with none of this conversation) and has exactly these parts:

1. **Name:** "Your `as` name is `Hero`. Pass it on every Wirepane call."
2. **Area:** the frame or artboard id it owns, and its size. "Write only inside `sec_hero`. Don't edit, move or delete anything outside it, or any layer marked `data-locked` inside it."
3. **Content:** what to build there, with the real copy, data and any reference crop or measured positions for that area only.
4. **Theme:** the tokens you set, for reference. "Don't call `set_theme` or `focus_view`."
5. **Workflow:** "Call `get_components` in full once, build with `write_markup` into your area, one `get_screenshot` of your area, at most two fix rounds with targeted edits, then `finish_working`. Reply in two sentences: what you built and anything left undone."

## 3. Launch them together

Send every Agent call in **one message** so they run in parallel. Use the `wirepane:designer` agent type when it's available; otherwise a general-purpose agent with the brief.

## 4. Assemble (you)

When all have reported: `get_screenshot` of the whole artboard (or each screen), fix the seams between areas (spacing between sections, a heading style that differs), `focus_view`, `finish_working`. Reply with what each agent built and what you fixed.

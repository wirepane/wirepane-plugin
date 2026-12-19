---
name: design
description: Use when the user asks to design, mock up, sketch or wireframe a new UI screen, landing page, dashboard or set of screens in Wirepane, or wants to see a screen before it gets built.
argument-hint: "[what to design]"
allowed-tools: Read, Glob, Grep, mcp__wirepane, mcp__plugin_wirepane_wirepane
---

Design this on the Wirepane canvas: $ARGUMENTS

The Wirepane MCP server's own instructions cover the canvas workflow and the markup. Follow them, and load the `wirepane:best-practices` skill before your first write. This skill adds what you know from working inside the user's project.

Hand off to a more specific skill when the request is one of these:

| The request | Use |
|---|---|
| Match a URL, screenshot or mockup closely | `wirepane:recreate` |
| Several screens linked into a clickable prototype | `wirepane:flow` |
| Architecture, data flow or other boxes-and-arrows diagram | `wirepane:diagram` |
| A long page or many screens that could be built in parallel | `wirepane:team` |
| A page that already exists in this codebase | `wirepane:redesign` |

## Before you draw

- If no Wirepane tools are available, or a call fails with a connection message, follow the `wirepane:setup` skill.
- If `get_basic_info` lists `sent`, the user handed you layers with Send to agent: read them with `get_sent_selection` and work on those.
- If the working folder is a product codebase, ground the design in it with a few quick reads, not a full audit:
  - Brand: colors, fonts and corner radius from the Tailwind config, CSS variables or theme files. Put them in `set_theme`, light in `tokens` and dark in `darkTokens` (the `wirepane:theme` skill has the mapping).
  - Product: real nav items, entity and field names, and believable data from types, fixtures or seed files. Use them as the copy.
  - Pictures the project already has (a logo, product shots): `upload_image` with their absolute paths.
  - If the folder isn't an app, skip this.
- A vague brief is fine. Pick sensible defaults and state them in your reply instead of asking a round of questions.

## While you design

- One artboard per screen, with a preset that fits: mobile for apps, desktop for web, `height: "fit"` for scrolling pages.
- Every mobile screen starts with `<statusbar />` as the artboard's first child. This is mandatory. It draws the iOS status bar (9:41, signal, wifi, battery) by default; use `variant="android"` for Android and `ink="light"` over a dark header or photo. Never build a status bar from text and icons.
- When the user asks for options, make each one its own artboard, side by side, named like "Settings: option A, denser table". Each option should differ in one clear idea (density, layout, emphasis), not in small details. Run `tidy_artboards` when there are several.
- If this conversation is long or mostly about code, consider handing the canvas work to the `wirepane:designer` subagent with a full brief, so screenshots and markup stay out of the main context.

## When you're done

Call `focus_view` on the artboard, then `finish_working`. Reply in one or two sentences naming the artboards you made, and mention that `/wirepane:implement` can build the design in this codebase.

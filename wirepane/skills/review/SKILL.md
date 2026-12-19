---
name: review
description: Use when the user asks for feedback, a critique, a design review or a polish pass on a Wirepane artboard or the selected layers, or asks what's wrong with a screen, whether it's ready to build, or to "clean this up".
argument-hint: "[artboard name, or blank for the selection] [fix]"
allowed-tools: mcp__wirepane, mcp__plugin_wirepane_wirepane
---

Review this Wirepane design: $ARGUMENTS

Report first. Change the canvas only when the arguments include "fix" or the user asks you to after the report.

## 1. Find and read it

1. `get_basic_info`. Target: the sent layers (`get_sent_selection`) if any, else the selection (`get_selection`), else the artboard the user named. Ask only when several match and nothing is selected.
2. `get_tree` for structure and copy, `get_screenshot` for the look, `get_layout` (`textOnly: true`) for alignment and spacing numbers. Screenshot a dense area with `region` and `scale: 2` to judge small text.
3. `get_theme` gives the exact colors for contrast checks: `resolved` is the mode on show, `theme.dark` the dark palette. If there is one, check both modes.

## 2. Check

| Area | What to look for |
|---|---|
| Hierarchy | One clear focal point per section; the primary action is obvious; heading sizes step down consistently |
| Spacing | Gaps and padding on one scale (4/8/12/16/24/32/48); equal siblings get equal gaps; nothing cramped against an edge |
| Alignment | Left edges line up across sections (compare x in `get_layout`); rows share a baseline; columns align across rows |
| Contrast | Body text at least 4.5:1 against its background, large text and icons 3:1. Muted text on tinted fills is the usual failure |
| Copy | Real, specific copy; no lorem ipsum or "Feature 1"; labels and buttons say what happens ("Create invoice", not "Submit") |
| Components | Real components, not look-alikes: tables, charts, badges, inputs; no lettered placeholder icons |
| States | Empty, loading, error and success states where the screen needs them; disabled and destructive actions look the part |
| Touch and size | On mobile artboards, tap targets at least 44 px and body text at least 14 px |
| Mobile chrome | Every mobile artboard starts with a `<statusbar />` (missing or hand-built from text and icons is a must-fix); it stays readable on the header behind it (`ink="light"` on dark); bottom buttons and tab bars sit at the bottom, not mid-screen |
| Consistency | Same theme across related artboards (`themeFrom` in `get_basic_info` marks a shared one); the same element looks the same everywhere; a fixed hex where a theme token belongs (`find_nodes` with `color`) |
| Prototype | `flows` in `get_basic_info`: dead ends, unreachable screens, a `navigateNote` about deleted targets |
| Images | Empty image slots still waiting for the user's pictures |

## 3. Report

Lead with a one-line verdict: ready to build, or not yet and why. Then findings, most important first, each with:
- what's wrong and where (the layer's name or text, not a raw id),
- why it matters,
- the fix, specific enough to apply ("raise the gap between the KPI cards from 8 to 16").

Keep it to the findings that matter, at most about ten. Say what works well in one line.

## 4. Fix (only when asked)

Apply the fixes as targeted edits (one `update_node` with `updates`, or `replace_node` for a section that needs restructuring), screenshot once to confirm, then `focus_view` and `finish_working`. Skip layers marked `data-locked`: the user locked them, and the lock doesn't stop tool calls. List the fixes you left for them to unlock and apply. If you didn't fix anything, still call `finish_working` so the canvas isn't left showing you as working.

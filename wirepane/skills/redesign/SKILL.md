---
name: redesign
description: Use when the user wants to rework, restyle, modernize or explore alternatives for a page or component that already exists in this codebase, with the options laid out on the Wirepane canvas.
argument-hint: "[route, page or component] [what to change]"
allowed-tools: Read, Glob, Grep, mcp__wirepane, mcp__plugin_wirepane_wirepane
---

Redesign this existing screen on the Wirepane canvas: $ARGUMENTS

The Wirepane MCP server's own instructions cover the canvas workflow and the markup. Follow them, and load the `wirepane:best-practices` skill before your first write. If no Wirepane tools are available, or a call fails with a connection message, follow the `wirepane:setup` skill and stop.

1. **Read the screen in code.** Find the route or page file, the components it renders, its styles and design tokens, and its real copy. If the app is running locally and you can take a screenshot of the page, use that as the reference too.
2. **Rebuild it as it is.** If the canvas already has a version of this screen, leave it untouched, along with any layer the user locked (`data-locked`), and work beside it. Make an artboard named "<Screen>: current" that matches the shipped screen: the same theme (`set_theme` from the project's tokens, light and dark), layout, copy and states. Check it with `get_screenshot` against the reference before going on. The `wirepane:theme` skill maps the project's tokens; the `wirepane:recreate` skill's measuring method helps when the match has to be close.
3. **Design the options.** Create them with `duplicate_node` on the current artboard (then rename and edit), so each option starts from the real screen. Make one to three, to the right, named "<Screen>: option A, <idea>". Follow the user's direction if they gave one. Otherwise aim for clear wins: stronger hierarchy, better density, clearer primary action, and the empty, loading and error states the current screen lacks.
4. **Hand back.** Call `focus_view` on the options, then `finish_working`. Reply with one line per option saying what it changes and why, and offer `/wirepane:implement` for the one the user picks.

Don't edit the codebase in this skill. The canvas is where the options live until the user picks one.

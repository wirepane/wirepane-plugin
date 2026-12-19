---
name: flow
description: Use when the user wants a multi-screen flow or clickable prototype on the Wirepane canvas, such as onboarding, sign-up, checkout, a settings area, list-to-detail navigation, or several app screens linked so they can click through them.
argument-hint: "[the flow, e.g. sign-up to first project]"
allowed-tools: Read, Glob, Grep, mcp__wirepane, mcp__plugin_wirepane_wirepane
---

Design this as a click-through flow on the Wirepane canvas: $ARGUMENTS

Follow the Wirepane server's instructions and the `wirepane:best-practices` skill. This skill adds how to build several linked screens without redoing shared parts.

## 1. Plan the screens and the links

Before any tool call, write a short table in your reply: each screen's name, its purpose, and what links out of it (button or row → target screen, and whether it's a drill-down, a tab switch or an overlay). Keep it to the screens the flow needs. If the working folder is the product's codebase, take the real routes, nav items and entity names from it.

## 2. Create every artboard first

1. `get_basic_info`, then `create_artboard` for each screen with a clear name ("Checkout: 2 Shipping"). Same preset for all.
2. One `set_theme` with every screen in `artboardIds`.
3. Mobile flows: every screen starts with its own `<statusbar />` as the first child, overlays that fill the screen included (sheets and dialogs sized smaller than the screen don't get one).
4. Shared chrome (top bar, sidebar, tab bar): make it a `<component>` (`create_component` on a finished one) with a prop for what changes, like the active item, and place an `<instance>` on each screen. One edit to the main then updates every screen. When the screens share most of their content too, build the first one completely, `duplicate_node` the artboard, rename it with `update_artboard` and replace only what differs.

Links need target ids, which is why every artboard exists before you link.

## 3. Build each screen, then link

- Build the content of each screen.
- Link the obvious paths: primary actions, nav items, list rows, back buttons.
  - `navigate="ab_…"` on a button, link, card, frame, icon, avatar, badge, image or most other tags. An exact artboard name also works.
  - `navigate="back"` for back buttons and inside overlays to close them.
  - `<list navigates="ab_1, , ab_3">`: one entry per row, empty for rows that open nothing.
  - `transition="slide"` for drill-downs, `"fade"` for tab or section switches.
  - A bare `overlay` for menus, filters, confirmation dialogs and sheets that open over the current screen. Design the overlay artboard at the dialog's own size.
- Controls that work when clicked can't take `navigate`: `input`, `textarea`, `select`, `checkbox`, `switch`, `radio`, `slider`, `tabs`, `segmented`, `toggle`, `otp`, `accordion`, `calendar`, `pagination` and `rating` (nor `connector`, `divider`, `spacer` or `statusbar`). Put the link on a button or card next to them.
- If the user asked for states, give each its own artboard: "Projects: empty", "Projects: loading", "Projects: error".

## 4. Check and hand over

1. `tidy_artboards` so the screens sit in reading order.
2. `get_basic_info`: read `flows`. Every screen except the start should be reachable. A `navigateNote` means a link points at a deleted screen: fix it.
3. `get_screenshot` of each screen once, fix what's off.
4. `focus_view` on the first screen, `finish_working`.

Reply with the screens in order, and tell the user how to try it: select the first screen and press **Shift+P** (or ▶ Play) to click through; Backspace goes back, R restarts, Esc closes an open overlay, then exits.

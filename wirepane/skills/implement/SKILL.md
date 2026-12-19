---
name: implement
description: Use when the user asks to implement, code, build or ship a Wirepane design (the selected or sent artboard or frame, or one they name) in this codebase.
argument-hint: "[artboard or frame name] [where it goes]"
allowed-tools: mcp__wirepane, mcp__plugin_wirepane_wirepane
---

Build this Wirepane design in the current codebase: $ARGUMENTS

If no Wirepane tools are available, or a call fails with a connection message, follow the `wirepane:setup` skill and stop.

## 1. Find the design

Call `get_basic_info`. If it lists `sent`, read those layers with `get_sent_selection`. Otherwise call `get_selection`; if nothing is selected, take the artboard the user named. Ask only when several artboards match and nothing is selected.

## 2. Read it

- `get_tree` on the artboard for structure, text, attributes and inline styles.
- `get_screenshot` for the look.
- `get_layout` when exact sizes and spacing matter.
- `get_code` on one section or component gives React JSX (or `format: "html"`) with the exact styles and the theme as CSS variables. Take values from it; don't paste it in as it is. `components` in its result lists each component's props and `source`, the file it came from in the codebase if one was recorded. A whole page is long, so go section by section.
- `get_theme` holds the artboard's colors (light and dark), fonts and radius. If the project has no matching tokens yet, follow the "Canvas → code" part of the `wirepane:theme` skill first.
- For a flow, `flows` in `get_basic_info` lists which screen opens which: those become routes and links.

## 3. Translate it into this project

Wirepane tags are UI SDK components. Build with the project's own components, styling approach and design tokens instead of copying canvas markup:

- `<button variant="primary">`, `<input>`, `<card>`, `<table>` and the rest map to the project's existing components. Reuse before creating.
- Use the project's existing tokens. Add new ones only for values the design introduces, and say which.
- Rebuild flow layout (`frame` rows and columns, `grow`, `gap`) with flex or grid. Use absolute positioning only where the design needs overlap (nodes with `x`/`y`).
- `icon` names are Lucide icons; use the project's icon library (for example `lucide-react`) when it has one.
- `<instance>`s are one component used several times: build or reuse one component with the same props.
- `code-svg` is a drawing made by JavaScript: port its `render` function into a component that returns the SVG.
- `image` slots become the project's image component with a placeholder or a real asset, and a note on what belongs there.
- `chart` goes to the project's chart library. If there is none, ask before adding one.
- `text` variants (display, h1–h3, body, small, label, caption) map to the project's type scale; `muted` to its secondary text color.
- `badge`, `table`, `list`, `timeline`, `meter`, `rating`, `calendar`, `pagination` map to the project's equivalents; build missing ones with the project's primitives.
- `connector` lines are diagram notation. Don't ship them in a product UI.
- `shape` is decoration: a rect or ellipse becomes a styled element (or a pseudo-element), a line or arrow an inline SVG or a border. `rotate` becomes a CSS `rotate` / `transform`.
- Layers marked `data-hidden` aren't part of the design the user sees: leave them out, or ask if one looks like a state the screen needs.
- `navigate` links between artboards become routes or links when they map to real pages.

## 4. Check it

If you can run the app, open the page and compare it with the Wirepane screenshot section by section. Fix what drifts.

## 5. Finish

Don't change the canvas while implementing. Call `finish_working`, then summarize the files you changed and anything you left as a TODO.

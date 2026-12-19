---
name: best-practices
description: Use when writing or editing anything on the Wirepane canvas with the Wirepane MCP tools (write_markup, replace_node, update_node, set_theme, create_artboard), before the first write of a session, when a get_screenshot shows something off, or when a tag or attribute is refused.
---

# Wirepane best practices

The Wirepane server's own instructions cover the base workflow (get_basic_info, get_components, theme, build, screenshot, finish). This skill adds what agents get wrong on the canvas in practice, and how to keep each session fast and cheap. For a compact tag list to plan with before `get_components` returns, see [references/markup-quickref.md](references/markup-quickref.md).

## Calls: what each costs, when to make it

| Call | When | Why |
|---|---|---|
| `get_basic_info` | First, every task | Open file, artboard ids, themes, fonts in use, selection, `sent`, `multiAgent`, and `components`: the tags this app version takes |
| `get_components` | In full once per session, before the first write. After that only with `tag` ("chart") or `section` ("componentSyntax") | The full answer is over 30k chars, the largest thing in context. A filtered lookup is cheap |
| `get_theme` | Before matching a screen that exists, or turning a theme into code | `theme` is what was set, `resolved` every color on show. Copy a theme with `set_theme`'s `copyFrom`, not by pasting `resolved`: that freezes the automatic colors |
| `search_icons` | Once, with every concept and brand the screen needs | One call with 15 queries beats 15 calls |
| `get_font_family_info` | Once, with every family you'll use | Tells you the weights each face really has |
| `write_markup` | One visual group per call (a nav, a hero, a row of cards) | The user watches it build. The default `echo="outline"` is enough to target nodes later |
| `get_tree` | Right before an edit, with `maxDepth` on big artboards | Ids and current attributes. When several agents share the design, always re-read before editing. Reading the whole canvas again: pass the last `revision` as `since`, with the same `maxDepth`, to get only the changed artboards (`delta: true`). An old revision returns everything again |
| `find_nodes` | Before a bulk edit or delete: by `text`, `type`, `attr` + `value` or `color` | Finds matches across the artboards without reading the tree. It lists 100 unless you raise `limit` (up to 1,000): if `count` is higher than the number of ids, there are more |
| `move_node` | To reorder a layer or put it in another container: `parentId`, and `index` (the end if left out) | Keeps the layer and its ids, so don't delete and rewrite it. It can't cross into or out of an `<instance>`, except its slots |
| `batch_edit` | A run of up to 12 different edits on one design (write, then move, then theme) | One round trip. It isn't all or nothing: see Editing efficiently |
| `get_screenshot` | Once after the whole screen, once after fixes | Not after every section. `region` reads one part closely; with `scale: 2` keep it under 784 px a side, or the 1568 px cap shrinks it |
| `set_task` | On work with several stages: a short `title`, and `stage` as it moves (planning, working, reviewing, waiting) | The user sees it in the agent menu. Keep the same title throughout |
| `focus_view` then `finish_working` | Last | Clears the orange outlines. Skipping it leaves the canvas looking "busy" |

If a tool named here isn't in your tool list, the user's Wirepane app is older than this plugin: use the single-edit tools (`update_node`, `write_markup`) instead, and leave out an argument the tool doesn't list.

**Other designs.** Your calls work on the design that's open. `list_files` shows the rest and `open_file` switches to one, which also switches the user's view, so do it only when the request is about that design. `create_file` starts a separate one when the user asks for it, and `rename_file` renames one.

## Reach for the component, not a look-alike

| You need | Write | Not |
|---|---|---|
| Data table | `<table columns="…" data="a \| b; c \| d">` | Frame rows with fixed widths |
| Chart, sparkline, KPI trend | `<chart type="…" values="…">` | Bordered boxes, stacked bars of frames, inline SVG |
| Code sample | One `<code lang="ts">` with the real source | Colored text rows |
| Status | `<badge color="green">Paid</badge>` | A colored frame with text |
| Sidebar or settings nav | `<list items icons active navigates>` | A column of buttons |
| Settings row | `<switch label="…" label-position="start">` | Frame + text + switch |
| Photo, product shot, illustration | `<image aspect label="what goes here">` | Gradient boxes or icon collages |
| Company or app logo | `logo:<name>` or `brand:<name>` from `search_icons` | Letters in a circle |
| Lines between boxes | `<connector from to curve dashed arrow label>` | Rotated borders |
| Status dot, decorative circle or blob, color block behind content | `<shape kind="ellipse">` / `kind="rect"`, placed with `x`/`y` | Frames with a radius and a fill, inline SVG |
| Arrow callout pointing at something, a free stroke | `<shape kind="arrow">` / `kind="line"` (`x1 y1 x2 y2` as 0–1 fractions of its box) | A connector to a dummy node, rotated borders |
| A tilted sticker, badge or collage card | `rotate="-8"` on the node | A `transform` in `style` |
| Stars, quota, steps, dates, codes, FAQ | `rating`, `meter`, `timeline`, `calendar`, `otp`, `accordion` | Hand-built versions |
| A grid | `<frame columns="3" gap="16">` | Nested rows with fixed widths |
| The same card, row or button three or more times | `<component>` + `<instance>`s (see Repeated blocks) | Pasted copies you then have to edit one by one |
| A dial, pattern or generative drawing no chart type covers | `<code-svg>` with a `render(props, size)` function | Inline SVG, dozens of shapes |

Shapes are for art. When a card, badge, divider or connector does the job, it is still the better tag. `shape` and `rotate` are new: if `get_basic_info`'s `components` doesn't list `shape`, the app is an older version, so use frames and dividers instead and don't write `rotate`.

## Theme before content

- `set_theme` right after `create_artboard`, before any markup. The whole look lives in tokens: background, foreground, primary, muted, border, surface, radius, font-sans, font-heading.
- Design both modes in that one call: light colors (and radius, fonts) in `tokens`, dark colors in `darkTokens`, and `scheme` for the one to show. The user can then flip between them.
- Several artboards of the same product: pass them all as `artboardIds`. One added later: `copyFrom` the first. Don't re-type tokens.
- A design system or the project's CSS variables go in whole through the `css` parameter (`:root { --primary: …; }`).
- Use the accent for primary actions, links, active states and one or two words of emphasis. Status colors only for status.
- Pair a distinctive `font-heading` with a clean `font-sans`. Check weights first: a display face with one weight draws every heading at that weight, so `weight="bold"` on it does nothing.
- A wireframe or low-fi sketch: skip the theme entirely. The stock grayscale is the wireframe look.

## Layout

- Flow layout (frames, `gap`, `padding`, `grow`, `columns`) by default. `x`/`y` only for overlap (art behind text, corner badges) or a reference's measured coordinates. Never `style="position:absolute"`.
- Placed nodes (`x`/`y`) don't grow their parent: give the parent a height that covers them.
- App screens: a root `<frame height="fill">` with a row for sidebar + main and `grow` on main. Scrolling web pages: `create_artboard` with `height: "fit"`.
- Mobile screens (mandatory): `<statusbar />` is the artboard's first child, above everything else, including dark headers (give it `ink="light"` there). iOS style by default, `variant="android"` for Android. Then the content in a `<frame height="fill">`.
- Pin a bottom button or tab bar on a fixed-height mobile screen with `<spacer />` just before it, inside that `height="fill"` frame.
- Full-width controls: `<segmented width="fill">` fills its card and shares the space evenly.
- One spacing scale: 4, 8, 12, 16, 24, 32, 48. Page padding 24–32 on desktop apps, 16–20 on mobile, 64–120 between marketing sections. Text columns 560–760 wide (`max-width`).
- `fill`: a palette name gives a light tint, `"<name>-solid"` the full color with white text, a hex code that exact background.
- Exact type goes in attributes: `size`, `leading`, `tracking`, `weight`, `opsz`. Not `style`.

## Repeated blocks

- Already designed one? `create_component` turns it into a main, with a `props` schema (`variant=primary|ghost; label=Save`). Starting fresh? Write the `<component>` yourself. Keep mains on their own "Components" artboard.
- Place `<instance of="Plan card" label="Pro" />`. An edit to the main reaches every instance. An edit to a layer inside an instance overrides it there only; `detach_instance` with `reset: true` clears that, and without it turns the instance into plain layers.
- Inside an instance you can only add, move or replace layers in its `<slot>`s. Keep `data-ref` and `data-touched` when you rewrite one.
- The syntax is in `get_components` with `section: "componentSyntax"`; number and color props and formulas are in `"parametricSyntax"`.

## Editing efficiently

- The same kind of change on many nodes: one `update_node` with `updates: [{nodeId, props, text}, …]`, up to 200. It's all or nothing, and one undo step. Restructuring a section: one `replace_node`, reusing ids from `get_tree`.
- Copying a row or card: `duplicate_node` (with `count` for several) returns `newId` and an `idMap` of the layers inside (`newIds` and `idMaps` with `count`), so you can retext the copies with one `update_node` and no `get_tree`.
- `batch_edit` checks every step's arguments first, then runs them in order. If one fails, the steps before it stay: read `error` and `failedIndex` (counted from 0). Once the cause is fixed, send that step and the rest, never the whole batch again. If the error says not to retry, as the Free artboard limit does, stop and tell the user. Each step is its own undo step. Pass `as` on the batch, not on its steps.
- `delete_nodes` is all or nothing: one wrong id and nothing is deleted. Its result warns about links that pointed at a deleted artboard.
- `update_node` refuses an unknown attribute or value as a whole and lists what the tag takes. Read the message and retry with one of those.
- When rewriting a node, keep `src="asset:img_…"` (the user's uploaded picture), `data-hidden`, `data-locked`, `id`, `navigate`/`navigates`, `transition`/`overlay` and `rotate`. Dropping them loses the user's work.
- Hide or lock a layer with `update_node`: `data-hidden: true` or `data-locked: true`; `null` shows or unlocks it again.
- Layers marked `data-locked` in `get_tree` are ones the user locked. Don't edit, move, delete or rewrite them unless the user asks. The lock only blocks edits on the canvas, not tool calls, so keeping to this is up to you. Put a problem you find in a locked layer in your reply instead.
- `undo` only backs out your own changes. Each `as` name has its own history, and an undo is refused when someone changed the same artboard after you.
- A call that timed out, lost its reply or says the Wirepane tab closed may still have gone through. Call `get_basic_info`, look at the artboards it lists under `recovery`, and never repeat an edit blindly.
- Pictures from the user's computer: `upload_image` with absolute `paths`, and `nodeIds` to put them straight into `<image>` slots. To use one again, don't upload it twice: put its `asset:img_…` in `src` with `update_node`, or pass it in `srcs` if the tool lists that argument.

## Checking your work

- `get_screenshot` caps images at 1568 px on the longest side. A 3,400 px tall page comes back at about 0.45×, which hides 20–40 px of drift and makes small text look bolder than it is. For detail, screenshot a child node, or a `region` of the page (`{x, y, width, height}`), with `scale: 2`. For positions, use `get_layout` with `textOnly: true` and read the numbers.
- Look for: clipped or overflowing text, rows that don't line up, uneven gaps, a weak focal point, low contrast, lettered placeholder boxes (an icon name that didn't resolve), and empty image slots.
- Fix with targeted edits, then screenshot once more. Don't rebuild a screen that's 90% right.
- When you finish, tell the user which image slots are waiting for pictures.
- The user wants files or code: `export` saves artboards or layers as PNG, JPEG or WebP (Downloads unless you pass `dir`) and returns the paths; `get_code` gives JSX or HTML.

## Known gaps and workarounds

| Gap | Workaround |
|---|---|
| `<button>` has no trailing icon ("Learn more ›") | `<frame direction="row" gap="6" align="center"><link>Learn more</link><icon name="chevron-right" size="16" /></frame>`, or put "→" in the label |
| `logo:<name>` sometimes renders the wide wordmark in a small square tile | Try `brand:<name>` (a square mark) or check the result in a screenshot |
| `<checkbox color>` can't draw a dark box with a light check | Accept the theme's checkbox, or set the theme's `primary` |
| Inline SVG art gets a "use `<icon>`" note | Fine to ignore for a one-off illustration nothing in the registry covers |
| A heading's font has one weight | Pick a family with the weights you need (`get_font_family_info`) |

## Red flags: stop and correct

- You're about to write `div`, `span`, `p`, `h1` or `img`: use Wirepane tags.
- You're stacking frames with `style="…"` to imitate a table, chart, badge or control: use the component.
- Copy like "Lorem ipsum", "Feature 1", "John Doe", "$XX": write real product copy, names, prices and dates.
- You're taking a screenshot after every section, or calling `get_components` without `tag` or `section` a second time.
- You're coloring components one by one to match a brand: put it in `set_theme`.
- You're about to change a layer marked `data-locked` that the user didn't ask you to change.
- You're about to finish without `focus_view` and `finish_working`.

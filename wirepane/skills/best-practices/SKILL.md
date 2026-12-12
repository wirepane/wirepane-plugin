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
| `get_components` | Once per session, before the first write | Over 30k chars, the largest thing in context. Never call it twice |
| `search_icons` | Once, with every concept and brand the screen needs | One call with 15 queries beats 15 calls |
| `get_font_family_info` | Once, with every family you'll use | Tells you the weights each face really has |
| `write_markup` | One visual group per call (a nav, a hero, a row of cards) | The user watches it build. The default `echo="outline"` is enough to target nodes later |
| `get_tree` | Right before an edit, with `maxDepth` on big artboards | Ids and current attributes. In multi-agent mode always re-read before editing |
| `get_screenshot` | Once after the whole screen, once after fixes | Not after every section |
| `focus_view` then `finish_working` | Last | Clears the orange outlines. Skipping it leaves the canvas looking "busy" |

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

Shapes are for art. When a card, badge, divider or connector does the job, it is still the better tag. `shape` and `rotate` are new: if `get_basic_info`'s `components` doesn't list `shape`, the app is an older version, so use frames and dividers instead and don't write `rotate`.

## Theme before content

- `set_theme` right after `create_artboard`, before any markup. The whole look lives in tokens: background, foreground, primary, muted, border, surface, radius, font-sans, font-heading.
- Next artboards of the same product: `set_theme` with `copyFrom` the first one. Don't re-type tokens.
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

## Editing efficiently

- Many tweaks in one section: one `replace_node` of the section, reusing ids from `get_tree`, instead of a dozen `update_node` calls. `update_node` changes one node per call.
- `update_node` refuses an unknown attribute or value as a whole and lists what the tag takes. Read the message and retry with one of those.
- When rewriting a node, keep `src="asset:img_…"` (the user's uploaded picture), `data-hidden`, `data-locked`, `id`, `navigate`/`navigates`, `transition`/`overlay` and `rotate`. Dropping them loses the user's work.
- Hide or lock a layer with `update_node`: `data-hidden: true` or `data-locked: true`; `null` shows or unlocks it again.
- Layers marked `data-locked` in `get_tree` are ones the user locked. Don't edit, move, delete or rewrite them unless the user asks. The lock only blocks edits on the canvas, not tool calls, so keeping to this is up to you. Put a problem you find in a locked layer in your reply instead.
- `undo` only backs out your own last change. In multi-agent mode don't use it: subagents share one undo history.

## Checking your work

- `get_screenshot` caps images at 1568 px on the longest side. A 3,400 px tall page comes back at about 0.45×, which hides 20–40 px of drift and makes small text look bolder than it is. For detail, screenshot a child node with `scale: 2`. For positions, use `get_layout` with `textOnly: true` and read the numbers.
- Look for: clipped or overflowing text, rows that don't line up, uneven gaps, a weak focal point, low contrast, lettered placeholder boxes (an icon name that didn't resolve), and empty image slots.
- Fix with targeted edits, then screenshot once more. Don't rebuild a screen that's 90% right.
- When you finish, tell the user which image slots are waiting for pictures.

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
- You're taking a screenshot after every section, or calling `get_components` a second time.
- You're coloring components one by one to match a brand: put it in `set_theme`.
- You're about to change a layer marked `data-locked` that the user didn't ask you to change.
- You're about to finish without `focus_view` and `finish_working`.

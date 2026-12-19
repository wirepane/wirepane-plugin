# Wirepane markup quick reference

A planning aid. `get_components` is the source of truth: it lists every attribute with examples and ready-made patterns. Call it in full before the first write, then look single tags up with `tag`.

## Tags

| Group | Tag | Key attributes |
|---|---|---|
| Layout | `frame` | `direction` row/column, `gap`, `padding`, `align`, `justify`, `wrap`, `columns`, `fill`, `color`, `border`, `radius`, `font`, `width`/`height` (px, fill, hug; `height="hug"` stops a row from stretching it), `grow`, `max-width`, `min-height` |
| | `card` | as frame, bordered and padded (gap 12, padding 16 by default) |
| | `divider` | `orientation` |
| | `spacer` | `size` (none: grows to push siblings apart) |
| | `statusbar` | `time` (default 9:41), `variant` ios (default)/android, `ink` auto/dark/light. Mandatory first child of every mobile artboard |
| Content | `text` | `variant` display/h1/h2/h3/body/small/label/caption, `muted`, `weight`, `size`, `leading`, `tracking`, `opsz`, `align`, `color`, `font`. Inline `<b> <i> <u> <s> <mark> <code> <br> <link> <span color weight font size>` |
| | `link` | `size`, `font`, `color` |
| | `image` | `label`, `aspect`, `src` (https or `asset:img_…`), `fit`, `position`, `radius` |
| | `icon` | `name` (Lucide, `brand:x`, `logo:x`, `logo:x-wordmark`), `size`, `color` (`brand` for official color) |
| | `code` | `lang` ts/js/json/python/bash/css/html/plain, `size`, `wrap`, `blank` |
| | `connector` | `from`, `to`, `curve`, `dashed`, `arrow`, `label`, `width`, `color` |
| | `shape` (new) | `kind` rect/ellipse/line/arrow, `fill` (or `none`), `stroke` (or `none`), `stroke-width`, `dashed`, `radius` (rect), `x1 y1 x2 y2` (line ends as 0–1 fractions of its box), `width`/`height`. Usually placed with `x`/`y` |
| | `code-svg` | JavaScript between the tags defining `render(props, size)`, which returns one `<svg>` string; `label` (alt text), `fit` contain/cover/fill, `width`/`height` (default 200×200). Details: `get_components` with `section: "codeSvgSyntax"` |
| Reuse | `component` | `name` (unique in the file), `props` (`variant=a\|b; label=Save; loading=false; turn=32 [-180..180 step 1 °]; accent=#ff521c [color]`), `computed`, `source` (path in the codebase). Lays out like a frame. Inside it: `{label}` in attributes and text, `{= width / 2 }` for formulas, `when="loading"` to show a layer for some values |
| | `instance` | `of` (the component's name or id), then its props as plain attributes. Fill a slot by writing `<slot name="…">` inside it |
| | `slot` | `name`. A container inside a component whose children belong to each instance |
| Controls | `button` | `variant` primary/secondary/ghost/destructive, `size` sm/md/lg, `icon` (before the label), `radius`, `color`, `font` |
| | `input` | `label`, `placeholder`, `value`, `type` text/email/password/search/number, `reveal`, `hint` |
| | `otp` | `length`, `value`, `split`, `label`, `hint` |
| | `textarea` | `label`, `placeholder`, `rows` |
| | `select` | `label`, `options`, `value`, `placeholder` |
| | `checkbox` / `switch` | `label`, `checked`, switch: `label-position` start/end |
| | `radio` | `label`, `options`, `value`, `direction` |
| | `slider` / `progress` | `label`, `value` 0–100, progress: `percent` |
| | `tabs` | `tabs`, `value` (children are the active tab's content) |
| | `accordion` | `items` (headings split by `\|`), `open` (children are the open section's content) |
| | `segmented` | `options`, `value`, `label`, `width` (`fill` stretches it and shares the space evenly), `grow` |
| | `toggle` | `pressed`, `icon` |
| | `calendar` | `value` (date, "a to b" range, or list), `month`, `months`, `today`, `week-start`, `unavailable` |
| | `pagination` | `pages`, `page`, `siblings`, `labels` |
| | `rating` | `value`, `max`, `size`, `icon`, `readonly` |
| | `meter` | `label`, `value`, `min`, `max`, `percent` (text inside is the reading) |
| | `avatar` | `name`, `size`, `radius` |
| Data | `badge` | `variant` default/solid/outline, `icon`, `size`, `color` |
| | `list` | `items`, `meta`, `active`, `icons`, `navigates` |
| | `table` | `columns`, `data` (cells split by `\|`, rows by `;`), `rows` |
| | `timeline` | `items`, `times`, `descriptions`, `current`, `icons`, `orientation` |
| | `chart` | `type` line/area/bar/pie/donut/scatter/bubble/radar/gauge/funnel/heatmap/waterfall, `values` (series split by `;`), `labels`, `series`, `colors`, `axes`, `grid`, `legend`, `format`, `prefix`, `suffix`, `stacked`, `horizontal`, `series-types`, `y2` (+ `y2-title`, `y2-min`, `y2-max`), `dashed` (series numbers), `highlight`, `target`, `target-label`, `center`, `center-label`, `curve`, `dots`, `show-values`, `ticks`, `decimals`, `x-title`, `y-title`, `min`, `max`, `x-min`, `x-max`, `stroke`, `height` |

## On every tag

- `id="…"`: your own id, for connectors and later edits.
- `x`, `y`, `z`: free placement from the parent's top-left edge (not its padding).
- `rotate` (new): degrees clockwise about the node's center; negative turns it the other way. It doesn't change layout.
- `scale`, `opacity`, `rotate-x`, `rotate-y`, `translate-z`, `origin`, `perspective`, `preserve-3d`, `backface`: transforms and 3D, from app 0.5.0.
- `style="…"`: plain CSS for what no attribute covers (gradients, shadows, solid section backgrounds, borders).
- `navigate="ab_…"` or `"back"`, `transition` fade/slide, bare `overlay`: click-through links. Refused on `input`, `textarea`, `select`, `checkbox`, `switch`, `radio`, `slider`, `tabs`, `segmented`, `toggle`, `otp`, `accordion`, `calendar`, `pagination`, `rating`, `connector`, `divider`, `spacer` and `statusbar`: put the link on a button, link, card or frame next to them.
- `data-hidden`, `data-locked`: set by the user in the layers panel (or by `update_node` with `true`/`null`). Keep both when rewriting a node, and leave locked layers alone unless asked.
- `color` on a frame or card themes everything inside it. Inside text, `<span color="accent">` uses the theme's accent.
- Tags marked (new) need a recent app: check that `get_basic_info`'s `components` lists `shape` before using them.

## Theme tokens (`set_theme`)

`background`, `foreground`, `primary`, `primary-foreground`, `muted`, `muted-foreground`, `border`, `input`, `ring`, `destructive`, `surface` (cards), `fill`, `fill-strong`, `placeholder`, `radius`, `font-sans`, `font-heading`, `font-mono`, `shadow`, and code colors `code-background`, `code-text`, `code-keyword`, `code-string`, `code-number`, `code-comment`, `code-fn`, `code-type`, `code-punct`, `code-ident`, `code-prop`. Light colors and shared styles go in `tokens`, dark colors in `darkTokens` (colors and shadow only). Plus `scheme` light/dark (the mode on show), `artboardIds` for several screens, `copyFrom`, `reset`, and `css` for pasted variables.

---
name: recreate
description: Use when the user wants an existing website, app screen, screenshot, Figma export or mockup rebuilt on the Wirepane canvas to match it closely, such as "recreate this page in Wirepane", "copy this design", "match this screenshot" or a URL to clone.
argument-hint: "[URL or image path] [which part]"
allowed-tools: Read, Glob, Grep, mcp__wirepane, mcp__plugin_wirepane_wirepane
---

Recreate this on the Wirepane canvas, matching it closely: $ARGUMENTS

Follow the Wirepane server's instructions and the `wirepane:best-practices` skill. This skill adds the measuring method. Without it, agents tune flex gaps by eye: each section lands a few px off and the error stacks, so mid-page sections end up 20–40 px low even when the downscaled screenshot looks right.

## 1. Measure the reference before drawing

Get numbers, not just a picture:

- **A URL, with a browser tool available:** open it at the target width (usually 1440), take a full-page screenshot, then run this in the page to get every text run with its position and style:

  ```js
  [...document.querySelectorAll("body *")]
    .filter((el) => [...el.childNodes].some((n) => n.nodeType === 3 && n.textContent.trim()))
    .map((el) => {
      const r = el.getBoundingClientRect(), s = getComputedStyle(el);
      return `${Math.round(r.x)},${Math.round(r.y + scrollY)} ${Math.round(r.width)}x${Math.round(r.height)} ${s.fontFamily.split(",")[0]} ${s.fontSize}/${s.fontWeight} ${s.color} | ${el.textContent.trim().slice(0, 60)}`;
    })
    .join("\n");
  ```

  Also read the page height, background colors of each section, and the URLs of logos and images.
- **An image file:** Read it. Note its pixel width and scale: a 2880 px screenshot of a 1440 page is 2×. Estimate section boundaries (y where each band starts), text sizes and colors from it.
- **Fonts:** call `get_font_family_info` with the reference's families. If one is unavailable, take the closest `didYouMean` and tell the user.

Write down a section table: name, top y, height, background. It drives everything below.

## 2. Skeleton with fixed section heights

1. `create_artboard` at the reference width. Height: the reference's page height.
2. `set_theme`: the exact palette, fonts and radius. If the page shows code, set every `code-*` token to its syntax colors.
3. One `write_markup` with an empty frame per section, each with an `id` and the `height` from your table (and its background as `fill` or `style`). Fixed heights stop a mistake in one section from pushing every section below it.

## 3. Build section by section

- Fill each section frame with `write_markup` (`parentId` = that frame).
- Flow layout inside a section; `x`/`y` where you have measured positions for art, overlapping elements or anything flow can't place exactly.
- Copy: every text run, verbatim.
- Images: a public image URL goes in `src`. Picture files the user has, or that are in the project: `upload_image` with their absolute paths and the slots' `nodeIds`. Otherwise an `<image>` slot with the same aspect, size and radius, labelled with what belongs there.
- Logos: `search_icons` for every brand once; `logo:` / `brand:` names.
- Decorative art (circles, blobs, color blocks, divider strokes, hand-drawn-style arrows): `<shape>` placed at the measured `x`/`y`, with `z="-1"` when it sits behind text. Tilted stickers, badges or cards: `rotate` with the reference's angle. Leave real illustrations as `<image>` slots. Check that `get_basic_info`'s `components` lists `shape` first.
- Big variable-font headlines (above ~48 px) can come out wider than the reference because the font picks its display optical size. Set `opsz="14"` and adjust `tracking` until line breaks match.

## 4. Compare by the numbers

1. `get_layout` with `textOnly: true` on the artboard. Compare each section's first text y with your table.
2. Fix the **first** section that drifts (its padding, gap or a child's height), then measure again. Fixing a lower section first is wasted work.
3. `get_screenshot` of the whole artboard for the overall look, then child sections, or a `region` of the page, at `scale: 2` for typography: weights, line breaks, letter spacing.
4. Stop when every section is within a few px, or after three fix rounds. Report what still differs.

## 5. Finish

`focus_view` on the artboard, `finish_working`. Reply with what matches, what doesn't (fonts substituted, art left as image slots) and how close the section positions came.

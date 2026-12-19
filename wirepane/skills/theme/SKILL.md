---
name: theme
description: Use when Wirepane artboards should match this codebase's design tokens, a brand, a pasted design system or each other, such as "use our colors and fonts in Wirepane", "make these screens dark mode", or "sync the theme", or when a Wirepane theme should become CSS variables or Tailwind config in code.
argument-hint: "[artboards, or blank for all] [brand, design system or 'to code']"
allowed-tools: Read, Glob, Grep, mcp__wirepane, mcp__plugin_wirepane_wirepane
---

Bring this theme to the Wirepane canvas (or from it into code): $ARGUMENTS

A Wirepane theme is a light palette (`tokens`, which also holds radius and fonts), a dark palette (`darkTokens`) and the `scheme` on show. Every component on the artboard reads them, so one `set_theme` restyles a whole screen, and the user can flip it between light and dark. Don't color components one by one to match a brand.

## Code → canvas

1. **Find the tokens.** Look in this order and stop at the first that has them: CSS variables in global CSS (`:root`, `.dark`), the Tailwind config or `@theme` block, a shadcn `components.json` plus its CSS, a theme file (`theme.ts`, `tokens.json`), then component styles.
2. **Map them** to Wirepane token names:

   | Codebase (shadcn and similar) | Wirepane token |
   |---|---|
   | `--background`, `--foreground` | `background`, `foreground` |
   | `--primary`, `--primary-foreground` | `primary`, `primary-foreground` |
   | `--muted`, `--muted-foreground` | `muted`, `muted-foreground` |
   | `--border`, `--input`, `--ring`, `--destructive` | same names |
   | `--card` | `surface` |
   | `--accent`, `--secondary` | `fill` (panels) |
   | `--radius` | `radius` |
   | body / heading / mono font | `font-sans`, `font-heading`, `font-mono` |

   Write each value as a CSS color. shadcn's bare `222 47% 11%` becomes `hsl(222 47% 11%)`; `oklch(…)` and hex pass as they are. Resolve `var(--x)` references to their values.
3. **Check the fonts** with `get_font_family_info`; for one that isn't available, use the closest suggestion and say so.
4. **Apply.** `set_theme` on one artboard with `tokens` (or paste a whole `:root { … }` block into `css`: names like `--primary` are recognized, but rename `--card` to `--surface` and drop variables with no Wirepane token). Do both modes in the same call: `:root` values in `tokens`, `.dark` values in `darkTokens` (a `.dark { … }` rule inside `css` fills them too), and `scheme` for the one to show. If the project has only one mode, design the other to match the brand, unless the user wants just one. Theme several screens at once with `artboardIds`.
   - Switch modes later with `scheme` alone. Change one dark color with `darkTokens: {"surface": "#162036"}`; `null` for a key gives it back to the automatic color.
   - Set the main palette yourself. In app 0.7.0 and later, a new theme generates the colors you leave out from `primary`; an older app, or a theme made before 0.7.0 (no `auto: true` in `get_theme`), uses the stock gray ones. `reset: true` with your tokens starts a fresh theme, but only when the user wants a new palette.
   - Read `contrastNote` in the result: it lists text that reads badly in the mode on show.
5. **Optional style guide.** If the user asks, add an artboard "Theme" showing swatches (cards with `fill` and the token name), the type scale (display to caption), and the components in each state (primary, secondary, ghost and destructive buttons; an input with a value and with a hint; a badge per status color).
6. `get_screenshot` one themed screen to confirm, in each mode you set (flip with `scheme`, then flip back), then `focus_view` and `finish_working`.

## A brand or design system given in chat

Same steps from step 2: map what the user gave, fill the gaps with values that fit (a muted foreground about 55% between foreground and background, a border a step darker than the background), and name the values you chose.

## Canvas → code

1. `get_theme` on the artboard: `theme.tokens` and `theme.dark` are the colors that were set, `resolved` is every color in the mode on show, automatic ones included, and `css` is the theme as CSS variables. `themeFrom` means it's the same theme as that artboard.
2. Write them in the project's own format: CSS variables under `:root` (light) and `.dark` (dark), the Tailwind theme, or the existing token file. Keep the project's existing names; add a new token only for a value the design introduces.
3. Load the fonts the way the project already loads fonts (`next/font`, a `<link>`, `@font-face`).
4. Don't edit the canvas. Call `finish_working` and list the files you changed.

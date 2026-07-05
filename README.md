# EnsinoLibre design system

This repo holds EnsinoLibre's design tokens: color palette, typography, spacing, and a small set of shared UI primitives. Other repos in the org (`core`, `blocks`, `docs`, `website`) consume this package so the product looks and feels the same everywhere, instead of each repo picking its own colors and spacing.

## Color palette

Use the semantic variable in product code. Reach for a specific step in the raw scale (like `--color-teal-700`) only when you need something a semantic alias doesn't cover, such as a hover state or a background tint.

| Color | Token variable | Hex | When to use it |
| --- | --- | --- | --- |
| Teal 900 | `--color-teal-900` | `#123f34` | Darkest teal, high-contrast text on light backgrounds |
| Teal 700 | `--color-teal-700` | `#17564a` | Primary button hover/active state |
| Teal 500 (primary) | `--color-teal-500` / `--color-primary` | `#1f6f5c` | Primary buttons, links, active states |
| Teal 400 | `--color-teal-400` | `#3d8b78` | Secondary emphasis, icons |
| Teal 300 | `--color-teal-300` | `#7bb6a6` | Borders, subtle accents on dark surfaces |
| Teal 100 | `--color-teal-100` | `#cfe3db` | Badge backgrounds, light tints |
| Teal 100 tint | `--color-teal-100-tint` | `#dbeae4` | Alternate light tint, focus rings |
| Logo green 1 | `--color-logo-green-1` | `#4bb298` | Decorative, logo only |
| Logo green 2 | `--color-logo-green-2` | `#2f8a73` | Decorative, logo only |
| Terracotta 900 | `--color-terracotta-900` | `#4a1e0f` | Darkest terracotta text |
| Terracotta 700 | `--color-terracotta-700` | `#7c3a22` | Secondary button hover/active |
| Terracotta 500 (secondary) | `--color-terracotta-500` / `--color-secondary` | `#9e4a2c` | Secondary buttons, secondary emphasis |
| Terracotta 400 | `--color-terracotta-400` | `#bd5f3c` | Secondary accents |
| Terracotta 300 | `--color-terracotta-300` | `#d98a68` | Subtle borders/highlights |
| Terracotta 100 | `--color-terracotta-100` | `#f3e0d7` | Badge backgrounds, light tints |
| Gold 900 | `--color-gold-900` | `#33260a` | Darkest gold text |
| Gold 700 | `--color-gold-700` | `#7a5310` | Accent hover/active |
| Gold 500 (accent) | `--color-gold-500` / `--color-accent` | `#a2701e` | Highlights, callouts, small accents |
| Gold 400 | `--color-gold-400` | `#d9a548` | Lighter accent, icons |
| Gold 100 | `--color-gold-100` | `#f6e9cf` | Badge backgrounds, light tints |
| Surface (light) | `--color-surface` | `#fffdf7` | Page background, light mode |
| Surface muted (light) | `--color-surface-muted` | `#f4f1e8` | Alternate section background |
| Surface raised (light) | `--color-surface-raised` | `#eae5d9` | Cards, panels |
| Border (light) | `--color-border` | `#e2ddd0` | Default borders/dividers |
| Border strong (light) | `--color-border-strong` | `#cfcabd` | Input borders, stronger dividers |
| Text (light) | `--color-text` | `#22221e` | Primary text |
| Text muted (light) | `--color-text-muted` | `#8a8578` | Secondary/muted text |
| Danger fg (light) | `--color-danger-fg` | `#7a1f1f` | Error text/icons |
| Danger bg (light) | `--color-danger-bg` | `#f8dede` | Error background |

Dark mode swaps in warm-neutral-on-dark surfaces (`#06120d` through `#34433b`), text colors `#eef2ec` (primary) and `#9fb2a8` (muted), a primary-on-dark accent of `#4bb298`, and danger colors `#2a1215` / `#5c2b2e` background with `#ff8a80` foreground. See `tokens/tokens.css` for the full set and `tokens/tokens.json` for a structured version.

## Typography

- **Display / headings**: Newsreader, a serif typeface, for anything that should feel like a heading or a title.
- **Body text**: Atkinson Hyperlegible. We picked this deliberately, not by default. It was designed for readers with low vision and reading differences, and it stays clear at small sizes and on screen glare, which matters a lot given how many kids and teachers with different reading needs use this product.
- **Code**: IBM Plex Mono, for anything code-like: config, technical docs, monospaced data.

All three are open-license fonts (Newsreader and Atkinson Hyperlegible are SIL OFL, IBM Plex Mono is OFL), so you're free to self-host them or load them from a service like Google Fonts. This package doesn't ship a `fonts.css` with a hardcoded source, that choice is left to the consuming app, but the font-family values in `tokens.css` assume one of these is loaded.

## Spacing, radius, and elevation

Spacing uses a 4px-based scale:

| Token | Value |
| --- | --- |
| `--space-1` | 4px |
| `--space-2` | 8px |
| `--space-3` | 12px |
| `--space-4` | 16px |
| `--space-5` | 24px |
| `--space-6` | 32px |
| `--space-7` | 48px |
| `--space-8` | 64px |
| `--space-9` | 96px |

Radius:

| Token | Value | Use |
| --- | --- | --- |
| `--radius-sm` | 4px | Inputs, small controls |
| `--radius-md` | 8px | Buttons |
| `--radius-lg` | 16px | Cards, panels |
| `--radius-full` | 9999px | Pills, badges, avatars |

Elevation (`--shadow-sm`, `--shadow-md`, `--shadow-lg`) uses soft, low-opacity black shadows in light mode and slightly stronger ones in dark mode, since shadows read differently against a dark background. Use `sm` for subtle lift (inputs, small cards), `md` for hover states and popovers, `lg` for modals and anything that should feel like it's floating above the page.

## Iconography

We prefer clear, simple line icons over filled or heavily detailed ones, since they read well at small sizes and stay legible for younger students. No icon set is bundled in this repo yet. That's an open area if you'd like to contribute: a small, consistent line-icon set that matches this palette would be genuinely useful.

## How to consume this package

Install it:

```bash
npm install @ensinolibre/design-system
```

Import the CSS tokens directly:

```js
import '@ensinolibre/design-system/tokens/tokens.css';
```

Or read `tokens.json` if you're building tooling (a Figma plugin, a linter, a codegen script) that needs the raw values rather than CSS:

```js
const tokens = require('@ensinolibre/design-system/tokens/tokens.json');
```

See `primitives/README.md` for the plain CSS component primitives (buttons, inputs, cards, badges) built on top of these tokens.

## Logo and brand usage

Logo files live in the org's `.github` repo, under [`assets/`](https://github.com/ensinolibre/.github/tree/main/assets). A few basic rules when using them:

- Keep clear space around the mark, don't crowd it with other text or elements.
- Don't recolor it outside the approved teal (see the palette above).
- Don't stretch or distort it, scale it proportionally.
- Prefer the full wordmark over the icon alone, except at small sizes or for favicons, where the icon alone reads better.

## Get help

Questions, ideas, or stuck on something? Post in [org discussions](https://github.com/orgs/ensinolibre/discussions).

## Related repos

- [core](https://github.com/ensinolibre/core), the main application
- [blocks](https://github.com/ensinolibre/blocks), worksheet content blocks
- [docs](https://github.com/ensinolibre/docs), documentation site
- [website](https://github.com/ensinolibre/website), the public marketing site

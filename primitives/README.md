# Primitives

These are plain CSS component primitives built only on the custom properties defined in `tokens/tokens.css`. They're framework-agnostic (no React, no build step, just classes) and meant as a reference and a quick way to prototype a page. Real product UI in `core` may use a fuller component framework (React, Vue, whatever fits), but that framework should still be built on these same tokens so the look stays consistent everywhere.

## How to use

Load the tokens first, then the primitives you need:

```html
<link rel="stylesheet" href="node_modules/@ensinolibre/design-system/tokens/tokens.css" />
<link rel="stylesheet" href="node_modules/@ensinolibre/design-system/primitives/button.css" />
<link rel="stylesheet" href="node_modules/@ensinolibre/design-system/primitives/card.css" />
```

Then use the classes directly in HTML:

```html
<button class="el-button">Save worksheet</button>
<button class="el-button el-button--secondary">Cancel</button>

<div class="el-card">
  <h3 class="el-card__title">Fractions worksheet</h3>
  <p class="el-card__body">Grade 4, printable, 2 pages.</p>
  <div class="el-card__footer">
    <span class="el-badge">Draft</span>
    <button class="el-button el-button--small">Edit</button>
  </div>
</div>

<label class="el-label" for="title">Title</label>
<input class="el-input" id="title" type="text" placeholder="Worksheet title" />
```

Files: `button.css`, `input.css`, `card.css`, `badge.css`.

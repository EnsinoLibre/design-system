# Contributing to the design system

This package is consumed by every other repo in the org, so a small change here (a color, a spacing value, a shadow) can ripple out to `core`, `blocks`, `docs`, and `website` all at once. That's not a reason to avoid changes, just a reason to be a little more careful about how they land.

## Proposing a token change

1. **Open an issue first**, before writing a PR. Describe what you're trying to fix or enable (a contrast problem, a missing spacing step, a new component that needs a token that doesn't exist yet). This gives other consumers a chance to weigh in before the change is built.
2. **Prefer additive changes.** Adding a new token is low-risk. Renaming or removing an existing one, or changing what an existing hex value points to, can silently break every repo that consumes this package. If you need to change an existing value, say so clearly in the issue and expect more scrutiny.
3. **Call out visual regression risk.** If your change affects an existing token (not just adds a new one), list which primitives and common UI patterns it touches, and include before/after screenshots if you can.
4. **Keep primitives in sync with tokens.** If you add or change a token that a primitive in `primitives/` should use, update the primitive in the same PR rather than leaving it hardcoded.

## Baseline

This repo follows the org-wide [CONTRIBUTING guide](https://github.com/ensinolibre/.github/blob/main/CONTRIBUTING.md) for everything not covered above (code of conduct, PR process, commit conventions). Read that first if you're new to the org.

# Dark Mode Parity Check

Verify dark mode implementation matches the light mode design and uses correct tokens.

## What to check

### Token coverage

Read `DESIGN.md` first to confirm the token system in use. Every colour token used in the component must have a dark mode value defined there or in the CSS custom properties. Flag any token that has no dark mode equivalent.

### Surface by surface

Check each surface type:

- Primary background (--surface-primary)
- Card/elevated surfaces (--surface-secondary)
- Text colours (--content-primary, --content-secondary, --content-tertiary)
- Border colours (--border-primary, --border-secondary)
- Interactive states: default, hover, focus, active, disabled
- Status colours: error, success, warning, info — in both light and dark

### Common failures to catch

- Hardcoded colours that don't invert in dark mode
- Images or icons with hardcoded backgrounds
- Focus indicators that disappear against dark surfaces
- Text that meets contrast in light but not dark (or vice versa)
- Shadows — usually need to be reduced or removed in dark mode, not just inverted

### Check prefers-color-scheme

Confirm the dark mode implementation responds to `@media (prefers-color-scheme: dark)` or a `.dark` class — whichever the project uses. Not both unless intentional.

## Output format

```
Dark Mode Parity Report
=======================
Implementation method: [prefers-color-scheme / .dark class]

PASS ✅
- [token/element] — correctly themed in dark mode

FAIL ❌
- [token/element] — [specific issue, e.g. "hardcoded #FFFFFF doesn't invert"]

MISSING ⚠️
- [token] — no dark mode value defined

Contrast checks needed:
- [token pair] in dark mode — verify manually against DESIGN.md token values

Summary: [N] pass, [N] fail, [N] missing tokens
```

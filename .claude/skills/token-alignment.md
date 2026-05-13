# Token Alignment Check

Audit the current implementation for design token compliance.

## Before running

Read `DESIGN.md` first — it defines the token system for this project (DaisyUI, shadcn, or CSS Modules). Use it as the reference for what correct values look like.

## What to check

Scan all CSS, TSX, and TS files in the current component or feature directory.

Report in a table with columns: File | Line | Issue | Raw Value Found | Correct Token

### Hardcoded values to flag

- Any hex colour value not assigned to a CSS custom property defined in DESIGN.md
- Any pixel spacing value not referencing a spacing token defined in DESIGN.md
- Any font-size, line-height, font-weight value not referencing a typography token in DESIGN.md
- Any border-radius value not referencing a token in DESIGN.md
- Any inline style={{ color: ... }}, style={{ fontSize: ... }} etc. on a component

### What correct looks like

- CSS: `var(--color-tertiary)` or a semantic class
- Tailwind: a class mapped to a token defined in DESIGN.md or DaisyUI semantic class
- Not: `#3B82F6`, `16px`, `1.5rem` hardcoded in component files

## Output format

```
Token Alignment Report
======================
Files scanned: [N]
Issues found: [N]

| File | Line | Issue | Found | Fix |
|------|------|-------|-------|-----|
| ... | ... | Hardcoded colour | #3B82F6 | var(--color-tertiary) |

Summary: [Pass / Fail with count]
```

If no issues found: "✅ All values reference tokens correctly."

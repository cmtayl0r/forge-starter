# Accessibility Audit — WCAG 2.2 AA

Audit the current component or page for WCAG 2.2 AA compliance.

## Before running

Read `DESIGN.md` — it defines the accessibility contract for this project (platform, WCAG level, specific requirements). Use it as the baseline for this audit.

## Checks to run

### Automated (check in code)

- Every `<button>` and `<a>` has a text label or aria-label
- Every `<img>` has a meaningful alt attribute (not empty unless decorative)
- Every form `<input>` has an associated `<label>` via htmlFor or aria-labelledby
- No positive tabIndex values
- All interactive elements are focusable (not tabIndex="-1" unless managed)
- Focus indicators present — check for focus-visible styles, no outline: none without replacement
- Minimum touch target 44px height and width on all interactive elements
- No colour-only state communication — always paired with icon, text, or pattern

### Contrast (verify against DESIGN.md token values)

- Normal text: 4.5:1 minimum
- Large text (18px+ regular or 14px+ bold): 3:1 minimum
- UI components and focus indicators: 3:1 minimum against adjacent colours

### Keyboard navigation

- Tab order is logical — follows visual reading order
- All interactive elements reachable by keyboard
- No keyboard traps — user can always Tab out of any element
- Modals and popups: focus trapped inside while open, focus returned to trigger on close

### Screen reader

- Headings form a logical hierarchy (h1 → h2 → h3, no skipped levels)
- Dynamic content changes announced via aria-live or role="status"
- Icons: decorative icons have aria-hidden="true", functional icons have aria-label

### Motion

- Any animation or transition respects `prefers-reduced-motion: reduce`

## Output format

```
Accessibility Audit — WCAG 2.2 AA
===================================
Component/Page: [name]

PASS ✅
- [criterion] — [how it's met]

FAIL ❌
- [criterion] — [specific issue] — Fix: [specific fix]

NEEDS MANUAL TESTING ⚠️
- Colour contrast — verify [specific token pair] meets 4.5:1
- Screen reader experience — test with VoiceOver manually

Summary: [N] pass, [N] fail, [N] needs manual testing
```

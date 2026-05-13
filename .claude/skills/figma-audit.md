# Skill: figma-audit

Audit a Figma file or selection for layer naming quality before building starts. Catches naming problems that produce bad component names, confusing code, and wasted iteration.

## When to invoke

- "Figma audit"
- /figma-audit
- Before any `/build` or `/explore` session that uses Figma MCP
- When starting a new feature that has Figma designs

## What to do

1. Call `get_metadata` on the target frame or page to get the full node tree
2. Evaluate every layer name against the rules below
3. Report issues with the exact layer path and a suggested rename
4. Do not start building until critical issues are resolved

## Naming rules

### ❌ Always flag (critical — will produce bad code)

- Generic Figma defaults: `Frame`, `Frame 1`, `Frame 47`, `Group`, `Group 3`, `Rectangle`, `Ellipse`, `Vector`, `Path`, `Union`
- Numbered duplicates: `Button`, `Button 2`, `Button 3` — should be `ButtonPrimary`, `ButtonSecondary`
- Unnamed or emoji-only names: `✨`, `🔴`, `temp`
- Names with special characters that break code: spaces in component names (use PascalCase), slashes only acceptable for Figma variant notation `Size/Large`

### ⚠️ Flag for review (will produce confusing code)

- Overly generic: `Container`, `Wrapper`, `Box`, `Inner`, `Outer`, `Left`, `Right`, `Top`, `Bottom` — what does it contain? Name for purpose, not position
- Inconsistent casing: mixing `cardTitle`, `Card-Title`, `card_title` in the same file
- Abbreviations that aren't obvious: `CTA`, `Nav`, `Btn` are fine — `Hdg`, `Lft`, `Cntnt` are not

### ✅ What good looks like

- **Components:** PascalCase, describes purpose — `CardProduct`, `ButtonPrimary`, `InputSearch`, `NavBottom`
- **Frames/screens:** PascalCase or kebab-case, describes the screen — `HomeScreen`, `ProductDetail`, `onboarding-step-1`
- **Layers inside components:** camelCase, describes role — `cardImage`, `cardTitle`, `priceTag`, `actionButton`
- **Icons:** descriptive of what they depict — `IconSearch`, `IconUser`, `IconChevronDown`
- **Variants:** Figma slash notation — `Size/Small`, `State/Hover`, `Theme/Dark`

## Output format

```
Figma Layer Audit — [frame/page name]
======================================

❌ Critical (fix before building)
  Layer: Frame 47 → Suggested: ProductCard
  Layer: Group 3  → Suggested: PriceSection
  Layer: Rectangle → Suggested: CardBackground (or mark as decorative)

⚠️  Review
  Layer: Container → Suggested: SearchResultsList (be specific about purpose)
  Layer: Left      → Suggested: MediaColumn

✅ Looks good
  - ButtonPrimary, ButtonSecondary
  - HomeScreen, ProductDetail
  - cardTitle, cardImage

Summary: [N] critical, [N] review, [N] clean
Recommendation: [Fix criticals before building | Good to proceed]
```

## Notes

- Decorative layers (backgrounds, dividers, purely visual shapes) can stay generic IF they have no interactive or semantic role — flag them but don't require a rename
- Auto layout frames used purely for spacing can stay as `Frame` if they have no semantic meaning
- The goal is: every layer that maps to a React component or SwiftUI View should have a meaningful name

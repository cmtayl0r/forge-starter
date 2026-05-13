# Skill: prototyping

Build a self-contained prototype using the project's design tokens.

## When to invoke

- Invoked by `explore` after direction is chosen
- "Prototype [feature]"
- "Build a quick prototype of [idea]"

## Web prototypes

Self-contained HTML file — no build step, no bundler, no npm.

Rules:

- One file: HTML + inline `<style>` + inline `<script>`
- CSS custom properties from DESIGN.md — never hardcoded values
- Real interaction states: hover, focus, active, disabled, error, empty
- Mobile-first responsive — test at 375px and 768px
- WCAG 2.2 AA: semantic HTML, keyboard navigable, visible focus indicators
- prefers-reduced-motion respected
- prefers-color-scheme dark supported if project uses dark mode

Save to: `prototypes/explorations/{feature}/round-{n}/{direction}.html`

## Mobile prototypes (SwiftUI)

SwiftUI Preview-based prototype — Xcode Previews only, no app target needed.

Rules:

- Use system colours and Dynamic Type fonts
- .accessibilityLabel() on interactive elements
- Real states: loading, empty, error, success
- NavigationStack or TabView as appropriate for the feature

Save to: `prototypes/explorations/{feature}/round-{n}/{direction}.swift`

## Quality bar

Rough is fine. The goal is testing direction and flow — not visual polish.
What's NOT acceptable: prototypes that don't reflect the design system, missing interaction states, no accessibility consideration.

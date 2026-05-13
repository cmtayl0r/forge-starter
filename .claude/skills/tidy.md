# Skill: tidy

Project hygiene scan. Read-only. Reports only — never silent-edits.

## When to invoke
- "Tidy" / "tidy the project" / "what's drifted"
- /tidy

## What to check
- MEMORY.md entries that don't match actual files
- design/ folders missing exploration.md or feedback.md
- prototypes/ files not referenced in MEMORY.md
- project-context/ files that look stale vs current design work
- Brief that doesn't reflect current phase
- Orphaned files not mentioned in MEMORY.md

## Output format
```
Tidy Report
===========
🔴 Broken references in MEMORY.md: [list]
🟡 Round folders missing docs: [list]
🟡 Orphan files not in MEMORY.md: [list]
🟢 Everything else looks current

To fix: [specific actions, require explicit approval before taking any]
```

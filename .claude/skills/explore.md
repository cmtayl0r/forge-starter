# Skill: explore

Full design iteration flow from a problem statement or feature request.

## When to invoke

- "Explore [problem or feature]"
- "Start exploring [feature name]"
- "Iterate on [feature]"
- A ticket ID or URL is pasted

## What this does

1. **Load context** — read MEMORY.md, brief.md, relevant data/ files
2. **Clarify the problem** — restate it in one sentence, flag any ambiguities
3. **Generate 3 directions** — each with: description, tradeoffs, accessibility consideration
4. **Recommend one** — with reasoning grounded in project context and personas
5. **Build a prototype** — invoke `prototyping` skill for the recommended direction
6. **Document** — invoke `document-exploration` to write up to design/{feature}/round-{n}/exploration.md

## Output

- Directions clearly labelled Direction A, B, C with tradeoffs
- One recommended direction with explicit reasoning
- Prototype in prototypes/explorations/{feature}/round-{n}/
- exploration.md written to design/{feature}/round-{n}/

## Notes

- If feature folder doesn't exist, create design/{feature}/round-1/ and prototypes/explorations/{feature}/round-1/
- If round folder exists, find highest round number and create round-{n+1}
- Cite source files (data/, brief.md, personas) when making design claims

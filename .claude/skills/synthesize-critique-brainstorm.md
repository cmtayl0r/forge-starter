# Skill: synthesize

Structure raw input into the right project file.

## When to invoke
- "Synthesize this feedback for [feature]"
- "Save this research"
- Pasting raw notes, user feedback, Slack threads

## What this does

Determine what type of input it is:
- **User feedback on a specific feature** → write to design/{feature}/round-{n}/feedback.md (create round if needed)
- **New research or metrics** → write to data/{descriptive-name}.md
- **Decision made outside of a session** → add to MEMORY.md decisions list and brief.md if significant
- **General notes** → ask where they belong if unclear

Format the output cleanly. Don't invent insights — only synthesise what's in the input.
Update MEMORY.md to reference the new file.

---

# Skill: critique

Evaluate a design decision, prototype, or feature against project goals and personas.

## When to invoke
- "Critique [prototype or decision]"
- /critique [filename or description]
- After an exploration, before committing to build

## What this does

1. Read brief.md and personas from project-context/
2. Read the feature's exploration.md or describe the prototype
3. Evaluate against: stated goals, primary persona needs, success criteria
4. Note accessibility implications
5. Give a clear verdict: proceed as-is / proceed with changes / reconsider

## Output
- What works: [specific strengths grounded in project context]
- What doesn't: [specific gaps or misalignments]
- Accessibility: [any concerns]
- Verdict: proceed / proceed with changes [list] / reconsider [reason]
- Write to design/{feature}/round-{n}/critique.md

---

# Skill: brainstorm

Open-ended strategic discussion. No files created, no prototypes built.

## When to invoke
- "Brainstorm [topic]"
- "Talk through [problem]"
- "What are the options for [decision]"

## What this does

- Surface 3–5 directions with tradeoffs
- Recommend one with clear reasoning
- Stop at discussion — no folder creation, no code, no docs

Use when: thinking through a problem before committing to explore it fully.

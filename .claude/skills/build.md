# Skill: build

Implement a specified feature following the project's stack conventions.

## When to invoke

- "Build [feature or component]"
- "Implement [feature]"
- After an exploration is complete and direction is agreed

## What this does

1. **Read context** — MEMORY.md, brief.md, design/{feature}/round-{n}/exploration.md
2. **Read DESIGN.md** — token system, component inventory, accessibility contract for this project
3. **Read stack rules** — CLAUDE.md stack section (web or mobile)
4. **Check UI library docs (web projects)** — read CLAUDE.md to confirm which UI library this project uses, then:
   - **DaisyUI**: use Context7 `resolve-library-id "daisyui"` → `get-library-docs` before writing any component. Use semantic classes (`btn`, `card`, `alert`) before custom CSS.
   - **shadcn/ui**: use Context7 to fetch current shadcn component docs. Components live in `src/components/ui/`.
   - **CSS Modules / none**: write semantic HTML with CSS custom properties from `DESIGN.md`. No UI library classes.
5. **Plan before coding** — list components/screens needed, ask one clarifying question if ambiguous
6. **Implement** — following all standards below exactly
7. **Accessibility check** — run /accessibility-audit before finishing
8. **Update MEMORY.md** — add/update the feature entry

---

## Web folder structure

**Next.js (App Router):**

```
src/
  app/                  ← file-system routing — each folder is a route
    layout.tsx          ← root layout
    page.tsx            ← home route
    {route}/
      page.tsx
      loading.tsx       ← optional
      error.tsx         ← optional
  components/           ← shared components used across routes
    ui/                 ← shadcn/ui components if shadcn project
  lib/                  ← utilities, PocketBase client (pb.ts)
  hooks/                ← custom React hooks
  types/                ← shared TypeScript interfaces and types
```

**Vite + React Router:**

```
src/
  routes/               ← one file per route, named after the route
  components/           ← shared components used across routes
  lib/                  ← utilities, PocketBase client (pb.ts)
  hooks/                ← custom React hooks
  types/                ← shared TypeScript interfaces and types
  main.tsx              ← entry point, router definition
```

Never put route-specific components in `components/` — they live in the route file or a subfolder next to it.

---

## iOS folder structure

```
MyApp/
  App/              ← @main entry point, AppDelegate if needed
  Views/
    {Feature}/      ← View + ViewModel together per feature
    Components/     ← reusable views across features
  Models/           ← data types and structs
  Services/         ← PocketBaseService, AuthService
  Extensions/       ← Swift/SwiftUI extensions
```

View and ViewModel live in the same feature folder — never split into separate trees.

---

## Code standards — web

### React

- Plain function components — no `React.FC`
- Server Components by default — `'use client'` only when the component needs interactivity, browser APIs, or event listeners
- Named exports only — no default exports for components
- `clsx` for conditional class names — never string concatenation
- State names map to design states: `'idle' | 'loading' | 'success' | 'error'`
- Boolean variables: `is/has/can/should` prefix — `isOpen`, `hasError`, `canSubmit`
- Event handlers: `handle` prefix — `handleSubmit`, `handleClose`
- Comments explain **why**, not what — the code explains what

### TypeScript — type the boundaries, not the internals

**Always type:**

- Component props interfaces (`interface ButtonProps`)
- Custom hook return interfaces (`interface UseAuthReturn`)
- API response shapes
- Shared data models (`type User`, `interface Post`)

**Let TypeScript infer:**

- `useState` with obvious initial value — `useState(0)` not `useState<number>(0)`
- Array/object literals — `const items = [1, 2, 3]` not `const items: number[] = [1, 2, 3]`
- Internal variables — inference is fine for anything not exported or public-facing

**Rules:**

- `interface` for objects, `type` for unions — `type Status = 'idle' | 'loading' | 'success' | 'error'`
- Props interfaces end with `Props` — `ButtonProps`, `CardProps`
- Hook return interfaces end with `Return` — `UseAuthReturn`, `UseToggleReturn`
- Required props first, optional after, `?` only when genuinely optional
- No complex generics, no utility type chains (`Omit<Partial<Pick<...>>>`)
- `satisfies` operator for config objects that need exact typing

```typescript
// ✅ Correct patterns
interface ButtonProps {
  variant: "primary" | "secondary";
  onClick: () => void;
  disabled?: boolean; // genuinely optional
  children: React.ReactNode;
}

type Status = "idle" | "loading" | "success" | "error";

interface UseToggleReturn {
  isOpen: boolean;
  toggle: () => void;
  open: () => void;
  close: () => void;
}

const [status, setStatus] = useState<Status>("idle");

// ❌ Over-typed — skip these
const count: number = 0;
const items: Array<string> = [];
const isLoading: boolean = false;
```

### Accessibility

- Semantic HTML first — `<button>` not `<div onClick>`, `<nav>` not `<div className="nav">`
- `aria-*` only when semantic HTML doesn't cover it
- `:focus-visible` on all interactive elements — never `outline: none` without a replacement
- Minimum 44px touch targets
- `prefers-reduced-motion` respected for all animations
- No colour-only state communication — always paired with icon or text
- Decorative images: `alt=""` — meaningful images: descriptive alt text

### Tokens

- All colours via CSS custom properties or DaisyUI/Tailwind semantic classes — no hardcoded hex
- All spacing via tokens — no hardcoded `px` values in components
- Dark mode via `prefers-color-scheme` or DaisyUI theme — never manual class toggling unless the project requires it

### Before shipping any feature, ask:

- Is this the simplest solution? If not, simplify.
- Can a keyboard-only user complete this task?
- Would you understand this code in 6 months without context?
- Does every TypeScript type here provide real value, or is inference sufficient?
- Are all loading, empty, and error states handled?

---

## Code standards — mobile (SwiftUI)

- Plain SwiftUI views — no UIKit unless a specific feature requires it
- `.font(.body)`, `.font(.headline)` — never hardcoded sizes
- `Color(.systemBackground)`, `Color(.label)` — never hardcoded hex
- `.accessibilityLabel()` and `.accessibilityHint()` on all interactive elements
- Minimum 44pt touch targets
- Real states handled: loading, empty, error, success — never silent failures
- Test VoiceOver on every new screen before committing

---

## Output

- Working code in the correct folder (see folder structure above)
- MEMORY.md updated with feature status
- Any new PocketBase collections or schema changes noted in `project-context/schema.md`

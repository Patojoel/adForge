# AdForge — Context

## Architecture Rules (ALWAYS)
1. Hexagonal
2. Entity Adapter + currentId
3. Hooks export Behavior
4. Loaders via getArgumentLoader
5. Context for multi-step
6. Zod everywhere
7. Snake_case → camelCase at adapter layer only

## File Structure (Quick Ref)
apps/web/src/features/<feature>/
├── models/ → Domain
├── gateway/ + infra/repo/ → Port + Adapter
├── slices/ → Entity Adapter
├── usecases/ → Triplets
└── infra/ui/
    ├── hooks/ → Behavior export
    ├── pages/ → JSX pur
    ├── components/
    ├── routes/ → loaders
    └── context/

## Key Paths
- Env: apps/api/src/config/env.schema.ts
- HTTP: apps/web/src/core/http/HttpProvider.ts
- Redux: apps/web/src/config/
- Zod: packages/shared-zod/src/
- DB: packages/db/src/schema.ts

## Conventions (Snippets)

### Hook with Behavior
export const use<Page> = () => { /* */ }
export type <Page>Behavior = ReturnType<typeof use<Page>>

### Loader
export const xxxLoader = getArgumentLoader(usecase, argResolver)

### Context for multi-step
const Ctx = createContext<Behavior | null>(null)
export const Provider = ({ children }) => (
  <Ctx.Provider value={useXxx()}>{children}</Ctx.Provider>
)

## When to use agents
- Feature scaffold → 02-frontend-feature-builder
- Violations → 01-architect-guardian
- Tests → 08-test-engineer
- Security → 07-security-reviewer
- Refactor → 06-refactoring-specialist

## Reference docs
- docs/02-ARCHITECTURE.md
- docs/09-API-REFERENCE.md
- docs/17-HOOKS-AND-LOADERS.md
- PROCESS.md

## Token optimization
1. @/path refs
2. --context <file>
3. Reference patterns doc

Last updated: 2026-05-21
---
applyTo: "frontend/**"
---

# Frontend (TypeScript) instructions

These rules apply to the React/TypeScript UI in `frontend/`, on top of the repo-wide
`.github/copilot-instructions.md`. Run all commands from the `frontend/` directory.

## Tooling — use `pnpm`

```bash
pnpm install
pnpm run lint                        # eslint .
pnpm exec tsc --noEmit               # type check
pnpm run test:run                    # vitest run
pnpm run build                       # tsc -b && vite build
```

## Conventions

- Package manager is **pnpm** — do not use npm or yarn; keep `pnpm-lock.yaml` in sync.
- TypeScript runs in **strict mode**; code must type-check (`pnpm exec tsc --noEmit`) and
  pass ESLint (`pnpm run lint`).
- Use **function components with hooks** — no class components.
- Stack: React 19 + Vite, tests with Vitest, state via Zustand, server data via TanStack
  Query. Match these existing patterns; do not introduce new state or data-fetching
  libraries without reason.
- Co-locate component tests and run them with `pnpm run test:run` before committing.

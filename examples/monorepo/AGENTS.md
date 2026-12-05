# AGENTS.md (repository root)

Monorepo for a course-scheduling app. pnpm workspaces + Turborepo.
Packages may have their own `AGENTS.md` with extra rules; read the one nearest the code you edit.

## Layout
- `apps/web/`: Next.js front end
- `services/api/`: Python API (has its own AGENTS.md)
- `packages/ui/`: shared React components
- `packages/config/`: shared ESLint/TS config. Ask before changing.
- `infra/`: deployment config. **Do not edit.**

## Commands (run from the repo root)
```sh
pnpm install
pnpm turbo run build
pnpm turbo run test --filter <package-name>   # test one package
pnpm turbo run lint
```

## Repo-wide rules
- Keep changes within one package unless the task requires more; say so if it does.
- Do not edit lockfiles by hand; use the package manager.
- Shared types live in `packages/ui/src/types`; don't duplicate them.
- Never commit secrets; local config comes from `.env` files (git-ignored, see `.env.example`).

## Done means
- Build, lint, and tests pass for every package you touched.
- PR title: `[<package>] <short summary>`.

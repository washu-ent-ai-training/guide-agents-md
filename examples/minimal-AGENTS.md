# AGENTS.md

## Commands
- Install: `npm ci`
- Dev server: `npm run dev`
- Test: `npm test` (single file: `npm test -- path/to/file.test.ts`)
- Lint and format: `npm run lint && npm run format`

## Rules
- TypeScript strict mode; no `any`.
- Do not edit files in `dist/` or `src/generated/`.
- Do not add dependencies without asking.
- Never commit `.env` or any secrets.

## Done means
- `npm test` and `npm run lint` pass.

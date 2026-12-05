# AGENTS.md

<!--
Starter template. Replace every <placeholder>, delete sections you don't need,
and keep the whole file short (aim for well under 200 lines).
Never put secrets, tokens, passwords, or internal hostnames in this file.
-->

## Project overview
<One or two sentences: what this project does and its main language/framework.>

## Setup and commands
```sh
# Install dependencies
<install command>

# Run the app / main script
<run command>

# Run all tests
<test command>

# Run a single test
<single-test command, e.g. pytest tests/test_x.py::test_y>

# Lint and format (fix what these report; don't hand-format)
<lint command>
<format command>
```

## Project structure
- `<src/>`: <application code>
- `<tests/>`: <tests mirror the src layout>
- `<docs/>`: <documentation>
- `<generated/>`: generated; do not edit by hand (regenerate with `<command>`)

## Conventions
<Only rules that linters and formatters do NOT already enforce.>
- <e.g. Use `logging`, not `print`, in library code.>
- <e.g. New public functions need a docstring and type hints.>

## Testing
- Add or update tests for any behavior you change.
- <Where new tests go and any fixtures to reuse.>

## Boundaries
- Do not edit: `<paths that are generated, vendored, or data>`
- Do not add new dependencies without asking first.
- Do not run: `<destructive or costly commands, e.g. deploy scripts>`
- Do not read, copy, or upload anything in `<sensitive data path>`.

## Security
- Never commit secrets. Configuration comes from environment variables (see `.env.example`).
- <Any project-specific security rule.>

## Definition of done
- [ ] `<test command>` passes
- [ ] `<lint command>` is clean
- [ ] Docs/README updated if behavior or usage changed
- [ ] Change is small and focused; unrelated cleanups go in a separate PR

## Commits and pull requests
- <e.g. Conventional Commits: `fix: ...`, `feat: ...`>
- <e.g. PR description explains what changed and how it was tested.>

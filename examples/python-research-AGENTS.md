# AGENTS.md

Analysis code for a longitudinal study. Python 3.12, managed with `uv`.
Results feed a paper, so reproducibility matters more than speed.

## Commands
```sh
uv sync                              # install exact locked dependencies
uv run pytest -q                     # all tests
uv run pytest tests/test_clean.py -q # one file
uv run ruff check . --fix            # lint
uv run ruff format .                 # format
uv run python -m study.pipeline --config configs/dev.yaml   # run on the synthetic sample
```

## Layout
- `src/study/`: package code (cleaning, models, figures)
- `notebooks/`: exploratory only; nothing in `src/` may import from here
- `configs/`: YAML run configs; `dev.yaml` uses `data/sample/`
- `data/sample/`: small synthetic dataset safe for tests and demos
- Real participant data lives **outside this repository** (on approved storage named in the data management plan),
  so the agent can't read it. This file is a reminder, not a safeguard.
- `outputs/`: generated figures and tables (git-ignored)

## Data boundaries
- Never ask for, open, or copy real participant data into this folder. Use `data/sample/` for development and tests.
- Use the minimum data needed for any task.
- Never write participant IDs, names, or dates of birth to logs, outputs, or test fixtures.
- Do not download external datasets without asking.

## Reproducibility rules
- Every stochastic step takes a `seed` from the config; never call RNGs without one.
- Don't change numerical results silently. If a change alters any value in
  `tests/regression/expected/`, stop and explain why instead of updating the snapshot.
- Pin new dependencies in `pyproject.toml` via `uv add`; ask before adding one.

## Conventions
- Pure functions in `src/study/`; I/O lives in `src/study/io.py`.
- Use `pandas` for tabular work and `statsmodels` for models (not new libraries).
- Type hints and a one-line docstring on public functions.

## Done means
- `uv run pytest -q` and `uv run ruff check .` pass.
- The dev pipeline runs end to end on `data/sample/`.
- If a function's behavior changed, its docstring and `docs/methods.md` are updated.

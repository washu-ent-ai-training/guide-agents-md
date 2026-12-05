# AGENTS.md (services/api)

Adds to the root AGENTS.md; only what differs for this service is listed here.
This service is Python 3.12 (FastAPI + SQLAlchemy), not Node.

## Commands (run from `services/api/`)
```sh
uv sync
uv run pytest -q
uv run ruff check . --fix && uv run ruff format .
uv run alembic upgrade head      # apply migrations to the local dev database only
```

## Rules
- Database changes need a new Alembic migration in `migrations/versions/`.
  Never edit an existing migration file.
- Endpoints go in `app/routes/`, one module per resource; business logic in `app/services/`.
- Every new endpoint needs a test in `tests/routes/` using the `client` fixture.
- Do not run commands against any database except the local dev one.

## Done means
- `uv run pytest -q` passes and the OpenAPI schema still generates (`uv run python -m app.schema`).

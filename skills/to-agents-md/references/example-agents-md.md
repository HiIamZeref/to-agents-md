# Example AGENTS.md

A complete example for a fictional backend service. Notice what it does *not* contain: no feature descriptions, no API endpoint lists, no roadmap. Every statement would still be true after 10 new features.

---

```markdown
# AGENTS.md

## Mission

This service ingests utility invoices (PDF/images), extracts structured billing
data, and exposes it to downstream carbon-accounting pipelines. Accuracy of
extracted numbers matters more than latency.

## Stack

- Python 3.12, managed with `uv`
- FastAPI + Pydantic v2 for the API layer
- PostgreSQL 16 via SQLAlchemy 2.x (async)
- LangChain only in the `extraction/` module — nowhere else

Install: `uv sync`
Run locally: `uv run fastapi dev app/main.py`

## Testing

- pytest + pytest-asyncio; fixtures live in `tests/conftest.py`
- Minimum 85% coverage on `app/domain/` (enforced in CI)
- Every bug fix ships with a regression test
- Run: `uv run pytest` — full suite must pass before any PR

## Repository layout

- `app/domain/` — pure business logic, no I/O, no framework imports
- `app/api/` — FastAPI routers, thin: validate, delegate, serialize
- `app/infra/` — DB, external clients, adapters
- `extraction/` — LLM-based extraction pipeline
- `specs/NNN-feature-name/` — one directory per feature spec

Naming: modules snake_case, Pydantic models suffixed `In`/`Out` for API DTOs.

## Workflow

- Trunk-based: short-lived branches `feat/...`, `fix/...` off `main`
- Conventional Commits (`feat:`, `fix:`, `refactor:`, ...)
- Every PR references its spec directory when one exists
- CI (GitHub Actions) runs lint (`ruff`), types (`mypy`), tests; all must pass

## Engineering principles

- LLMs decide, deterministic code executes: any value with financial or legal
  meaning (prices, totals, tax rates) shall be computed by code, never returned
  by an LLM.
- The system shall never store secrets in the repository; configuration comes
  from environment variables validated at startup.
- Every external call (HTTP, DB, LLM) shall have an explicit timeout.
- Domain logic shall be importable and testable without a running database.

## Never do

- Never force-push to `main`.
- Never edit files under `app/infra/migrations/` by hand; use Alembic.
- Never add a new dependency without stating why in the PR description.
- Never call an LLM from inside `app/domain/`.
```

---

## Why this works

- **Short** (~60 lines) — fits in any agent's context alongside the actual task.
- **Testable** — an agent (or a reviewer) can verify compliance with almost every line.
- **Stable** — nothing here changes when the team ships "invoice deduplication" or "multi-tenant support"; those get their own spec under `specs/`.
- **Anti-instructions are concrete** — "never edit migrations by hand" prevents a real, common failure mode; "never write bad code" would prevent nothing.

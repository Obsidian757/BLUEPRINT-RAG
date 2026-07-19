# GitHub Copilot instructions — NVIDIA RAG Blueprint

Reference implementation of a Retrieval Augmented Generation pipeline. Python 3.11+
backend (FastAPI + LangChain), React/TypeScript frontend, deployable via Docker Compose
or Helm. Apply these instructions to Copilot completions, chat, code review, and the
coding agent.

## Project structure

- `src/nvidia_rag/rag_server/` — RAG query/response server (FastAPI)
- `src/nvidia_rag/ingestor_server/` — document ingestion server (FastAPI)
- `src/nvidia_rag/utils/` — shared utilities
- `frontend/` — React + TypeScript UI (pnpm)
- `deploy/compose/` — Docker Compose files and env configs; `deploy/helm/` — Helm charts
- `docs/` — Sphinx docs (RST/MD); `notebooks/` — evaluation and example notebooks
- `tests/unit/` — no network calls allowed; `tests/integration/` — network calls permitted

## Build & test commands

Backend (Python, managed with `uv`):

```bash
uv sync                              # install all deps (uv.lock is committed)
uv run pytest tests/unit/            # unit tests (must not hit the network)
uv run pytest tests/integration/     # integration tests
ruff check --fix src/                # lint + autofix
ruff format src/                     # format
pre-commit run --all-files           # run all pre-commit hooks
```

Frontend (TypeScript, from `frontend/`):

```bash
pnpm install
pnpm run lint                        # ESLint
pnpm exec tsc --noEmit               # type check
pnpm run test:run                    # tests (Vitest)
```

## Code conventions

- Python is linted and formatted with **Ruff** — line length 88, double quotes, space
  indent. Config lives in `pyproject.toml`; do not fight it.
- **Type hints are required** on all function signatures.
- Imports are sorted by isort via Ruff. **Do not use in-function imports** — keep imports
  at module top level.
- **Tests mirror the source tree**: `src/nvidia_rag/rag_server/server.py` maps to
  `tests/unit/rag_server/test_server.py`. Place new tests at the mirrored path.
- Unit tests must not make network calls; put anything needing the network under
  `tests/integration/`.
- Frontend: ESLint + TypeScript strict mode. Use function components with hooks.
- Deployment env is configured through env files (`deploy/compose/nvdev.env` for
  NVIDIA-hosted NIMs, `deploy/compose/.env` for self-hosted) — these are the source of
  truth for Docker deployments; shell-only exports are lost on restart.

## Pull request & commit rules

- Target the `develop` branch, **never** `main`.
- **Every commit must be signed off (DCO)** — use `git commit -s`. Commits are also
  GPG-signed; see `CONTRIBUTING.md` for the full setup.
- Run `pre-commit run --all-files` and ensure Ruff (and unit tests) pass before submitting.
- Keep changes focused; write present-tense commit messages and reference issues where
  relevant.

## Operational tasks

For deploying, configuring, troubleshooting, or shutting down the RAG Blueprint, follow the
`rag-blueprint` skill at `skill-source/.agents/skills/rag-blueprint/SKILL.md` rather than
improvising deployment steps.

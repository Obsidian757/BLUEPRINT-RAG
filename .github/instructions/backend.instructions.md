---
applyTo: "src/**,tests/**,pyproject.toml"
---

# Backend (Python) instructions

These rules apply to the Python backend (`nvidia_rag` package) and its tests, on top of the
repo-wide `.github/copilot-instructions.md`.

## Tooling — use `uv`

```bash
uv sync                              # install deps (uv.lock is committed)
uv run pytest tests/unit/            # unit tests
uv run ruff check --fix src/         # lint + autofix
uv run ruff format src/              # format
```

## Conventions

- The Ruff config in `pyproject.toml` is authoritative — line length 88, double quotes,
  space indent. Do not hand-format around it.
- **Type hints are required** on every function signature.
- Keep imports at module top level, sorted by Ruff/isort. **Never use in-function imports.**
- **Tests mirror the source tree**: `src/nvidia_rag/rag_server/server.py` →
  `tests/unit/rag_server/test_server.py`. Add new tests at the mirrored path.
- **Unit tests must not make network calls.** Anything requiring the network belongs in
  `tests/integration/`.

## Layout

- FastAPI servers: `src/nvidia_rag/rag_server/` (query/response) and
  `src/nvidia_rag/ingestor_server/` (ingestion).
- Shared helpers: `src/nvidia_rag/utils/`.
- Prefer extending existing utilities in `src/nvidia_rag/utils/` over adding new modules.

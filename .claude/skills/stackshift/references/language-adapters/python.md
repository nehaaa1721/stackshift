# Python Adapter

## Purpose
Provide ecosystem-specific discovery, dependency, build/test, runtime, migration, and verification procedures to the central StackShift lifecycle.

## Detect
Treat an application as Python when evidence includes `.py`, `pyproject.toml`, `requirements*.txt`, `Pipfile`, Poetry files, or a Python Docker base. Detect framework by imports/configuration (FastAPI, Flask, Django, Celery, ASGI/WSGI) and entry points.

## Detect versions
- Runtime: `.python-version`, `requires-python`, CI/Docker, lock metadata, and `python --version`.
- Dependency managers: pip (`pip`, `requirements`, constraints, lock if present), Poetry (`pyproject.toml`, `poetry.lock`, Poetry version), pip-tools/uv only if detected.
- Framework: direct dependencies and lock/effective environment.
Record configured versus actual environment versions separately.

## Inspect dependencies
pip:

```bash
python -m pip --version
python -m pip check
python -m pip freeze
```

Poetry:

```bash
poetry --version
poetry check
poetry show --tree
```

Use only detected package managers. Inspect `pyproject.toml` and lockfiles before editing. Do not assume Poetry migration requires changing from pip when the project uses pip.

## Builds and tests
Use repository documented commands. Common forms:

```bash
python -m pytest
python -m ruff check .
python -m ruff format --check .
python -m mypy .
python -m pip_audit
python -m build
```

Do not run or report a tool as available until `python -m` import/command succeeds. Preserve existing test markers, async plugins, coverage configuration, and fixtures.

## Static and security checks
Use configured Ruff, Black, isort, Flake8, mypy, Pyright, Bandit, pip-audit, Safety, or package tooling. Record command and configuration. Avoid installing a new formatter/linter solely for the migration unless approved.

## Runtime
Use documented ASGI/WSGI or framework command. Derive module/app names from repository code or scripts; examples:

```bash
python -m uvicorn package.main:app --host 127.0.0.1 --port 8000
python -m flask --app package.app run
python -m django migrate --check
```

Run only if the adapter's detected framework and entry point support the command. Use isolated environment variables and database.

## Migration rules
- Python runtime: verify syntax, third-party wheels, C extensions, `distutils`, `imp`, `collections` aliases, `locale`, pickle compatibility, multiprocessing, asyncio, typing, and removed stdlib APIs using official release notes.
- Django: verify support matrix, settings, middleware, URL config, model/field APIs, migrations, admin, async behavior, and official upgrade guide.
- Flask: verify extensions, context behavior, blueprint/session/config APIs, server and dependencies against official compatibility evidence.
- FastAPI: verify Pydantic, Starlette, typing/serialization, OpenAPI, lifespan, middleware, and dependency versions against official compatibility matrices.
- pip/Poetry: change only requested build/dependency constraints; regenerate lockfiles only after approval; test in a clean virtual environment.
- Database: inspect ORM migration files and dry-run support. Never execute migration against an unknown database.

## Search scope
Search for removed stdlib modules/APIs, deprecated Pydantic v1 APIs, Django deprecations, Flask compatibility extensions, `typing_extensions`/typing behavior, distutils setup, and pinned Python constraints. Validate matches in context.

## Verification
Create/activate an isolated virtual environment when approved, run dependency resolution, `pip check`, tests, Ruff/format/mypy when configured, package build, application startup, health/API smoke tests, database migration check, dependency audit, and Docker build if configured.

## Safety
Do not install packages into a base/global environment. Prefer virtualenv/Poetry environment. Never convert pip to Poetry or Django to another framework without explicit plan approval. Do not run data-changing migrations against production or unknown databases.

## Adapter contract
This adapter supplies Python-specific detection, versions, dependencies, builds, tests, runtime checks, migration rules, and verification evidence. The central skill remains responsible for approval, lifecycle stages, stopping rules, and reports.

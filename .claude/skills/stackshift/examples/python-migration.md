# Example: Python Migration

## Invocation
```text
Use StackShift to upgrade this Python service from Python 3.10 to Python 3.13. Establish a baseline, research official compatibility, and prepare a plan before any modification.
```

## Expected discovery
StackShift should find `pyproject.toml`, `requirements*.txt`, Poetry/pip usage, Python constraints, framework, entry point, database/ORM, tests, Docker, and CI. It should not assume Django, Flask, or FastAPI merely because the project is Python.

## Example baseline commands
pip project:

```bash
python --version
python -m pip --version
python -m pip check
python -m pytest
python -m ruff check .
```

Poetry project:

```bash
poetry --version
poetry check
poetry show --tree
poetry run pytest
```

Run tools only if configured/installed and report unavailable tools as SKIPPED or BLOCKED.

## Research focus
- Python 3.13 official release and compatibility notes
- Support by Django/Flask/FastAPI and extensions
- C extensions/native wheels
- Removed stdlib modules/APIs used by repository dependencies
- Pydantic/SQLAlchemy/ORM compatibility if relevant
- Build, Docker, CI, and virtual-environment changes
- pip/Poetry and lockfile compatibility

## Example compatibility search
Search repository and dependencies for `distutils`, `imp`, `cgi`, old typing APIs, Pydantic v1 APIs, framework deprecations, and Python 3.10-specific constraints. Verify each match in context and record evidence.

## Example migration sequence
1. Add a clean Python 3.13 environment only after approval.
2. Update runtime constraints in Docker/CI/pyproject.
3. Resolve dependency compatibility with the current package manager.
4. Regenerate the lockfile if the repository uses one and approval includes it.
5. Address only compatibility findings.
6. Run tests, typing/lint/security tools where configured.
7. Run application startup and API smoke checks.
8. Compare baseline and migrated startup/dependency/test outcomes.

## Example local verification
```bash
python -m venv .venv-migration
.venv-migration/Scripts/python -m pip install -e .
.venv-migration/Scripts/python -m pytest
.venv-migration/Scripts/python -m pip check
```

On POSIX use `.venv-migration/bin/python` and repository-specific activation. Do not claim package installation succeeded if the environment setup differs.

## Example final status
Use SUCCESS WITH WARNINGS if all critical checks pass but native extension or production-only behavior remains unverified. Use BLOCKED if Python 3.13 wheels/build dependencies cannot be obtained. Use FAILED for critical startup, API, or migration test failure.

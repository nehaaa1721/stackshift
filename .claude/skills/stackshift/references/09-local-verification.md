# 9. Local Verification

## Purpose
Verify migration results in the local environment and compare them with the pre-migration baseline.

## When to load
Load after migration execution or as a verification-only stage in a preexisting migrated checkout.

## Inputs
- Baseline report
- Migration test plan
- Migrated worktree
- Local databases/services

## Procedure
1. Report exact runtime/tool and OS versions.
2. Verify dependency resolution and lockfile consistency.
3. Run clean build and all applicable unit/integration/static/lint/security checks.
4. Start the migrated application with isolated configuration.
5. Verify liveness/readiness if endpoints exist; capture startup logs without secrets.
6. Run API smoke and migration-specific tests.
7. Verify database migration status and compatibility using isolated database or dry-run where supported. Do not run a destructive migration by default.
8. Inspect structured logs for startup/runtime errors and unexpected stack traces.
9. Compare baseline versus migrated outcomes for build, tests, startup, API, database, and configuration.
10. Record PASSED, FAILED, SKIPPED, or BLOCKED for every check.
11. Stop and mark FAILED or REQUIRES HUMAN REVIEW for critical failures; do not declare success.

## Java examples
```bash
./mvnw -DskipTests=false clean verify
./gradlew clean build
./mvnw dependency:tree
./gradlew dependencies
```

## Python examples
```bash
python -m pip check
python -m pytest
python -m ruff check .
python -m mypy .
python -m pip_audit
```

## Expected output
Create `local-verification-report.md` using `templates/local-verification-report.md`.

## Failure conditions
- Critical API/startup/database/security check fails: stop further migration steps and report.
- A tool is unavailable: SKIP or BLOCKED, never assume pass from absence of output.

## Safety considerations
Use isolated services and test data. Never call production. Never place credentials in logs or reports.

See also: [10-performance-validation.md](10-performance-validation.md), [11-security-validation.md](11-security-validation.md).

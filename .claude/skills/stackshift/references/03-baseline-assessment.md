# 3. Baseline Assessment

## Purpose
Establish deterministic evidence of pre-migration behavior and record pre-existing failures.

## When to load
Load after discovery and before any source or configuration modification.

## Inputs
- Service inventory
- Build/test scripts
- Local infrastructure availability
- Target repository at the original revision

## Procedure
1. Confirm no migration files have changed since discovery. Preserve and isolate work.
2. Run the clean build with exact ecosystem commands. Record tool versions, exit code, duration, and output summary.
3. Verify dependency resolution and record lockfile or resolution files.
4. Run unit tests, integration tests, static analysis, formatting/lint, and configured dependency security checks.
5. Validate configuration using framework/tool-provided checks where available.
6. Start the application using documented local commands. Capture startup errors and shutdown behavior.
7. Verify health/readiness endpoints, application logs, and representative API smoke tests.
8. Check database connectivity and migration status only in an isolated or explicitly approved database. Never execute data-changing migrations before approval.
9. Measure basic startup time and, if no production-like load is implied, use a documented local smoke load.
10. Classify every outcome as PASSED, FAILED, SKIPPED, or BLOCKED. Do not label a pre-existing failure as migration-related.
11. Preserve exact commands and concise evidence. Avoid secrets in command logs and reports.

## Java/Spring examples
Use only where detected:

```bash
./mvnw -DskipTests=false clean verify
./gradlew clean build
./mvnw dependency:tree
./gradlew dependencies
./mvnw test
./gradlew test
```

## Python examples
Use only where detected:

```bash
python --version
python -m pip check
python -m pytest
python -m ruff check .
python -m mypy .
python -m pip_audit
```

## Expected output
Use `templates/baseline-report.md` and include exact commands, tool versions, durations, exit statuses, failures, skips, and blocked checks.

## Failure conditions
- Baseline cannot run due to missing dependencies: BLOCKED unless missing tools can be installed safely and approved.
- Existing database is not isolated: SKIP database-changing checks and report BLOCKED.
- Existing test failures exist: preserve their status and continue non-destructive discovery.

## Safety considerations
No source changes. Do not run database migrations without explicit approval. Never expose environment-variable values.

See also: [09-local-verification.md](09-local-verification.md), [baseline template](templates/baseline-report.md).

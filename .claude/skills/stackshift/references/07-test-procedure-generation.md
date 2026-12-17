# 7. Test Procedure Generation

## Purpose
Create executable, migration-specific acceptance procedures before source changes.

## When to load
Load after the migration plan and before the approval gate.

## Inputs
- Baseline
- Compatibility report
- Migration plan
- Existing test suite and infrastructure

## Procedure
1. Preserve applicable baseline tests and distinguish new migration tests.
2. Add tests for removed/deprecated APIs, changed annotations/configuration, framework behavior, runtime startup, and dependency constraints.
3. Cover unit behavior, integration boundaries, API contracts, database compatibility, configuration, security, startup, health, smoke flows, and meaningful performance checks.
4. For every case provide: objective, preconditions, exact steps, expected result, evidence to retain, cleanup, and status criteria.
5. Generate executable tests only when feasible and when repository conventions are clear.
6. Use existing fixtures/factories and isolated infrastructure. Avoid superficial assertions or test-count inflation.
7. Add negative tests for validation, authorization, error handling, and configuration if migration can affect them.
8. Mark tests requiring unavailable credentials, production systems, or destructive database operations as BLOCKED rather than approximating them.

## Expected output
Create `migration-test-plan.md` using `templates/migration-test-plan.md`.

## Failure conditions
- Existing tests cannot be run at baseline: carry status forward and mark migration delta unknown.
- Test plan requires production credentials or infrastructure: mark blocked and propose local equivalent.

## Safety considerations
Do not add tests that alter real data or production systems. State cleanup steps for containers and databases.

See also: [09-local-verification.md](09-local-verification.md), [test-plan template](templates/migration-test-plan.md).

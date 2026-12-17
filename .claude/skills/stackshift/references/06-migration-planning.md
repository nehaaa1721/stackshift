# 6. Migration Planning

## Purpose
Convert compatibility findings into an approval-ready, incremental migration plan.

## When to load
Load after compatibility analysis and before test-plan generation.

## Inputs
- Compatibility report
- Baseline report
- Repository constraints
- Human operational constraints

## Procedure
1. State objective and exact current/target versions.
2. Define in-scope and out-of-scope changes. Exclude unrelated refactoring.
3. Sequence prerequisite toolchain/runtime changes before framework/dependency changes where possible.
4. Break work into independently reversible steps: manifest/build, runtime, dependencies, source, configuration, tests, infrastructure, verification.
5. For each step, list intended change, files, preconditions, command/check, rollback, and acceptance signal.
6. Identify database operations and classify as read-only, schema-changing, or data-changing. Require separate approval for the last two.
7. Identify source-business behavior that could change unintentionally and require behavioral tests.
8. Define acceptance criteria tied to baseline and migration-specific tests.
9. Document critical-stop criteria and known residual risks.
10. Specify rollback approach for each step and whole-migration rollback.
11. Keep source changes smallest reasonable; do not remove deprecated APIs unless the target requires it or approval is explicit.

## Expected output
Create `migration-plan.md` using `templates/migration-plan.md`.

## Failure conditions
- A critical dependency has UNKNOWN compatibility: create a spike/verification step or block migration.
- Database-changing work has no reversible test strategy: require human decision before approval.

## Safety considerations
The plan itself is read-only. Preserve unrelated changes and propose isolated branch/worktree.

See also: [07-test-procedure-generation.md](07-test-procedure-generation.md), [12-rollback-strategy.md](12-rollback-strategy.md).

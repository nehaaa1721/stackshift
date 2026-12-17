# 12. Rollback Strategy

## Purpose
Produce actionable rollback instructions for source, dependencies, configuration, tests, and database work.

## When to load
Load during planning and revalidate before execution and final reporting.

## Inputs
- Git status and baseline commit/worktree
- Migration plan steps
- Modified files
- Database changes
- Deployment assumptions

## Procedure
1. Record baseline commit or isolated worktree and protect uncommitted changes.
2. For source/configuration changes, give exact file revert options using reviewable restore operations or approved migration commit revert.
3. Restore manifests and lockfiles together when dependencies change.
4. Restore runtime/container/CI configuration only after identifying the exact affected files.
5. For database work:
   - Prefer reversible migration down scripts or forward-fix procedures.
   - Classify destructive operations and data loss risk.
   - Define backup/restore verification before applying any changing migration, if approved.
6. Validate that rollback leaves the application buildable against the original runtime and dependencies.
7. Provide runtime stop/start instructions only for local verification; do not provide production deployment as executed.
8. For partial rollback, document which steps must be reversed and in which order.
9. Never use `git reset --hard`, `git clean`, or force reset without separate explicit approval; those commands can destroy user work.

## Expected output
A rollback section in the migration plan and final report, and a step-level rollback in the execution log.

## Failure conditions
- Database rollback is not reversible: mark critical residual risk and require human review.
- Baseline state is unavailable: rollback instructions must state they cannot be validated.

## Safety considerations
Keep rollback instructions human-readable and reviewable. Do not claim rollback verified if it was not executed or reproducibly inspected.

See also: [06-migration-planning.md](06-migration-planning.md), [14-final-migration-report.md](14-final-migration-report.md).

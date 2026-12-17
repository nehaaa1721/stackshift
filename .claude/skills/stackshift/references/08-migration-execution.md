# 8. Migration Execution

## Purpose
Apply approved migration changes incrementally with reviewable, reversible steps.

## When to load
Only after explicit human approval. Stop if approval scope differs from the plan.

## Inputs
- Approved migration plan
- Approved test plan
- Clean/isolated Git worktree or branch
- Rollback instructions

## Procedure
1. Re-check `git status --short` and target branch/worktree. Preserve all uncommitted changes.
2. Confirm the approval names the mode and scope. Do not expand scope.
3. For each step:
   - Explain the intended change.
   - List affected files.
   - Make the smallest reasonable change.
   - Run relevant resolution/build/test/health checks.
   - Compare with baseline.
   - Record outcome and changed files.
4. Update lockfiles or dependency resolution through ecosystem-native tools. Review generated diffs.
5. Update source/configuration only as justified by compatibility findings.
6. Add tests in the test plan; do not add unrelated tests.
7. Stop immediately on a critical build/startup/security regression or evidence of data/business-risk behavior.
8. Never silently remove functionality, relax authentication/authorization, disable migrations, suppress failures, or change business logic to make tests pass.
9. Never commit, push, merge, or deploy unless separately requested and approved.

## Expected output
An execution log per step in the final report, plus only intended file modifications and generated tests.

## Failure conditions
- Git state conflicts: stop and preserve state.
- Approved step produces unexpected broad diffs: stop and explain.
- Critical check fails: stop and compare against baseline before selecting a fix.
- Database operation is necessary but unapproved: stop.

## Safety considerations
Prefer reversible file edits and package-manager native updates. Do not use reset, clean, force, delete, or destructive Git commands.

See also: [09-local-verification.md](09-local-verification.md), [12-rollback-strategy.md](12-rollback-strategy.md).

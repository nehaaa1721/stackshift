# 14. Final Migration Report

## Purpose
Summarize the complete migration lifecycle and determine a defensible final status.

## When to load
Load last, after all applicable verification and readiness stages.

## Inputs
- Service inventory
- Baseline
- Target research/citations
- Compatibility report
- Migration plan/test plan
- Execution/verification/performance/security/rollback evidence

## Procedure
1. Use `templates/final-migration-report.md`.
2. Summarize current and target stacks, files changed, dependencies changed, tests generated, and verification outcomes.
3. Include a complete baseline-versus-migrated comparison.
4. Separate pre-existing failures from migration failures.
5. Include source citations for important compatibility findings.
6. List known limitations and unresolved risks.
7. Include exact local rollback and optional future-production rollback recommendations.
8. State whether each production-readiness item is verified, partial, or unverified.
9. Select exactly one status:
   - **SUCCESS** — acceptance criteria met, no critical unresolved failure.
   - **SUCCESS WITH WARNINGS** — success with documented non-critical limitations.
   - **FAILED** — migration or critical verification failed.
   - **BLOCKED** — required evidence/tools/infrastructure unavailable.
   - **REQUIRES HUMAN REVIEW** — consequential unresolved decision or mixed evidence.

## Status rules
- Critical test/startup/security failure: FAILED or REQUIRES HUMAN REVIEW, not SUCCESS.
- Missing required local verification due to unavailable tool/infrastructure: BLOCKED.
- Migration complete but production monitoring cannot be validated locally: SUCCESS WITH WARNINGS, unless critical readiness evidence is missing.
- No execution occurred: do not claim migration success; use BLOCKED or REQUIRES HUMAN REVIEW as appropriate.

## Failure conditions
Stop completion if source evidence or exact commands are unavailable. Mark the report incomplete and status accordingly.

## Safety considerations
Never claim production safety. Never expose secrets. Never imply deployment, commit, push, or merge occurred.

See also: [templates/final-migration-report.md](templates/final-migration-report.md).

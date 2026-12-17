---
name: stackshift
description: End-to-end, language-independent engineering workflow for understanding a software repository, researching a target technology version, planning and approving a migration, executing it incrementally, and producing local verification and production-readiness reports. Use for framework/runtime/dependency migrations, analysis-only migration planning, baseline creation, or migration verification.
---

# StackShift

## When to invoke
Invoke StackShift for requests such as:
- "Use StackShift to migrate this Spring Boot application from 2.x to 3.x."
- "Upgrade this Python service from Python 3.10 to 3.13."
- "Analyse this repository and prepare a migration plan for the next supported version."
- "Establish a baseline without modifying anything."

Do not invoke StackShift as a generic dependency updater or for business-feature implementation.

## Required inputs
Request or infer:
1. Target repository (the current workspace unless another path is given).
2. Technology being migrated and current/target versions.
3. Desired mode: **analysis-only**, **dry-run**, or **execute**.
4. Optional constraints: supported database, runtime, build tool, deployment platform, or acceptance criteria.

If the target version is ambiguous, stop and ask before research or planning. If no migration target is stated, perform discovery and suggest the next documented target only after approval.

## Non-negotiable safety gates
- Inspect Git status before execution. Preserve uncommitted changes.
- Prefer a new branch or isolated working copy. Never overwrite, reset, or delete user work.
- Never modify source or configuration before explicit approval of the compatibility report, migration plan, test plan, risks, and rollback approach.
- Never commit, push, merge, deploy, or run destructive operations unless separately approved.
- Database-changing operations and operations that can overwrite data require separate approval.
- Stop on critical regression, uncertain destructive action, or inability to establish a reliable baseline.

## Orchestration workflow
Run stages strictly in order. Reuse evidence and do not repeat discovery.

1. **Discovery** — load `references/01-service-discovery.md`; create `service-inventory.md` from the template.
2. **Baseline** — load `references/03-baseline-assessment.md`; run build, tests, startup, health, API, database, and other applicable checks. Record exact commands and pre-existing failures.
3. **Architecture understanding** — load `references/02-service-understanding.md` when repository structure or runtime behavior is unclear.
4. **Target research** — load `references/04-target-version-research.md`; cite official sources only. Preserve source URLs and access dates.
5. **Compatibility** — load `references/05-compatibility-analysis.md`; classify every finding and create the compatibility matrix.
6. **Planning** — load `references/06-migration-planning.md`; create a small-step plan and acceptance criteria.
7. **Test procedure** — load `references/07-test-procedure-generation.md`; generate a migration-specific test plan.
8. **Approval gate** — present inventory summary, compatibility report, plan, test plan, changed-file forecast, rollback, and risks. In analysis-only or dry-run mode, stop here unless asked to continue. Execution requires explicit approval.
9. **Execution** — load `references/08-migration-execution.md`; modify one reviewable step at a time and re-run relevant checks.
10. **Local verification** — load `references/09-local-verification.md`; run build, tests, startup, API, database, security, configuration, and available runtime checks.
11. **Performance** — load `references/10-performance-validation.md` when meaningful equivalence can be established; otherwise mark blocked or not-applicable.
12. **Security** — load `references/11-security-validation.md`; inspect dependency and configuration findings without claiming a full penetration test.
13. **Rollback** — load `references/12-rollback-strategy.md`; validate instructions against repository state and approval constraints.
14. **Readiness** — load `references/13-production-readiness.md`; assess localhost-capable evidence only.
15. **Final report** — load `references/14-final-migration-report.md`; use exactly one status: SUCCESS, SUCCESS WITH WARNINGS, FAILED, BLOCKED, or REQUIRES HUMAN REVIEW.

## Adapter selection
- Use `references/language-adapters/java-springboot.md` for Java or Spring Boot and for Maven/Gradle details.
- Use `references/language-adapters/python.md` for Python, pip, or Poetry.
- Do not claim adapter support for Node.js, React, Angular, .NET, or Go. Core procedures apply, but unsupported ecosystems require documented gaps and must not receive fabricated ecosystem commands.

## Evidence rules
- Repository evidence: file paths, exact lines where useful, and command output.
- Official-source evidence: migration guide/release note URL, title, and accessed date.
- Never invent versions, APIs, tool availability, command results, or compatibility claims.
- Label checks PASSED, FAILED, SKIPPED, or BLOCKED. Distinguish pre-existing baseline failures from migration failures.

## Stop conditions
Stop and report BLOCKED or REQUIRES HUMAN REVIEW when:
- The repository is unclean and its state cannot be safely preserved.
- Target/current versions cannot be established or official sources are unavailable.
- The baseline cannot be reproduced with known limitations.
- A change may destroy data or business behavior and lacks approval.
- A critical migration check fails and the root cause is uncertain.
- Required infrastructure (database, credentials, services) is unavailable but is essential to verification.

## Output locations
Create reports in the repository's chosen review location; by default use `migration-reports/` and do not overwrite existing files. If the repository is not writable or a report location was not approved, return the report content in the conversation.

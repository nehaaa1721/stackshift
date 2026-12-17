# 5. Compatibility Analysis

## Purpose
Translate target research and repository evidence into a reviewable compatibility matrix.

## When to load
Load after target research and before planning.

## Inputs
- Target research findings
- Service inventory
- Baseline
- Source/configuration scans

## Procedure
1. Create rows for runtime, framework, build tool, direct dependencies, transitive/dependency constraints, source APIs, annotations/configuration, database tooling, Docker/CI, tests, and external integrations.
2. Add repository evidence for every item: file path and relevant identifier or command.
3. Classify each item:
   - **Compatible** — repository evidence and official evidence support compatibility.
   - **Requires upgrade** — dependency/plugin/tooling version is too old.
   - **Requires code modification** — source/API/configuration must change.
   - **Deprecated** — works now but official target documentation warns of removal/deprecation.
   - **Incompatible** — official evidence or executable result proves incompatibility.
   - **Unknown** — evidence is missing or conflicting.
4. Assign risk: Critical, High, Medium, Low. Describe impact and test evidence needed.
5. Separate compile-time, runtime, test-time, and production-infrastructure findings.
6. Record remediation candidates, but do not apply changes yet.
7. Review changed-file forecast, migration order dependencies, and rollback implications.

## Matrix columns
`Area | Current | Target | Repository evidence | Official evidence | Classification | Risk | Required action | Verification`

## Expected output
Create `compatibility-report.md` using `templates/compatibility-report.md`.

## Failure conditions
- Unknown runtime/framework support blocks planning of that component: mark UNKNOWN and identify the evidence needed.
- Contradictory official sources: mark UNKNOWN and require human review.
- Security issue is proven but fix requires production unavailable: document it; do not claim remediation.

## Safety considerations
No modifications. Do not hide uncertainty behind an upgrade recommendation.

See also: [06-migration-planning.md](06-migration-planning.md), [compatibility template](templates/compatibility-report.md).

# 4. Target Version Research

## Purpose
Create a citable, authoritative understanding of the target release.

## When to load
Load after the current and target versions are exact or explicitly accepted as ranges.

## Inputs
- Current and target technologies/versions
- Service inventory
- Migration purpose and constraints

## Procedure
1. Research official migration guides first.
2. Review official release notes and release trains or support policy.
3. Check official compatibility matrices for runtime, framework, build tool, database, and third-party support.
4. Review official deprecation notices and removal/migration notes.
5. Check official security advisories relevant to the target and current versions.
6. Investigate configuration/property changes, behavior changes, JVM/Python runtime requirements, packaging, and container expectations.
7. For each finding, record: statement, target version, source title/URL, accessed date, repository evidence, impact, and uncertainty.
8. Separate verified facts from plausible implications. If a dependency plugin is not documented, mark UNKNOWN; do not claim support.
9. Prefer exact target documentation for a release; do not substitute blog posts or Stack Overflow for authoritative compatibility claims.

## Required source classes
- Official migration guide
- Official release notes
- Official documentation/reference
- Official compatibility matrix
- Official deprecation/removal notice
- Official security advisory

## Expected output
A research subsection of the compatibility report containing citations and findings. Use `templates/compatibility-report.md`.

## Failure conditions
- Target version cannot be resolved: BLOCKED for compatibility/report accuracy.
- Official documentation conflicts or is incomplete: document conflict and classify affected items UNKNOWN.
- Web access unavailable: mark findings needing research BLOCKED; do not infer.

## Safety considerations
Research is read-only. Do not install or execute upgrade tools at this stage.

See also: [05-compatibility-analysis.md](05-compatibility-analysis.md).

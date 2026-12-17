# 11. Security Validation

## Purpose
Identify migration-related dependency, configuration, and runtime security findings using local evidence.

## When to load
Load during local verification and again in production-readiness assessment.

## Inputs
- Dependency manifest/lockfile
- Runtime/configuration inventory
- Local scan tools
- Official security advisories

## Procedure
1. Run configured dependency security tools. Examples only if installed and supported:
   - Java/Maven: `./mvnw dependency-check:check` only if plugin is configured.
   - Java/Gradle: configured dependency analysis or OSV/trivy steps only.
   - Python: `python -m pip_audit`.
   - Container: `docker build` and configured `trivy image` if available and approved.
2. Review newly resolved dependencies and removed vulnerable versions.
3. Inspect configuration for insecure defaults, exposed management endpoints, TLS, secret handling, and debug settings.
4. Verify authentication/authorization behavior in migration tests when exposed locally.
5. Document CVE/advisory, dependency, severity, exploitability evidence, target status, and remediation.
6. Never claim penetration-test, production threat-model, or zero-vulnerability status.

## Expected output
A security section in the local verification report or final report. Include tool version, command, result, false-positive uncertainty, and unresolved findings.

## Failure conditions
- Scanner unavailable: SKIP and state limitation.
- Critical finding remains unresolved: final status cannot be SUCCESS; use FAILED or REQUIRES HUMAN REVIEW based on migration impact.

## Safety considerations
Do not publish secrets or sensitive findings beyond the approved report location. Use offline/database-isolated checks where possible.

See also: [13-production-readiness.md](13-production-readiness.md).

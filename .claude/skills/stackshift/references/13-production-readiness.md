# 13. Production Readiness

## Purpose
Assess migration readiness without production infrastructure access.

## When to load
Load after local verification and security/performance work.

## Inputs
- Repository inventory
- Verification results
- Security findings
- Rollback strategy
- Deployment configuration

## Procedure
Evaluate whether evidence exists for:
- Health/liveness and readiness endpoints
- Structured logs and log-level configuration
- Metrics or tracing hooks
- Error monitoring integration or documented hooks
- Environment-based configuration
- Secure secret handling
- Dependency monitoring workflow
- CPU/memory and request/resource configuration
- Docker build support
- Database migration procedure and backups/verification
- Deployment or rollback instructions
- Monitoring and alert recommendations
- Timeouts, retries, and graceful shutdown
- Backward/forward compatibility during rollout
- Known unresolved migration failures or security findings

For each item mark YES/NO/PARTIAL/UNKNOWN and attach evidence or an exact verification gap.

## Deployment recommendations
Recommend, without executing: canary or blue/green sequencing, smoke window, rollback triggers, database compatibility, alert ownership, and post-deployment checks.

## Expected output
Use `templates/production-readiness-checklist.md` and include a required-production-validation list.

## Failure conditions
- No health or startup evidence: readiness warning, not success.
- Database migration lacks rollback/backup procedure: require human review.
- Critical unresolved security or verification failure: never mark ready.

## Safety considerations
Never deploy or claim production safety from localhost evidence. State that Grafana, production logs, real traffic, infrastructure, and incident processes remain unverified.

See also: [11-security-validation.md](11-security-validation.md), [14-final-migration-report.md](14-final-migration-report.md).

# Production Readiness Checklist

## Scope
- Local verification evidence: `[report/path]`
- Migration status: `[status]`
- Production access used: `[none]`

## Checklist
| Area | Status | Evidence | Gap/recommended next action |
|---|---|---|---|
| Health/liveness | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Readiness | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Structured logs | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Metrics | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Error monitoring hooks | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Environment configuration | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Secure secret handling | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Dependency monitoring | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Resource configuration | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Docker build | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Database migration/backup | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Rollback instructions | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |
| Monitoring/alert recommendations | `[YES/NO/PARTIAL/UNKNOWN]` | `[path/result]` | `[gap/action]` |

## Deployment recommendations
- Rollout: `[canary/blue-green/sequenced/requires human decision]`
- Smoke window: `[duration/checks]`
- Rollback triggers: `[concrete triggers]`
- Database compatibility: `[forward/backward constraints]`
- Post-deployment validation: `[health, APIs, logs, metrics, errors]`

## Required production validation
| Item | Why local evidence is insufficient |
|---|---|
| `[item]` | `[reason]` |

## Final local conclusion
- Production readiness: `[READY WITH CAUTION/PARTIAL/NOT READY/UNKNOWN]`
- Critical unresolved item: `[none or item]`

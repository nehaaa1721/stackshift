# Local Verification Report

## Scope
- Baseline commit: `[SHA]`
- Migrated worktree: `[branch/sha/status]`
- Runtime/tools: `[versions]`
- Environment: `[OS/container/database]`

## Verification summary
| Check | Baseline | Migrated | Status | Delta/evidence |
|---|---|---|---|---|
| Build | `[status]` | `[status]` | `[PASSED/FAILED/SKIPPED/BLOCKED]` | `[summary]` |
| Dependency resolution | `[status]` | `[status]` | `[status]` | `[summary]` |
| Unit tests | `[counts/status]` | `[counts/status]` | `[status]` | `[summary]` |
| Integration tests | `[counts/status]` | `[counts/status]` | `[status]` | `[summary]` |
| Static/lint | `[status]` | `[status]` | `[status]` | `[summary]` |
| Startup/health | `[status]` | `[status]` | `[status]` | `[summary]` |
| API smoke | `[status]` | `[status]` | `[status]` | `[summary]` |
| Database | `[status]` | `[status]` | `[status]` | `[summary]` |
| Security | `[status]` | `[status]` | `[status]` | `[summary]` |

## Exact commands
| ID | Purpose | Command | Tool version | Exit | Status | Evidence |
|---|---|---|---|---:|---|---|
| LV-001 | `[purpose]` | `[command]` | `[version]` | `[0/nonzero]` | `[status]` | `[result/path]` |

## Runtime observations
- Startup logs: `[concise findings; no secret values]`
- Health result: `[result]`
- HTTP smoke result: `[request/result]`
- Database result: `[result]`
- Error logs: `[findings]`

## Failures and blockers
| Item | Status | Baseline relation | Migration relation | Required action |
|---|---|---|---|---|
| `[item]` | `[FAILED/BLOCKED/SKIPPED]` | `[pre-existing/none/unknown]` | `[caused/suspected/unrelated]` | `[action]` |

## Verification decision
- Critical checks passed: `[YES/NO]`
- Remaining blocker: `[none or description]`
- Recommended final status: `[SUCCESS/SUCCESS WITH WARNINGS/FAILED/BLOCKED/REQUIRES HUMAN REVIEW]`

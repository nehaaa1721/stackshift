# Baseline Assessment Report

## Scope
- Repository: `[path]`
- Commit/worktree: `[SHA/state]`
- Current stack: `[technology/runtime versions]`
- Assessment date: `[date]`
- Environment: `[OS/tool versions]`

## Summary
| Category | Status | Baseline evidence |
|---|---|---|
| Clean build | `[PASSED/FAILED/SKIPPED/BLOCKED]` | `[exit/duration/summary]` |
| Dependency resolution | `[PASSED/FAILED/SKIPPED/BLOCKED]` | `[summary]` |
| Unit tests | `[PASSED/FAILED/SKIPPED/BLOCKED]` | `[counts/duration]` |
| Integration tests | `[PASSED/FAILED/SKIPPED/BLOCKED]` | `[counts/duration]` |
| Static/lint | `[PASSED/FAILED/SKIPPED/BLOCKED]` | `[summary]` |
| Security check | `[PASSED/FAILED/SKIPPED/BLOCKED]` | `[summary]` |
| Startup/health | `[PASSED/FAILED/SKIPPED/BLOCKED]` | `[summary]` |
| API smoke | `[PASSED/FAILED/SKIPPED/BLOCKED]` | `[summary]` |
| Database | `[PASSED/FAILED/SKIPPED/BLOCKED]` | `[summary/approval]` |
| Performance smoke | `[PASSED/FAILED/SKIPPED/BLOCKED]` | `[summary]` |

## Exact checks
| Check | Exact command | Tool version | Exit | Duration | Status | Output/evidence |
|---|---|---|---:|---|---|---|
| `[check]` | `[command]` | `[version]` | `[0/nonzero]` | `[duration]` | `[status]` | `[concise result/path]` |

## Pre-existing failures
| Failure | Evidence | Relevance to migration |
|---|---|---|
| `[failure]` | `[command/output]` | `[why pre-existing/unrelated or unknown]` |

## Skipped or blocked checks
| Check | Reason | Required evidence/action |
|---|---|---|
| `[check]` | `[reason]` | `[requirement]` |

## Application behavior
- Startup command: `[exact command]`
- Health endpoints: `[endpoint/result]`
- Representative API behavior: `[request/result]`
- Database behavior: `[read-only/status result]`
- Logs: `[observed normal/error patterns]`

## Reliability assessment
- Baseline reliable: `[YES/PARTIAL/NO]`
- Limiting conditions: `[conditions]`
- Comparison rules: `[what will be compared after migration]`

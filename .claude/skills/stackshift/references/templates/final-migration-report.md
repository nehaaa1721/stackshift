# Final Migration Report

## Status
**`[SUCCESS/SUCCESS WITH WARNINGS/FAILED/BLOCKED/REQUIRES HUMAN REVIEW]`**

## Request and scope
- Repository: `[path]`
- Baseline commit/worktree: `[SHA/state]`
- Migrated worktree: `[SHA/state]`
- Current stack: `[versions]`
- Target stack: `[versions]`
- Mode: `[analysis-only/dry-run/execute]`
- Assessment date: `[date]`

## 1. Service inventory
- Summary: `[architecture and stack summary]`
- Full inventory: `[link/path]`

## 2. Baseline assessment
- Build/dependency/test/static/startup/API/database/performance summary: `[concise evidence]`
- Pre-existing failures: `[list or none]`
- Reliability: `[YES/PARTIAL/NO]`
- Baseline report: `[link/path]`

## 3. Target research
| Important finding | Official source | Repository impact | Confidence |
|---|---|---|---|
| `[finding]` | `[title/URL/access date]` | `[impact]` | `[high/medium/low]` |

## 4. Compatibility findings
| Area | Classification | Risk | Resolution or unresolved decision |
|---|---|---|---|
| `[area]` | `[classification]` | `[risk]` | `[resolution/decision]` |

Full matrix: `[link/path]`

## 5. Migration plan and execution
- Plan: `[link/path]`
- Approval: `[exact approval scope/evidence or not approved]`
- Steps completed: `[list]`
- Steps not completed: `[list/reason]`

## 6. Modified files
| File | Change | Reason | Verification |
|---|---|---|---|
| `[path]` | `[change]` | `[finding]` | `[result]` |

## 7. Dependency changes
| Dependency/tool | Before | After | Evidence | Result |
|---|---|---|---|---|
| `[name]` | `[version]` | `[version]` | `[manifest/lock]` | `[result]` |

## 8. Tests
- Preserved tests: `[summary and comparison]`
- Generated tests: `[paths/scenarios]`
- Migration test plan: `[link/path]`
- Test results: `[PASSED/FAILED/SKIPPED/BLOCKED details]`

## 9. Local verification
- Build: `[result]`
- Dependency resolution: `[result]`
- Unit/integration: `[result]`
- Startup/health/API: `[result]`
- Database: `[result]`
- Security: `[result]`
- Full report: `[link/path]`

## 10. Performance comparison
- Test applicability: `[YES/NO/PARTIAL]`
- Baseline versus migrated: `[summary]`
- Report: `[link/path]`
- Production performance note: `[not proven]`

## 11. Security findings
| Finding | Severity | Evidence | Migration status | Remaining action |
|---|---|---|---|---|
| `[finding]` | `[severity]` | `[source/result]` | `[fixed/accepted/unresolved]` | `[action]` |

## 12. Known limitations
- `[limitation]`

## 13. Unresolved risks
| Risk | Impact | Evidence | Owner/next action |
|---|---|---|---|
| `[risk]` | `[risk]` | `[evidence]` | `[owner/action]` |

## 14. Rollback instructions
1. `[stop local process/container if applicable]`
2. `[restore exact source/configuration files or approved commit]`
3. `[restore exact dependency manifests/lockfiles]`
4. `[rollback database only with separate approved reversible procedure]`
5. `[re-run baseline build and startup check]`

Validated rollback: `[YES/NO/PARTIAL]`.

## 15. Production readiness
- Checklist: `[link/path]`
- Locally verified: `[items]`
- Partial/unknown: `[items]`
- Requires production deployment: `[items]`
- Production safety claim: `[not claimed]`

## 16. Final recommendation
`[specific recommendation and rationale]`

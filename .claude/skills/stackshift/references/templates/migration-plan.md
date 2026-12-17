# Migration Plan

## Objective
- Current: `[technology/version]`
- Target: `[technology/version]`
- Service: `[name/path]`
- In scope: `[items]`
- Out of scope: `[items]`
- Execution mode: `[analysis/dry-run/execute]`

## Preconditions
- `[branch/worktree, clean status, tools, approved database, etc.]`

## Required changes
| Change | Files | Evidence | Approval/risk | Verification |
|---|---|---|---|---|
| `[change]` | `[paths]` | `[compatibility evidence]` | `[risk/approval]` | `[check]` |

## Migration sequence
| Step | Objective | Files | Change | Check | Rollback | Stop condition |
|---:|---|---|---|---|---|---|
| 1 | `[objective]` | `[paths]` | `[small change]` | `[exact command/test]` | `[rollback]` | `[critical failure]` |

## Database considerations
- Migration files: `[paths]`
- Operation class: `[read-only/schema/data]`
- Separate approval: `[required/not required]`
- Rollback/backup: `[procedure or gap]`

## Testing
- Preserve: `[existing suites]`
- Add: `[migration test cases]`
- Acceptance: `[criteria]`

## Risk register
| Risk | Probability | Impact | Mitigation | Residual risk |
|---|---|---|---|---|
| `[risk]` | `[Low/Medium/High/Unknown]` | `[Low/Medium/High/Critical]` | `[mitigation]` | `[risk]` |

## Approval request
- [ ] Compatibility report reviewed
- [ ] Migration plan reviewed
- [ ] Test plan reviewed
- [ ] Expected files and risks understood
- [ ] Rollback understood
- [ ] Explicit source modification approval recorded
- [ ] Database-changing approval recorded if applicable

# Migration Test Plan

## Scope
- Baseline commit/worktree: `[SHA/state]`
- Migrated target: `[technology/version]`
- Environment: `[OS/tools/isolation]`

## Preserved tests
| Existing test/suite | Objective | Exact command | Baseline result |
|---|---|---|---|
| `[suite]` | `[objective]` | `[command]` | `[baseline status]` |

## Test cases
| ID | Objective | Preconditions | Execution steps | Expected result | Evidence | Status |
|---|---|---|---|---|---|---|
| MT-001 | `[objective]` | `[fixtures/services/config]` | `1. ...; 2. ...` | `[observable result]` | `[log/report]` | `[Not run/PASSED/FAILED/SKIPPED/BLOCKED]` |

## Required scenarios
- Unit: `[migration APIs/business behavior]`
- Integration: `[boundary/DI/database/queue]`
- API contract: `[endpoints/request-response]`
- Database: `[read/migration compatibility]`
- Configuration: `[profiles/env vars/secrets names]`
- Security: `[authz/authn/insecure defaults/dependency]`
- Startup/health: `[entry point/liveness/readiness]`
- Smoke: `[representative business flow]`
- Performance: `[meaningful equivalent load or N/A]`

## New executable tests
| Test file | Framework | Scenario | Reason | Data/service isolation |
|---|---|---|---|---|
| `[path]` | `[framework]` | `[case]` | `[compatibility finding]` | `[isolation]` |

## Exit criteria
- [ ] Existing baseline tests have comparable or explained outcomes
- [ ] Added migration tests pass
- [ ] No critical startup/API/database/security failure remains
- [ ] All skips/blockers have explicit reasons

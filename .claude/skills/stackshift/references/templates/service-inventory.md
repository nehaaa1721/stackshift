# Service Inventory

## Identification
- Repository: `[absolute or workspace-relative path]`
- Git branch: `[branch]`
- Commit: `[short SHA]`
- Git status: `[clean/dirty; preserve change summary]`
- Assessment date: `[date]`
- Evidence limitations: `[none or describe]`

## Requested migration
- Technology: `[technology]`
- Current version: `[version]`
- Target version: `[version or range]`
- Mode: `[analysis-only/dry-run/execute]`

## Stack
| Area | Detection | Evidence |
|---|---|---|
| Language | `[language]` | `[path/version]` |
| Framework | `[framework or unknown]` | `[path/version]` |
| Runtime | `[runtime]` | `[exact command/file evidence]` |
| Dependency manager | `[manager]` | `[manifest/lock evidence]` |
| Build system | `[system]` | `[file/effective output]` |

## Repository structure
| Path | Purpose |
|---|---|
| `[path]` | `[purpose]` |

## Entry points and architecture
- Entry point: `[path/symbol or unknown]`
- Application style: `[monolith/microservice/worker/CLI/library/unknown]`
- Startup flow: `[brief fact/evidence-based flow]`
- Representative request/job flow: `[flow or unknown]`

## Dependencies
| Dependency | Current/effective version | Direct/transitive | Target concern |
|---|---|---|---|
| `[name]` | `[version/unknown]` | `[direct/transitive/unknown]` | `[finding or unknown]` |

## APIs and integrations
- HTTP routes: `[route inventory or unknown]`
- Consumers/jobs: `[inventory or unknown]`
- External APIs: `[inventory or unknown]`
- Message queues: `[inventory or unknown]`
- Cache/filesystem: `[inventory or unknown]`

## Data
- Database: `[type/version or unknown]`
- ORM/schema tooling: `[name/version or unknown]`
- Migration tooling: `[name/path or unknown]`
- Data-changing baseline steps: `[list or none; approval required]`

## Configuration
- Environment variables: `[names only; no values]`
- Configuration files: `[paths]`
- Secret references: `[names/locations; no values]`
- Deployment assumptions: `[facts or unknown]`

## Tests and quality
| Type | Evidence | Command |
|---|---|---|
| Unit | `[path/framework]` | `[exact command or unknown]` |
| Integration | `[path/framework]` | `[exact command or unknown]` |
| Static/lint | `[tool]` | `[exact command or unknown]` |
| Security | `[tool]` | `[exact command or unknown]` |

## Infrastructure and observability
- Docker: `[files/findings]`
- CI/CD: `[files/findings]`
- Deployment: `[files/findings]`
- Health: `[endpoints or unknown]`
- Logs/metrics/traces: `[findings or unknown]`

## Discovery exceptions
- `[SKIPPED/BLOCKED item and reason]`

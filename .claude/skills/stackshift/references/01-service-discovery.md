# 1. Service Discovery

## Purpose
Build an evidence-based inventory of the repository before analysis or modification.

## When to load
Load first in every StackShift run.

## Inputs
- Repository path
- Requested migration target
- Git status and branch
- Optional deployment or runtime constraints

## Procedure
1. Record repository root, current branch, commit, and `git status --short` result. Do not continue execution if dirty state cannot be preserved; analysis-only may continue.
2. Detect top-level manifests: Java (`pom.xml`, `build.gradle`, `build.gradle.kts`, `gradle.properties`, `.java-version`), Python (`pyproject.toml`, `requirements*.txt`, `Pipfile`, `poetry.lock`, `.python-version`), Docker, and CI files.
3. Discover languages and framework entry points: `main`, `Application`, `app`, `create_app`, ASGI/WSGI files, and framework start classes.
4. Record exact runtime/build/dependency versions from files and tool output (`java -version`, `mvn -v`, `gradle --version`, `python --version`, `pip --version`, `poetry --version` only if installed).
5. Map source directories, test directories, configuration, resources, migrations, generated code, and packaging directories.
6. Inventory dependencies and dependency managers; mark direct and transitive dependencies only where tools expose the distinction.
7. Identify HTTP endpoints, route definitions, message consumers, scheduled jobs, CLI entry points, and background workers.
8. Inventory environment variables, configuration precedence, secrets references, feature flags, and external configuration stores.
9. Identify databases, ORMs, migration tools, data sources, caches, queues, object storage, API clients, and DNS/DNS-like external dependencies.
10. Inventory Dockerfiles, Compose files, Kubernetes/Cloud manifests, CI/CD workflows, scripts, logging, metrics, tracing, and deployment configuration.
11. Inventory unit, integration, contract, smoke, end-to-end, load, and security tests plus test infrastructure such as Testcontainers or services.
12. Record unavailable evidence and assumptions explicitly.

## Commands
Use only commands applicable to the detected ecosystem:

```bash
git status --short
git branch --show-current
git rev-parse --short HEAD
find . -maxdepth 2 -type f | sort
```

Do not recursively execute build scripts merely to discover structure.

## Expected output
Create `migration-reports/service-inventory.md` using `templates/service-inventory.md`, or return it as text in analysis-only output.

## Failure conditions
- Git state cannot be determined: BLOCKED for execution.
- Repository has no recognizable entry point or manifest: report unknown components; do not fabricate architecture.
- Sensitive files or secret values are encountered: inventory names only and never copy values into reports.

## Safety considerations
Read-only commands first. Do not run package-manager lifecycle scripts, application startup, or database migrations during discovery unless explicitly required and approved.

See also: [02-service-understanding.md](02-service-understanding.md), [service inventory template](templates/service-inventory.md).

# StackShift

StackShift is a reusable Claude Code engineering skill that guides a complete technology migration: repository discovery, baseline assessment, official target-version research, compatibility analysis, migration planning, approval, incremental execution, local verification, and final reporting.

## Why it exists
Framework and runtime migrations are cross-cutting: build tools, dependencies, source code, configuration, tests, database behavior, and deployment assumptions may all change. StackShift makes those decisions evidence-based and reviewable instead of relying on an uncontrolled upgrade.

## Supported ecosystems
- Implemented detail: Java/Spring Boot, Maven, Gradle
- Implemented detail: Python, pip, Poetry
- Core workflow only: any ecosystem not covered by an adapter
- Node.js, React, Angular, .NET, Go: demonstration targets only; no migration procedures are claimed until adapters are added

## Install in Claude Code
Copy this directory into a Claude Code skills location:

```bash
mkdir -p ~/.claude/skills
cp -R /path/to/stackshift/.claude/skills/stackshift ~/.claude/skills/stackshift
```

Alternatively, from a repository, keep `.claude/skills/stackshift/` and invoke the skill naturally. Restart or reload Claude Code if it does not discover the skill immediately.

## Prerequisites
- Git and access to the target repository
- Toolchains for the detected ecosystem
- Network access for official documentation and dependency resolution
- Docker or Docker Compose only where the repository or verification plan requires it
- An isolated branch/worktree or explicit permission to work in the current checkout
- Human approval before source modifications

## Invoke StackShift
```text
Use StackShift to migrate this Spring Boot application from version 2.x to 3.x.
```

```text
Use StackShift to upgrade this Python service from Python 3.10 to Python 3.13.
```

```text
Analyse this repository and tell me what is required to migrate to the next supported framework version.
```

```text
Establish the baseline and prepare a safe migration plan without modifying anything.
```

## Select versions
State both current and target versions. For example: `Spring Boot 2.7.18 to 3.3.5` or `Python 3.10 to 3.13`. The skill prefers exact supported versions; major-version or `next supported` requests require current-version confirmation and version-selection evidence.

## Modes
- **Analysis-only:** discovery, baseline, research, compatibility, plan, test plan, report. No files change.
- **Dry-run:** analysis plus simulated migration sequence; no source/configuration changes.
- **Execute:** after explicit approval, incremental migration and local verification.

Start with analysis-only when uncertain:
```text
Use StackShift in analysis-only mode. Discover the service, establish a baseline, and prepare migration plans, but do not modify any files.
```

## Workflow
1. Record Git status and preserve existing changes.
2. Discover the repository and generate the service inventory.
3. Establish a baseline with exact commands and outcomes.
4. Research official target-version documentation.
5. Produce a compatibility matrix and migration plan.
6. Generate a migration test procedure.
7. Present risks and obtain explicit approval.
8. Execute smallest safe steps in a separate branch/worktree.
9. Verify locally and compare against baseline.
10. Assess security, performance, rollback, and production readiness.
11. Publish the final migration report.

## Approval
Execution approval must explicitly cover source/configuration modifications and the migration sequence. Database changes or operations that can overwrite data need separate approval. StackShift never silently commits, pushes, merges, or deploys.

## Roll back
The skill will include repository, dependency, configuration, database, and generated-test rollback instructions. Prefer `git restore` of known paths or reverting a migration commit only if a commit is created with separate approval. Never run `git reset --hard` or discard uncommitted work implicitly.

## Report interpretation
- **SUCCESS:** acceptance criteria met and no critical unresolved failure.
- **SUCCESS WITH WARNINGS:** success with documented non-critical limitations or deviations.
- **FAILED:** migration or critical verification failed.
- **BLOCKED:** required evidence/tools/infrastructure are unavailable.
- **REQUIRES HUMAN REVIEW:** evidence is mixed or a consequential decision remains unresolved.

## Limitations
StackShift does not provide production infrastructure access, deploy applications, guarantee production stability, prove performance, or perform a full penetration test. Demo or unsupported ecosystems require honest adapter gaps. Official information must remain citable and must not be fabricated.

## One-command migration

From the repository you want to migrate, replace the two values below and send this as a single Claude Code request:

```text
Use StackShift to fully migrate this repository. Discover the existing application and target stack from the repository. Migrate it from CURRENT_STACK to TARGET_STACK. Run discovery and establish a complete baseline before any modification. Research only official target-version documentation. Create the service inventory, compatibility report, migration plan, and migration-specific test plan. Present the expected files to change, risks, rollback plan, and ask for explicit approval before any source, configuration, dependency, database, or destructive modification. After approval, execute the migration in small verifiable steps, run all applicable local build, test, startup, API, database, security, performance, and Docker checks, compare the result with the baseline, assess production readiness without production infrastructure access, and create the final migration report. Never commit, push, merge, deploy, overwrite uncommitted changes, expose secrets, or change production data.
```

Examples of the replacement values:

- `CURRENT_STACK=Spring Boot 2.7.18, Java 17, Maven`
- `TARGET_STACK=Spring Boot 3.3.5, Java 21, Maven`

or:

- `CURRENT_STACK=Python 3.10, Django 4.2, pip`
- `TARGET_STACK=Python 3.13, Django 5.2, Poetry`

If the requested current or target stack is not clearly defined in the repository or prompt, StackShift must stop and ask for it instead of guessing.

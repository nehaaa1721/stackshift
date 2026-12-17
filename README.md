# StackShift Migration

This repository contains the StackShift Claude Code skill. It migrates a software service from a current technology stack to a requested target stack through discovery, baseline assessment, official-version research, compatibility planning, approval, incremental migration, local verification, and final reporting.

## Prerequisites

- Claude Code with this skill installed from `.claude/skills/stackshift/`
- Git access to the target repository
- Required build/runtime tools for the current and target stacks
- A clean checkout or an isolated Git branch/worktree

## Install

```bash
mkdir -p ~/.claude/skills
cp -R .claude/skills/stackshift ~/.claude/skills/stackshift
```

## Migrate in one command

Open Claude Code in the repository you want to migrate, replace `CURRENT_STACK` and `TARGET_STACK`, and send exactly one request:

```text
Use StackShift to fully migrate this repository from CURRENT_STACK to TARGET_STACK. Discover the existing service and verify the current and target versions. Establish a complete baseline before modification. Research official migration guides, release notes, compatibility matrices, and security notices. Create the service inventory, compatibility report, migration plan, and migration-specific test plan. Present the expected file changes, risks, rollback approach, and ask for explicit approval before changing source code, configuration, dependencies, databases, or performing destructive operations. After approval, migrate incrementally and run all applicable clean builds, dependency checks, unit tests, integration tests, static analysis, startup checks, health/API smoke tests, database checks, security scans, Docker checks, and meaningful performance comparisons. Compare every result with the baseline. Assess production readiness using only locally verifiable evidence. Create the final migration report. Never commit, push, merge, deploy, overwrite uncommitted changes, expose secrets, or change production data.
```

## Example

```text
Use StackShift to fully migrate this repository from Spring Boot 2.7.18, Java 17, and Maven to Spring Boot 3.3.5, Java 21, and Maven. Discover the existing service and verify the current and target versions. Establish a complete baseline before modification. Research official migration guides, release notes, compatibility matrices, and security notices. Create the service inventory, compatibility report, migration plan, and migration-specific test plan. Present the expected file changes, risks, rollback approach, and ask for explicit approval before changing source code, configuration, dependencies, databases, or performing destructive operations. After approval, migrate incrementally and run all applicable clean builds, dependency checks, unit tests, integration tests, static analysis, startup checks, health/API smoke tests, database checks, security scans, Docker checks, and meaningful performance comparisons. Compare every result with the baseline. Assess production readiness using only locally verifiable evidence. Create the final migration report. Never commit, push, merge, deploy, overwrite uncommitted changes, expose secrets, or change production data.
```

## Safety behavior

- StackShift does not modify files until you explicitly approve the migration plan and test plan.
- Database-changing operations require separate approval.
- Existing uncommitted changes are preserved.
- Git state is checked before execution.
- StackShift never commits, pushes, merges, or deploys automatically.
- Unknown current or target versions stop the migration workflow instead of being guessed.

## Supported adapters

- Java/Spring Boot, Maven, and Gradle
- Python, pip, and Poetry

The core workflow applies to other ecosystems, but dedicated procedures are not yet implemented. StackShift will report unsupported or unknown adapter coverage honestly.

## Documentation

Use `.claude/skills/stackshift/README.md` for installation details and `.claude/skills/stackshift/SKILL.md` for the orchestrated lifecycle.

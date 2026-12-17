# Example: Spring Boot Migration

## Invocation
```text
Use StackShift in analysis-only mode to migrate this repository from Spring Boot 2.x to Spring Boot 3.3.x. Establish the baseline and prepare the compatibility report, migration plan, test plan, and risks without modifying files.
```

## Expected discovery
StackShift should find `pom.xml` or Gradle wrappers, Java version, Spring dependencies, application entry point, database, tests, Docker/CI, and external integrations. It should not assume a specific Spring Boot patch if the repository only states `2.x`.

## Example baseline commands
Use only if the repository uses Maven and the wrapper exists:

```bash
./mvnw -v
./mvnw -DskipTests=false clean verify
./mvnw dependency:tree
```

For Gradle:

```bash
./gradlew --version
./gradlew clean build
./gradlew dependencies
```

## Research focus
- Exact 3.3.x migration guide and release notes
- Java baseline and runtime support
- Jakarta namespace changes in repository code
- Spring Security configuration APIs
- Actuator property changes and Micrometer compatibility
- Maven/Gradle plugin and BOM compatibility
- Hibernate/JPA, database driver, Flyway/Liquibase compatibility
- Official dependency compatibility for external starters

## Example compatibility rows
| Area | Repository evidence | Classification | Risk | Verification |
|---|---|---|---|---|
| `javax.persistence.*` | `[path and import count]` | Requires code modification | High | Compile and JPA integration test |
| Spring Security | `WebSecurityConfigurerAdapter` match | Requires code modification | High | Security integration tests |
| Java 17 | effective compiler/runtime evidence | Compatible or Requires upgrade | High | `java -version` and clean build |
| Unknown starter | direct dependency with no target evidence | Unknown | Medium | Official compatibility matrix |

## Approval gate
Present the compatibility matrix, exact changed-file forecast, migration steps, test plan, database considerations, and rollback. Execution is not allowed from this example until the user explicitly approves.

## Example migration sequence
1. Upgrade build/runtime prerequisite one reviewable step at a time.
2. Upgrade Spring Boot BOM/plugin.
3. Compile to expose namespace/API breakages.
4. Change only approved source/API areas.
5. Upgrade or constrain starter dependencies.
6. Update properties and observability configuration.
7. Run migration-specific tests.
8. Run local startup/API/database checks.

## Example local verification
```bash
./mvnw -DskipTests=false clean verify
./mvnw spring-boot:run
curl http://127.0.0.1:8080/actuator/health
```

Use repository-derived profile/port/artifact and do not assume Actuator is enabled.

## Example final status
Use SUCCESS WITH WARNINGS if migration and critical checks pass but production monitoring or real database failover remains unverified. Use FAILED for a critical API/startup/database/security failure. Never claim production deployment from this example.

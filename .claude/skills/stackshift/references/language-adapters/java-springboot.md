# Java and Spring Boot Adapter

## Purpose
Provide ecosystem-specific discovery, compatibility, build, test, runtime, and verification procedures to the central StackShift lifecycle.

## Detect
Treat an application as Java/Spring when repository evidence includes `.java`/`.kt`, `pom.xml`, `build.gradle`, or Spring imports/annotations. Detect Maven if `pom.xml` or `mvnw`, Gradle if `build.gradle`/`build.gradle.kts` or `gradlew`.

## Detect versions
- Java: manifest toolchain/configuration, wrapper properties, Docker base image, CI, and `java -version`; compare with effective build output.
- Spring Boot: dependency/import/BOM versions in Maven/Gradle and build-plugin output.
- Maven: wrapper `mvnw -v` or `mvn -v`.
- Gradle: wrapper `gradlew --version` or installed `gradle --version`.
Record source and effective result separately.

## Inspect dependencies
Maven:

```bash
./mvnw dependency:tree
./mvnw help:effective-pom
```

Gradle:

```bash
./gradlew dependencies
./gradlew buildEnvironment
```

Inspect direct dependencies and plugin compatibility. Determine effective BOM/Jackson, reactor, servlet/server, and test framework versions. Do not infer BOM versions from one line without effective build evidence.

## Builds and tests
Maven:

```bash
./mvnw -DskipTests=false clean verify
./mvnw test
```

Gradle:

```bash
./gradlew clean build
./gradlew test
./gradlew integrationTest
```

Use only configured tasks. Run JUnit, Mockito, Spring test slices, integration tests, REST Assured, and Testcontainers where present or explicitly added in the plan.

## Static and dependency analysis
Prefer repository-configured tools. Discover Checkstyle, SpotBugs/PMD, Sonar configuration, Maven Enforcer, Gradle plugin, dependency-check, OWASP tooling, and dependency management. Use exact repository commands rather than inventing plugins.

## Runtime
Start using the repository's documented profile and command, for example `./mvnw spring-boot:run` or `./gradlew bootRun` only if plugin/task exists. For packaged jars:

```bash
java -jar target/<artifact>.jar
java -jar build/libs/<artifact>.jar
```

Use an isolated port/profile and test datasource. Never substitute a guessed artifact name; derive it from build output.

## Migration rules
- Java runtime/JVM: verify bytecode target, compiler source/target/release, toolchains, Docker base, CI, native agents, reflection/access modules, and library compatibility.
- Spring Boot 2.x → 3.x: verify Jakarta namespace migration, Spring Security configuration, actuator/properties changes, `javax.*` persistence/servlet/API usage, Bean Validation, Micrometer, and build/BOM compatibility against official migration guide. Do not assume every `javax` package moves without evidence.
- Spring Boot 3.x → 4.x: verify against official 4.x migration guide and compatibility matrix; identify framework, Jakarta, Jackson, OpenTelemetry/Micrometer, security, and dependency changes only from cited sources. Do not apply 4.x assumptions from 3.x knowledge.
- Maven/Gradle: verify wrapper versions, plugin compatibility, repositories, parent/BOM, compiler settings, packaging, test/Javadoc tasks, and effective dependency resolution.
- Database: inspect Flyway/Liquibase, Hibernate, driver, datasource, transaction, naming strategy, schema dialect, and migration tool compatibility.

## Search scope
Search source for `javax.`, `jakarta.`, Spring Security APIs, deprecated actuator/property keys, `WebSecurityConfigurerAdapter`, `springfox`, old Spring Data APIs, and configured customizers. Use repository evidence to validate matches; do not migrate a symbol solely from substring proximity.

## Verification
Run clean build, dependency tree/effective POM, tests, Spring context startup, health endpoint, HTTP smoke tests, database status tests if isolated, security/dependency checks, and Docker build if configured.

## Safety
Never run migration SQL against production or an unknown database. Do not change package namespaces or business code broadly. Do not remove deprecated APIs unless target evidence requires it and the migration plan approves it.

## Adapter contract
This adapter supplies Java-specific detection, versions, dependencies, builds, tests, runtime checks, migration rules, and verification evidence. The central skill remains responsible for stages, approval, baseline, status, report, and stopping rules.

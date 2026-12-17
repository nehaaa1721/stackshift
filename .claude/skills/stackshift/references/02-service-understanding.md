# 2. Service Understanding

## Purpose
Infer architecture and runtime behavior from repository evidence, while distinguishing facts from hypotheses.

## When to load
Load after discovery when entry points, data flow, or architectural boundaries are not clear. It may run before baseline assessment.

## Inputs
- Service inventory
- Source tree
- Configuration files
- API and database definitions

## Procedure
1. Identify the application style: monolith, modular monolith, microservice, CLI, worker, library, serverless, or unknown.
2. Trace startup: framework bootstrap → dependency wiring → configuration → datasource/message clients → route registration.
3. Trace representative request flows: controller/route → service/use case → repository/client → response/error handling.
4. Identify synchronous and asynchronous boundaries, external APIs, queue topics, cache keys, filesystem usage, and scheduled tasks.
5. Identify tenancy, authentication, authorization, and data-model boundaries where visible; do not infer security guarantees from route names alone.
6. Map database entities or schemas to migration tooling and startup behavior.
7. Identify deployment assumptions: fixed ports, writable filesystem, memory/CPU, environment variables, mounted secrets, timezone, locale, clock, and network dependencies.
8. Document observability signals: logs, metrics, traces, health checks, and error reporting.
9. Mark architectural claims as FACT (path/code evidence), INFERENCE (reasonable interpretation), or UNKNOWN.

## Expected output
A concise architecture section in the service inventory or compatibility report, including component boundaries and representative runtime flows.

## Failure conditions
- Source is generated, obfuscated, vendored, or incomplete: mark unknown rather than guessing.
- Entry point is dynamic or hidden behind scripts: inspect scripts and record exact resolution behavior.

## Safety considerations
Do not create or alter runtime resources while understanding code. Do not inspect secret values.

See also: [01-service-discovery.md](01-service-discovery.md), [03-baseline-assessment.md](03-baseline-assessment.md).

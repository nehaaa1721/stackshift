# 10. Performance Validation

## Purpose
Compare local old-versus-migrated behavior where an equivalent, safe test is possible.

## When to load
Load after local verification if meaningful baseline and migrated measurements can be collected under equivalent conditions.

## Inputs
- Baseline measurements
- Local verification setup
- Consistent test data and load profile
- k6 or another deterministic load tool if installed and appropriate

## Procedure
1. Establish whether a meaningful comparison is possible. Mark NOT-APPLICABLE if startup-only or no repeatable load path exists.
2. Preserve identical machine, runtime, data, network, environment, and warm-up profile where possible.
3. Measure startup time, representative response latency (p50/p95/p99), throughput, error rate, CPU, and memory.
4. Repeat each scenario sufficiently to record variability; report sample counts and duration.
5. Use the same endpoint, request mix, payload, and concurrency in old and migrated runs.
6. Label performance regressions and potential measurement limitations.
7. Never claim local performance proves production performance or capacity.

## Example k6-only run
Run k6 only after a local endpoint is approved:

```bash
k6 run migration-load-test.js
```

Only use a repository-approved script or the migration test plan's exact script.

## Expected output
Create `performance-comparison.md` using `templates/performance-comparison.md`.

## Failure conditions
- Baseline and migrated environments differ materially: SKIP comparison or mark LOW CONFIDENCE.
- Load test touches real data or external systems: BLOCKED until isolated infrastructure and approval are available.

## Safety considerations
No production traffic. No irreversible data mutation. Stop load if local resource limits or application errors occur.

See also: [09-local-verification.md](09-local-verification.md).

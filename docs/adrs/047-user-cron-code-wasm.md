# ADR-047: User cron code, compiled to WASM and run in a sandbox

**Status**: Accepted · supersedes part of [ADR-017](017-cron-scheduler.md) (recurrence, run claiming)
**Date**: 2026-12-06

---

## Context

A cron could only run a Go action compiled into the core: new behavior meant a code change, a
release and a deploy. Users want to write their own scheduled jobs from the ERP, running as a
chosen user, without being able to harm the server or reach data that user can't.

## Decision

- A cron is `kind = action` (built-in, as before) or `kind = code`: Go typed in the form.
- **A separate builder service** (`tools/cron-builder`) checks the source (allowed imports,
  gofmt, go vet) and compiles it with `GOOS=wasip1`. It runs offline, alone with `core-back` on an
  internal-only Compose network. Without it, code crons stay `stopped`.
- **The build is stored in the database** (`cron_build`, excluded from the API) with the hash of
  its source; a run refuses a build whose hash no longer matches the code.
- **Runs are sandboxed in Wasmtime**: no files, environment or arguments; memory, time and API
  calls capped by the workspace setting `cron.limits`.
- **The EERP API is the only way out**: two host functions carry a JSON request through the API
  router in-process, as the run-as user, limited to the operations MCP admits.
- **Statuses** `deactivated | active | stopped | archived`. A code cron is active only with a good
  build of its current code; editing stops it, a good build reactivates it. Writing code needs
  `cron:code:write` (role `cron_developer`).
- **Recurrence and claiming** for both kinds: optional `schedule` + `timezone`; due crons are
  claimed with `FOR UPDATE SKIP LOCKED` and moved to their next occurrence before running; at most
  `cron_max_concurrent` (default 4) run at once per process.

## Alternatives Considered

| Option | Why not |
|---|---|
| TypeScript in a JavaScript engine | a second runtime to secure and ship, per-cron dependency installs, heavier runs |
| Built-in actions only | no user code at all |
| Compiler inside the core image | ~1 GB toolchain in every core image, untrusted code next to the core |

## Consequences

- The builder image is the one heavy piece (~1 GB), and optional.
- A compiled module is a few MB per cron, kept in Postgres and in extracts/backups.
- A run's rights are exactly its run-as user's API rights.
- A new SDK capability must be an API operation, never a new host function.

See [Background Cron Scheduler](../core/cron.md).

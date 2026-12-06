# Background Cron Scheduler

`core/internal/cron` runs permission-checked background jobs as a chosen user, once or on a
recurring schedule, with a downloadable execution history and a sliding retention window. A cron
runs either a **built-in action** (Go compiled into the core) or **user code**: Go written in the
cron form, compiled to WebAssembly and run in a sandbox.

`Cron` and `CronHistory` ride the **generic CRUD surface**, which gives the module List, Kanban,
Calendar and Graph views with no bespoke frontend code. See
[ADR-017](../adrs/017-cron-scheduler.md) for the scheduler's original design and
[ADR-047](../adrs/047-user-cron-code-wasm.md) for code crons, recurrence and run claiming.

---

## Model

| Field | Meaning |
|---|---|
| `kind` | `action` (a registered Go action) or `code` (user Go code) |
| `action_id` / `action_code` | the action and its source, resolved from the registry on write (action crons) |
| `code` | the user's Go source (code crons; writing it needs `cron:code:write`) |
| `build_status` | `none`, `ok`, `failed` or `stale` — read-only |
| `build_output`, `built_at` | the last lint/build messages and time — read-only |
| `schedule` / `timezone` | optional 5-field expression (or `@daily`, `@hourly`…) and IANA zone; empty = one-shot |
| `execution_date` | the next run |
| `run_as_user_id` | whose API rights the run has |
| `status` | `deactivated`, `active`, `stopped` or `archived` |
| `history_retention_years` | 0/unset = 1 year |

The compiled module lives in `cron_build` (one live row per cron, with the hash of the source it
was built from). It is excluded from the generic API and from MCP.

### Status rules

```mermaid
stateDiagram-v2
    [*] --> stopped: code cron created (no build)
    stopped --> active: build succeeds
    active --> stopped: code edited (build stale)
    active --> stopped: build fails
    active --> stopped: action no longer registered
    active --> deactivated: user
    deactivated --> active: user (code crons need a good build)
```

A code cron is `active` only with a successful build of its **current** code. A run also checks
the stored build's source hash against the cron's code and refuses a stale build.

## Two kinds of cron

### Built-in actions

An action is Go code registered from a module's own `cron.go`, from `init()`:

```go
// core/modules/<yourmodule>/cron.go
package yourmodule

import _ "embed"

//go:embed cron.go
var source string

func init() {
    cron.Register(cron.Action{
        ID:                 "yourmodule.do_thing",
        RequiredPermission: "yourmodule:things:write",
        Source:             source, // the form's Code page shows the real source
        Run: func(ctx context.Context, env cron.Env) error { return nil },
    })
}
```

`core/modules/cron/cron.go` (`cron.history_retention`) is the reference implementation.

### User code (WASM)

A user holding `cron:code:write` (seeded role `cron_developer`) writes Go in the form, against the
small `eerp` SDK:

```go
package main

import "eerp"

func Run(ctx *eerp.Context) error {
    leads, err := ctx.List("crm", eerp.Query{"page_size": "100"})
    if err != nil {
        return err
    }
    for _, l := range leads.Data {
        ctx.Log("lead %v", l["name"])
    }
    return nil
}
```

`List`, `Get`, `Create`, `Update`, `Delete` and `Call(method, path, query, body)` reach any
operation MCP admits; `Log` and `fmt.Println` write the run log.

```mermaid
flowchart LR
    Form["Cron form<br/>Lint / Build / Execute now"] --> Core["core-back"]
    Core -->|"POST /build (cron-build network)"| Builder["cron-builder<br/>gofmt · vet · imports · GOOS=wasip1"]
    Builder -->|".wasm"| Core
    Core -->|"cron_build row"| DB[("PostgreSQL")]
    Core --> Runner["Wasmtime sandbox<br/>no files · no env · caps"]
    Runner -->|"eerp.call (in-process)"| API["API router<br/>as the run-as user"]
```

- **Building** is a separate, optional service, `tools/cron-builder` (`cron_builder_url`). It holds
  the Go toolchain, so the core image stays slim and untrusted code never meets the compiler
  inside the core. In Compose it shares only the internal `cron-build` network with `core-back`:
  no internet egress, unreachable from the gateway and every other service. Without it, Lint and
  Build answer 503 and code crons stay `stopped`.
- **Running** uses a fresh Wasmtime store per run: WASI without preopened directories,
  environment or arguments; stdout/stderr go to the run log. Memory, time and the number of API
  calls are capped by the workspace setting `cron.limits` (Settings → Developer → Crons), with hard
  ceilings in code.
- **The only way out is the EERP API**, served in-process through the router with a short-lived
  token for the run-as user — permissions, tenant, field groups, row scope and active modules all
  apply. Auth, public, webhook, database management, dev seed and MCP routes are unreachable.

!!! warning "Pitfalls"
    - A new SDK capability must be an API operation, never a host function reaching core internals.
    - Choosing the run-as user chooses the run's rights: that's why code needs its own permission.
    - The memory-limit message is read from Go's "out of memory"; a non-Go module hitting the cap
      reports a plain trap.

## The scheduler

`Scheduler` (built in `App.Build`, started by `App.Run`) polls once a minute:

```mermaid
flowchart TD
    Tick["Every minute"] --> Claim["Claim due active crons<br/>FOR UPDATE SKIP LOCKED"]
    Claim --> Next["Move execution_date to the next occurrence<br/>(nil for a one-shot)"]
    Next --> Sem["Semaphore: cron_max_concurrent (default 4)"]
    Sem --> Kind{"kind"}
    Kind -- action --> Perm["Permission check, then Action.Run"]
    Kind -- code --> Wasm["Load build, check hash and limits, run WASM"]
    Perm --> History["CronHistory row + log file"]
    Wasm --> History
    History --> Fail{"Failed?"}
    Fail -- yes --> Notify["Chatter log message on the cron<br/>+ personal notification"]
    Fail -- no --> Sweep
    Notify --> Sweep["SweepHistory (retention)"]
```

- **Claimed, not just polled.** Two core processes never run the same occurrence, and occurrences
  missed while the server was down collapse into one run.
- **Every run is a notification** (`cron` activity linking to `/cron/<id>`); a failed run also
  notifies its run-as user and posts the reason on the cron's chatter.
- **Logs live on local disk** under `Config.CronLogDir`; a multi-instance deployment needs a
  shared volume for downloads from every instance.
- **Retention is a hard delete** of rows and files past each cron's `history_retention_years`.

## Routes

| Method | Route | Purpose |
|---|---|---|
| `POST`/`PUT`/`DELETE` | `/api/v1/cron` | schedule validation, status rules, code permission; delete also drops the build |
| `POST` | `/api/v1/cron/:id/lint` | check the code, store the messages (409 `BUILD_RUNNING`, 503 without a builder) |
| `POST` | `/api/v1/cron/:id/build` | compile and store the build; turns `stopped` into `active` |
| `POST` | `/api/v1/cron/:id/execute` | run now: 202 `{history_id}`, 409 `RUN_RUNNING` |
| `GET`/`PUT` | `/api/v1/settings/cron` | per-run limits (`settings:cron:*`) |
| `GET` | `/api/v1/cron_history/:id/log` | download a run's log |

All of them are MCP operations.

## Frontend

The form offers a *Built-in action / Code* choice. Code crons get a monospace editor with line
numbers that marks the lines Lint/Build reported (widget `text/code`), the schedule in words
under the schedule field (`text/schedule`), and header buttons **Lint**, **Build** (both need
`cron:code:write`) and **Execute now**. A failed run shows red on the Calendar through the generic
`calendarColorField` hint.

## Related

- [ADR-017: Background Cron Scheduler](../adrs/017-cron-scheduler.md)
- [ADR-047: User cron code compiled to WASM](../adrs/047-user-cron-code-wasm.md)
- [Configuration](configuration.md) — `cron_log_dir`, `cron_builder_url`, `cron_max_concurrent`
- [Notifications](notifications.md)

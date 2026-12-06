# Database Upgrade Tool (`eerp-upgrade`)

`tools/eerp-upgrade` takes a database extracted from an **old EERP release (v0.108.0 or
later)** and produces a copy upgraded to a newer release **in one step**, without installing
every release in between. Source and full reference: the tool's
[README](https://github.com/noiia/EERP/blob/dev/tools/eerp-upgrade/README.md).

## Role: why it exists

A running server upgrades itself: `core-back` migrates its database at boot (see
[Deployment](deployment.md)). That covers a database that follows the releases. It does not
cover a database that **left** the stack, such as a customer extract, an archived backup or a
demo database frozen months ago, which someone now needs on today's version.

An old zip goes in, an upgraded zip comes out, and
no live database is touched. It answers two questions:

- **Can this old database run on release X?** It upgrades it.
- **Is the result exactly what release X expects?** It proves it by comparing the upgraded
  schema with a freshly provisioned one.

## How it works

```mermaid
flowchart LR
    In[old.zip<br/>extract or backup] --> R[restore into a<br/>scratch database]
    R --> M[pre steps → boot migration<br/>→ post steps]
    M --> V[provision an empty reference<br/>database, diff the catalogs]
    V -->|differences| Fail[report, exit 1,<br/>no output]
    V -->|identical| Out[new.zip: new dump +<br/>version.json, S3 objects copied]
    Out --> Drop[drop both scratch databases]
```

Design choices:

- **It runs the core's own boot migration** (`module.Registry.Boot`), never a copy of it. The
  boot migration is cumulative, so most upgrades need nothing else, and the tool cannot drift
  from the schema code.
- **Steps cover what the boot can't derive.** A rename, a retype, a data reshape or a removed
  one-time backfill is a `Step` in `internal/steps/steps.go`. Pre steps run before the migration and post steps
  after it. A step runs only for targets at or above its `Release`.
- **Every run verifies itself.** Tables, columns, indexes, constraints, triggers and functions
  must match a fresh database. Extra objects in the upgraded copy (`trgm_*` search indexes,
  columns of dropped fields) are only warnings.
- **`-to <tag>` targets a past release.** The tool checks that tag out in a git worktree, builds
  its `core`, and boots it on the scratch database. The reference database comes from the same
  binary.
- **Forward only.** An input newer than the target, or a target older than v0.108.0, is refused.

## Code layout

The tool follows a clean-architecture split, so the rules can be read and tested without a
database: `internal/domain` (release ordering, schema diff, report, step selection),
`internal/upgrade` (the use case, which depends only on its `Server` and `Migrator`
interfaces), the adapters `internal/postgres` (scratch databases, `pg_restore`/`pg_dump`,
catalog), `internal/migrator` (in-process boot, or a `-to` release built from git) and
`internal/bundle` (the zip), the step registry `internal/steps`, and `main.go` wiring them.
The README has the dependency diagram.

## Using it in Docker (servers)

The tool has its **own image** (`ghcr.io/noiia/eerp-upgrade`, built by CI like the other
services and tagged with the release it upgrades **to**) and its **own compose file**,
separate from the ERP's: the tool plus a scratch PostGIS server on an internal network. Nothing
is installed on the host, and the ERP's containers and database are never involved.

```bash
mkdir -p tools/eerp-upgrade/upgrade && cp old.zip tools/eerp-upgrade/upgrade/
docker compose -f tools/eerp-upgrade/compose.yml run --rm eerp-upgrade \
  -in /upgrade/old.zip -out /upgrade/new.zip
docker compose -f tools/eerp-upgrade/compose.yml down -v   # drop the scratch server and its data
```

| Variable | Default | Meaning |
|---|---|---|
| `EERP_UPGRADE_TAG` | `latest` | Image tag = target release (e.g. `0.195.0`) |
| `UPGRADE_DIR` | `./upgrade` beside `compose.yml` | Host folder mounted at `/upgrade` |

The image's built-in config points at the scratch server; its fixed password is acceptable only
because that server has no published port and holds nothing but scratch copies. `-to` is not
available in the image (it needs `git` and Go): choose the target with `EERP_UPGRADE_TAG`. The
output is written by the container's root user (mode `0600`): `sudo chown` it before
downloading it.

## Using it on the host

Requirements: a Postgres with PostGIS (`docker compose up -d --wait db`), `pg_dump` /
`pg_restore` **18** on `PATH`, and for `-to` also `git` and the Go toolchain, run from inside
the EERP checkout. The tool checks these before touching anything and says what is wrong.

```bash
make build-upgrade   # -> bin/eerp-upgrade, stamped with the git tag (`dev` when untagged)

# to the version this build was made from
bin/eerp-upgrade -config eerp-config.json -in old.zip -out new.zip

# to a given release
bin/eerp-upgrade -config eerp-config.json -in old.zip -out new.zip -to v0.195.0
```

| Flag | Meaning |
|---|---|
| `-config` | Config whose database **server** is used as scratch space. The named database is never written. |
| `-in` / `-out` | The `/database/management` extract (or automated backup) zip, and the upgraded zip |
| `-to` | Target release. Default: the tool's own version |
| `-force` | Overwrite an existing `-out` |
| `-debug` | Debug logging |

A config copied from a container does **not** work on the host as is, because the tool runs
outside the compose network:

| Key | Container value | On the host |
|---|---|---|
| `db_host` | `db` (resolves only inside the compose network) | the published address, e.g. `127.0.0.1` |
| `db_port` | the container port | the **published** host port |
| `db_password` | — | the password the data volume was initialised with |
| `module_root` | `/app/modules` | an EERP checkout's `core/modules` |

`db_name` is never used: the tool works in its own `eerp_upgrade_*` databases only.

Then restore `new.zip` through [Database Management](../core/database-management.md) like any
extract. Its S3 objects travel inside the zip and are uploaded only by that restore.

Typical flow for an old customer database:

1. Extract it on the old server (`/database/management` → Extract), or take a zip from
   `backup_dir`.
2. Run `eerp-upgrade` with `-to` set to the release the target server runs.
3. Restore the output on the target server, then change the default admin's password at first
   sign-in.

## Impact on development: the tool must evolve with EERP

The tool is the supported upgrade path from v0.108.0 onwards, so **a change that breaks it is a
regression of the release, not of the tool.** The project rule (`CLAUDE.md`, "Database upgrade
tool") is binding:

| Your change… | You must, in the same change |
|---|---|
| renames, drops or retypes a column or table | add a step to `internal/steps/steps.go` |
| reshapes or moves data, or adds a constraint/unique index old rows may violate | add a step that fixes the old rows |
| removes a one-time backfill from a module's `Migrate()` | move it into a step |
| changes the extract zip (`dump.dump`, `manifest.json`, `s3/`, `version.json`), `dbmanage` dump/restore, the Postgres major version or the boot sequence | update the tool and its README |
| touches the schema at all | run `make test-upgrade` before pushing |

A step:

```go
// internal/steps/steps.go
var All = []domain.Step{{
    Release: "0.196.0",  // the next expected version: the release that needs it
    Pre:     true,       // before the boot migration (a rename); false = after it (a backfill)
    Name:    "rename x to y",
    Run:     renameXToY,
}}
```

- It must be **idempotent** and **detect from the schema** whether it applies. A database
  records no version, and an old extract may carry no `version.json`.
- Extend `testdata/` (`EERP_MAKE_FIXTURE=1` regenerates the fixture) or `e2e_test.go` so the
  step is actually exercised.

`make test-upgrade` upgrades the `testdata/v0.108.0.zip` fixture to the current code and to
v0.108.0 through `-to`, then verifies both. It needs the pg 18 client tools.

!!! warning "Nobody runs it for you"
    `make test` does not run it, and CI's `upgrade-tool.yml` runs only when
    `tools/eerp-upgrade/` changes. A schema change elsewhere is caught only if you run
    `make test-upgrade` yourself.

## Pitfalls

- **A verification failure means a missing step.** Today's boot alone no longer reaches the
  current schema from that input. Add the step. Never loosen the diff.
- Old releases refuse `db_password: "postgres"` at boot, so `-to` needs a real secret on the
  scratch server.
- An untagged build is `dev` and counts as newer than every release. For a release upgrade,
  build from that tag's checkout or pass `-to`.
- `-to` builds a past release: expect minutes. Its background jobs start briefly, as on a
  normal boot.
- A crashed run can leave scratch databases. List them with
  `SELECT datname FROM pg_database WHERE datname LIKE 'eerp\_upgrade\_%'` and drop each with
  `DROP DATABASE "<name>" WITH (FORCE)`.
- A check a module left `NOT VALID` (an old row violates it) is a warning, not a failure.

Related: [Database Management](../core/database-management.md) ·
[Deployment & Bootstrap](deployment.md) · [Versioning](../core/versioning.md) ·
[ADR-022](../adrs/022-database-management.md)

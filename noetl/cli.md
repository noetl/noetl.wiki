# CLI Wrapper

> **Status (2026-08-30): the Python CLI wrapper does not currently exist.**
> This page previously documented a `console_script` chain
> (`cli_wrapper.py` → `install.py` → bundled binary). Those modules were
> deleted in
> [`9bf82fc4`](https://github.com/noetl/noetl/commit/9bf82fc4)
> (*chore(retire): remove Python CLI shim modules superseded by the v5 wheel*),
> and their replacement has not shipped yet. The old description is kept in
> this page's history rather than left standing, because every link in it was
> a 404 and the mechanism it described could not be run.

## What is true today

- The `noetl` PyPI package (currently **4.26.1**, published from
  [`noetl/noetl`](https://github.com/noetl/noetl)) declares **no
  `[project.scripts]`**. `pip install noetl` therefore installs the Python
  library and **does not put a `noetl` command on PATH**.
- The maintained CLI is the Rust one in
  [`noetl/cli`](https://github.com/noetl/cli), which builds two binaries,
  **`noetl`** and **`ntl`**. Install it from that repo, or through one of the
  channels listed under *Distribution channels* below.
- `python -m noetl.main` no longer works. The module is gone; there is no
  deprecation shim printing guidance any more. Anything still calling it will
  fail with `No module named noetl.main`.

## The intended end-state, and where it stands

`noetl/cli` already carries a complete **maturin / PyO3** wheel configuration
in its own `pyproject.toml` — `name = "noetl"`, `build-backend = "maturin"`,
`bindings = "bin"` — which would publish the compiled Rust CLI directly to PyPI
under the `noetl` name. That is the intended shape: one package, the Rust
binary, no Python implementation behind it.

It has **never been published**. No workflow in `noetl/cli` builds or uploads
it, and its declared version is pinned at **2.5.11** while the crate itself is
at **4.22.0**.

Two consequences worth knowing before relying on any of this:

1. The PyPI name `noetl` is currently served by the **legacy Python platform**
   in `noetl/noetl`, not by the wrapper.
2. Because 4.26.1 is already published, the wrapper cannot take the name at
   2.5.11 — PyPI will not accept a version regression, and versions cannot be
   reused. The cutover has to publish **above 4.26.1**.

Until that handover happens, install the CLI from
[`noetl/cli`](https://github.com/noetl/cli) directly.

## Distribution channels

The Rust CLI binary ships through several channels:

| Channel | Source repo | Install command |
|---|---|---|
| PyPI (bundled in `noetl` wheel) | [noetl/noetl](https://github.com/noetl/noetl) | `pip install noetl` |
| Rust CLI standalone | [noetl/cli](https://github.com/noetl/cli) | `cargo install noetl-cli` or release archives |
| APT (Debian/Ubuntu) | [noetl/apt](https://github.com/noetl/apt) | `apt install noetl` after adding the repo |
| Homebrew | [noetl/homebrew-tap](https://github.com/noetl/homebrew-tap) | `brew install noetl/tap/noetl` |

The Python wrapper auto-detects: if you installed via APT or Homebrew
and `pip install noetl` for the Python libs, the wrapper finds the
system-installed binary first and uses that (rather than the bundled
one) — useful when you want a single source of truth for the CLI
version.

## Common commands (Rust CLI)

The full command vocabulary lives in [noetl/cli](https://github.com/noetl/cli).
The headline commands (also enumerated in the repo's
[CLAUDE.md](https://github.com/noetl/noetl/blob/main/CLAUDE.md)):

```bash
# Execute a playbook
noetl exec <playbook_path> [--var key=value]

# Status
noetl status <execution_id>
noetl status <execution_id> --json

# Cancel a running execution
noetl cancel <execution_id> --reason "reason"

# Catalog
noetl catalog list
noetl catalog list --kind Playbook

# Server / worker management
noetl server start [--init-db]
noetl server stop
noetl worker start [--max-workers 4]
noetl worker stop

# Database
noetl db init
noetl db validate
noetl query "SELECT * FROM noetl.keychain LIMIT 5"

# Kubernetes deployment
noetl k8s deploy
noetl k8s redeploy
noetl k8s reset
noetl k8s remove

# Build
noetl build [--no-cache]
```

The CLI talks to a running NoETL server over HTTP — most commands
hit endpoints documented on the [Catalog](catalog) and
[Execution](execution) wiki pages.

## Connection options

```bash
noetl --host=localhost --port=8082 status <execution_id>
```

The Rust CLI honors `NOETL_SERVER_URL`, `--host`, and `--port`.
Default: `http://localhost:8082`.

## Related

- [noetl/cli](https://github.com/noetl/cli) — Rust CLI source repo
  (separate from this Python package). All actual command logic
  lives there.
- [Server App](server_app) — what `noetl server start` brings up.
- [Worker](worker) — what `noetl worker start` brings up.
- [Catalog](catalog) — HTTP API behind `noetl catalog ...`.
- [Execution](execution) — HTTP API behind `noetl status`, `noetl cancel`.

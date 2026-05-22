# CLI Wrapper

The Python package `noetl` ships a thin **Python console-script
wrapper** that locates and invokes the **maintained Rust CLI**
([`noetl/cli`](https://github.com/noetl/cli)). The Python wrapper
exists for two reasons: PyPI installation convenience (so
`pip install noetl` puts `noetl` on the user's PATH) and post-install
binary placement.

**Source:** Python-side wrappers in the `noetl` package
- [`cli_wrapper.py`](https://github.com/noetl/noetl/blob/main/noetl/cli_wrapper.py) — the console-script entry that delegates to the Rust binary
- [`install.py`](https://github.com/noetl/noetl/blob/main/noetl/install.py) — post-install binary placement
- [`main.py`](https://github.com/noetl/noetl/blob/main/noetl/main.py) — retired Python entry point (errors out with guidance)

Rust CLI source: [`noetl/cli`](https://github.com/noetl/cli) — separate repo.

## Why a Python wrapper exists

NoETL ships as both:

- A **Python package** on PyPI (`pip install noetl`) — workers and
  the server import from this.
- A **Rust binary** (`noetl`) — the maintained CLI for everything
  else (`noetl exec`, `noetl status`, `noetl k8s deploy`, …).

The Python wrapper makes `pip install noetl` automatically place the
Rust CLI on PATH without users needing a second install step. The
binary is **bundled** in the PyPI wheel under `noetl/bin/` for the
target platform; the wrapper finds it and `exec`s it with the user's
arguments.

## Entry-point chain

```
$ noetl exec my_playbook.yaml          ← user types this
       │
       ▼
console_script "noetl" → noetl.cli_wrapper:main
       │
       ▼
get_noetl_binary()
   ├─ shutil.which('noetl')         ← Docker / K8s: pre-installed binary on PATH
   │     └─ if found, use it
   └─ noetl/bin/noetl (bundled)     ← PyPI install: bundled per-platform binary
       │
       ▼
subprocess.run([binary, *sys.argv[1:]], check=False)
       │
       ▼
Rust CLI parses + dispatches
```

`pyproject.toml` registers the console script:

```toml
[project.scripts]
noetl = "noetl.cli_wrapper:main"
```

Once `pip install noetl` runs, `which noetl` resolves to the
console-script entry that runs through `cli_wrapper.main()`.

## `cli_wrapper.get_noetl_binary()`

Resolution order ([`cli_wrapper.py:14`](https://github.com/noetl/noetl/blob/main/noetl/cli_wrapper.py#L14)):

1. **`shutil.which('noetl')`** — if the Rust binary is already on
   PATH (Docker containers, K8s images, manual install from
   [noetl/cli](https://github.com/noetl/cli) releases), use it.
2. **Bundled binary** — fall back to `<package_dir>/bin/noetl`
   (or `noetl.exe` on Windows) shipped in the PyPI wheel.
3. **Not found** — print a helpful message and exit `1`.

The "binary not bundled for this platform" case fires when:

- A user pips the source distribution (no platform wheel matched).
- A wheel for the target platform isn't published yet.
- Someone built the package from source without the Rust toolchain.

The error message points users to the Rust CLI release page.

## `cli_wrapper.main()` — actual entry

```python
def main():
    binary_path = get_noetl_binary()
    try:
        result = subprocess.run(
            [str(binary_path)] + sys.argv[1:],
            check=False,
        )
        sys.exit(result.returncode)
    except KeyboardInterrupt:
        sys.exit(130)                  # standard Ctrl+C exit code
    except Exception as e:
        print(f"Error executing noetl binary: {e}", file=sys.stderr)
        sys.exit(1)
```

The wrapper is intentionally **transparent**:
- Every argument from `sys.argv` is forwarded verbatim.
- Exit code is propagated as-is from the Rust binary.
- Ctrl+C produces exit code 130 (Unix convention).
- No argument parsing on the Python side — the Rust CLI owns the
  full command vocabulary.

## `install.py` — post-install binary placement

[`install.py`](https://github.com/noetl/noetl/blob/main/noetl/install.py)
is run via `python -m noetl.install --install-binary` after pip
install (for tooling that wants the binary explicitly placed in the
venv's `bin/` directory):

1. Find the bundled binary at `<package>/bin/noetl`.
2. Detect the venv's bin dir (`sys.prefix/bin` for venvs,
   `sys.prefix/Scripts` on Windows).
3. Copy the binary there with `shutil.copy2`.
4. Set the executable bit (`chmod +x`) on Unix-like systems.

Most users **don't need to run this** — the console-script wrapper
finds the bundled binary in-package and `exec`s it without copying.
The explicit installer is for environments that need the binary on
PATH as a real file (Docker layers, distribution packages).

## `main.py` — retired entry point

```python
def main():
    """Exit with guidance for the maintained Rust CLI."""
    warnings.warn("This Python command entry point is retired...", DeprecationWarning, stacklevel=2)
    print("ERROR: this Python command entry point is retired.", file=sys.stderr)
    print("Install the maintained Rust NoETL CLI from https://github.com/noetl/cli.", file=sys.stderr)
    sys.exit(1)
```

[`main.py`](https://github.com/noetl/noetl/blob/main/noetl/main.py)
is the **retired** Python CLI that lived before the Rust CLI took
over. It's kept as a deprecated entry point — anyone with stale
docs or scripts that call `python -m noetl.main` gets a clear
redirect.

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

# The PyPI wrapper and its release path

`noetl/noetl` publishes one artifact: the PyPI package **`noetl`**, a
maturin/PyO3 build of the Rust CLI with no runtime dependencies. It exposes the
`noetl` and `ntl` console scripts and an importable shim (`run`, `cli`, `main`,
`__version__`).

Everything below describes `packaging/pypi/`. The rest of the repository is the
platform DDL and its contract test.

## ⚠ There are two `pyproject.toml` files, and they are not the same version

| path | build backend | what it versions |
| :-- | :-- | :-- |
| `pyproject.toml` (root) | setuptools | the **retired** Python distribution. semantic-release's `prepareCmd` rewrites this one. |
| `packaging/pypi/pyproject.toml` | maturin | **the wheel that is published.** Nothing rewrites it automatically. |

The published version comes from the second file. semantic-release's `assets`
list does not include `packaging/pypi/**`, so `uv version` bumps the root file and
leaves the one that matters alone.

This is worth stating plainly because it is easy to read the root file, see a
version *below* what PyPI already serves, and conclude the version line is broken.
It is not — the two files track different things, and
`packaging/pypi/README.md` says the package version and the embedded CLI version
are deliberately independent.

## ⚠⚠ A green publish job is not evidence that anything shipped

`.github/workflows/pypi.yml` ends with:

```
twine upload --non-interactive --skip-existing dist/*
```

Since the built version comes from `packaging/pypi/` rather than from the tag,
**tagging without bumping that file rebuilds the already-published version**,
`--skip-existing` skips every file, and the job goes green having uploaded
nothing. There is no cross-check between the tag and the built version. This is
`|| true` in PyPI form; tracked as
[noetl/ai-meta#400](https://github.com/noetl/ai-meta/issues/400).

So a release is verified by the **upload counts in the run log**, never by the
job's conclusion:

```
Uploading       5    (the "Uploading distributions to" line + 4 files)
Skipping        0
already exist   0
```

together with PyPI's own version list captured **before** tagging — the version
has to be absent then and present after.

### This is now gated, not just documented

`packaging/pypi/ci/verify_release.py` runs as the `verify-release` job, which both
`publish` and the disabled `publish-oidc` depend on. It refuses a release when:

| | check |
| :-- | :-- |
| 1 | `dist/` does not parse to exactly one version, or has no wheel, or no sdist |
| 2 | `pyproject.toml` and `Cargo.toml` disagree (a half-bump) |
| 3 | either file disagrees with the version in the built filenames |
| 4 | on a tag — the tag's version is not that version |
| 5 | on a tag — **every** file is already on PyPI, so the upload would be a no-op |

Check 5 is the one that needed PyPI's own state. **A tag↔version comparison alone
cannot catch a re-tag**, because then the tag and the artifact agree perfectly; the
only thing that distinguishes "releasing 5.1.1" from "re-releasing 5.1.1" is
whether PyPI already has it.

A *partial* overlap is reported and allowed, so retrying after a half-finished
upload still completes — that is what `--skip-existing` is legitimately for.

Run it yourself before tagging:

```bash
python packaging/pypi/ci/verify_release.py --self-test
python packaging/pypi/ci/verify_release.py --dist dist --tag pypi-v<version> --require-new
```

`--self-test` runs 10 controls and fails if any does not produce its documented
outcome. It runs in CI on every PR and tag, because a check that has never produced
a failure is indistinguishable from one that cannot.

### ⚠ Counting twine's upload lines needs the escape codes stripped

The publish job also counts upload lines as a backstop. Do not anchor the match:

```
Uploading noetl-5.1.1-cp39-abi3-macosx_11_0_arm64.whl
^[[?25hUploading noetl-5.1.1-cp39-abi3-manylinux_2_17_aarch64...
^[[?25hUploading noetl-5.1.1-cp39-abi3-manylinux_2_17_x86_64...
^[[?25hUploading noetl-5.1.1.tar.gz
```

twine writes a progress bar, so three of those four lines begin with an `ESC[?25h`
cursor-show sequence. `grep -c '^Uploading'` reads **1 of 4** on the real log, and
would read 0 — failing a good release — if the sequence ever preceded the first
line too.

## Verify the artifact, not the repository

A clean `Cargo.lock` in git is not a claim about the wheel. `pypi.yml` builds
**without `--locked`**, so a wheel's dependency resolution need not equal the
committed lock: the 5.0.0 run compiled **both** `rustls-webpki` 0.102.8 *and*
0.103.13.

The checks that actually hold, in order:

1. Download all published files and **sha256-match them against PyPI's own
   digests**.
2. Read the **sdist's** `Cargo.lock` — it is what users build from.
3. Diff that lock against `packaging/pypi/Cargo.lock` on the released commit. On
   5.1.1 they were byte-identical; on 5.0.0 they were not, which is the whole
   reason this step exists.
4. For a crate that leaves no string in the stripped binary, read the
   **publish-run compile log** — that is what closed the `jsonwebtoken` question.

⚠ **Finding a patched copy is not evidence a vulnerable one is absent.** A
`strings` probe on the 5.0.0 wheel found the patched `rustls-webpki` and briefly
made the old artifact look fine, while the vulnerable version was in there too.

## Scanning the shipped lock: two oracles disagree

Dependabot and RustSec do not report the same thing about the same lock. Measured
on `noetl` 5.1.1:

| oracle | result |
| :-- | :-- |
| Dependabot | 290 alerts, all `fixed`, **0 open** |
| RustSec (`advisory-db`) | **3** |

Dependabot's Rust coverage comes from the GitHub Advisory Database, which does not
carry RUSTSEC-2026-0194/0195 (`quick-xml`) or RUSTSEC-2023-0071 (`rsa`). **A clean
Dependabot page is not a statement about the Rust dependency graph.** Tracked as
[noetl/ai-meta#402](https://github.com/noetl/ai-meta/issues/402).

Two practical notes on running the RustSec scan by hand:

- Advisories are `crates/<name>/RUSTSEC-*.md` with **TOML front matter** — not
  `.toml` files. A glob for `crates/*.toml` matches nothing and prints a clean
  repository. Assert the parsed count (currently ~1270) before believing a result.
- **Scan the previous release's lock first as a positive control.** A low number
  from an instrument never shown able to produce a high one is not a measurement.

### Current deferrals — accepted waits, not release blockers

Tracked at [noetl/ai-meta#406](https://github.com/noetl/ai-meta/issues/406). **Do not
hold a release on these.** Their causes are different and it matters which is which:

- **`quick-xml` ×2 (DoS)** — **not waiting on upstream.** The patch exists at
  `>= 0.41.0`, reachable only through `object_store` 0.14. That upgrade pulls
  `aws-lc-rs` in beside the existing `ring`, leaving rustls with two registered
  `CryptoProvider`s and no default; five TLS tests fail at **runtime**, not
  compile time. What is missing is a decision about **which crypto implementation
  ships in the wheel** — install a process-wide default, or drop one backend.
  That is a real change to the artifact and wants its own measurement.

  Exposure meanwhile: DoS on untrusted XML input, and NoETL parses XML only in
  `object_store`'s GCS/S3 response handling, against responses from Google and
  AWS.
- **`rsa` (RUSTSEC-2023-0071, Marvin)** — **genuinely upstream.** `patched = []`;
  no fixed release exists and the upstream mitigation would be a rewrite of the
  decryption path. Timing sidechannel, transitive dependency. Nothing to do but
  wait.

So a scan of a current published lock reads **3**, and 3 is the expected number
until one of the two causes above changes. A release is not "clean at 0" — it is
clean at 3 with those three named.

## Choosing a version

The package version is independent of the embedded CLI version, so pick it from
what changed in the **package**:

- patch — a rebuild carrying new upstream crate versions (5.1.0 → 5.1.1).
- minor — the embedded CLI moves a major line while the package's own API is
  unchanged (5.0.0 → 5.1.0, CLI 4.21.0 → 5.0.1).
- major — the package's own API or entry points change.

Bump `packaging/pypi/pyproject.toml` **and** `packaging/pypi/Cargo.toml` together,
then tag `pypi-v<version>`.

## Related

- [cli wiki: continuous integration](https://github.com/noetl/cli/wiki/continuous-integration)
  — the Rust side, including the `.deb` pipeline.
- [ai-meta: Continuous Integration](https://github.com/noetl/ai-meta/wiki/Continuous-Integration)
  — fleet-wide gate status and the advisory arc.
- [noetl/ai-meta#395](https://github.com/noetl/ai-meta/issues/395) — the release
  that made the lock true of the artifact.

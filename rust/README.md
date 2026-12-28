# Rust SDK replay corpus

This corpus contains original workflow histories from the published Rust SDK
`temporalio-sdk` 1.4.0, running on Core 0.13.0. The producing release is
`v1.4.0`, commit `7b3b3f47bfa49240a5bb07ed328ab277860ad3f6`.
Counts, test-instance coverage, publication decisions and independent strict
replay outcomes are recorded in `counts.json`, `coverage.json` and
`validation.json`.

Histories were captured against real local Temporal CLI servers using the
release's original workflows and test drivers. Only explicit collection plumbing
was backported. The exact capture declarations, replay factories and supporting
tooling are published on
[`history-corpus/rust-v1.4.0-source`](https://github.com/temporalio/sdk-rust/tree/history-corpus/rust-v1.4.0-source),
commit `1cc0b7d8305e61b63116ccff197b02856d371bf7`.
The manifests distinguish that factory revision from the producing release.

## Replay

Use Git, rustup with Rust 1.100, `protoc`, a native linker and a POSIX host.
Replay compiles and executes recorded workflow sources: use only reviewed,
trusted source and corpus revisions.

```sh
git clone https://github.com/temporalio/sdk-rust.git sdk-rust
git clone https://github.com/temporalio/sdk-history-corpus.git sdk-history-corpus
cd sdk-rust
git fetch origin history-corpus/rust-v1.4.0-source refs/tags/v1.4.0 main
git checkout --detach 1cc0b7d8305e61b63116ccff197b02856d371bf7

# Select the reviewed corpus commit before running executable source.
CORPUS_REVISION='REPLACE_WITH_REVIEWED_FULL_CORPUS_COMMIT'
git -C ../sdk-history-corpus checkout --detach "$CORPUS_REVISION"
(cd ../sdk-history-corpus/rust && shasum -a 256 -c SHA256SUMS)

CARGO_BUILD_JOBS=2 cargo history-corpus \
  --native-build-dir "$PWD/build/history-corpus/producer-replay" \
  replay ../sdk-history-corpus/rust \
  --runtime 7b3b3f47bfa49240a5bb07ed328ab277860ad3f6 \
  --report build/history-corpus/producer-replay.json

CARGO_BUILD_JOBS=2 cargo history-corpus \
  --native-build-dir "$PWD/build/history-corpus/current-replay" \
  replay ../sdk-history-corpus/rust \
  --runtime 29821a4fe8aefe80cc32b404852cb4f3bdd45afa \
  --report build/history-corpus/current-replay.json
```

The second runtime is the committed development SDK used for this snapshot's
current-runtime validation. To test a newer SDK, fetch its exact commit and pass
that full SHA instead. Use a separate native build directory for each runtime.

The launcher checks immutable source and factory hashes, reconstructs the
original supporting items and configuration, and uses each runtime's committed
dependency lockfile. It invokes the canonical `cargo integ-test` runner in
replay-only mode, with a 180-second process-group watchdog per execution.
No server, capture, expected-failure policy or broad skip is part of replay.
Missing sources, checksum mismatches, compilation errors and replay failures
return a failing status.

## Immutable files and provenance

Each case is stored as:

```text
1.4.0/<sha256-of-manifest-bytes-followed-by-history-bytes>/
  manifest.json
  history.json
```

`history.json` uses the producing SDK's native serde history representation.
Do not convert it to a different JSON convention. Event fields, payload bytes,
SDK flags, control markers, concrete workflow/run IDs and successor/child links
are preserved. A workflow need not have completed successfully for its history
to be replayable; eligible open prefixes are retained as well.

`SHA256SUMS` covers published case and metadata files. Portable validation receipts
identify the exact case bytes, producing and current runtime revisions, and
separate strict outcomes. Private raw build reports remain outside this
repository. Their checksums in the portable receipt are provenance, not a
replacement for the rerunnable commands above.

## Collection and retention

From the pinned tooling checkout:

```sh
CARGO_BUILD_JOBS=2 cargo history-corpus \
  --native-build-dir "$PWD/build/history-corpus/fresh-producer" \
  capture --release v1.4.0 --output build/history-corpus/fresh
```

Use repeated `--recipe` flags for independent bounded batches. Each enrolled
definition runs all its original parameter instances. Capture follows concrete
child and successor runs, and excludes histories with no completed workflow
task. Retain fresh cases until both strict replay checks have succeeded.

This import conservatively retains distinct eligible original recordings.
No semantic comparator, history normalization or unpublished binary is required.
Any exact-byte overlaps and omissions are reported separately in the metadata;
different parameter variants are not silently collapsed.

This is not exhaustive SDK or Core coverage. Core-only manual command drivers,
synthetic/mock histories, heavy tests, cloud targets and time-skipping are not
language-workflow captures. Fixtures still needing phase-aware factories or
additional configuration remain explicit gaps in `coverage.json`. No older
release or development-produced history is attributed to SDK 1.4.0.

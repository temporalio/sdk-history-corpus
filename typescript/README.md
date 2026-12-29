# TypeScript replay corpus

Temporal workflow histories produced by the published TypeScript SDK
`v1.28.0`, using the release's original tests, workflows, Core and frozen
dependencies. The corpus contains 453 representative histories and five payload
sidecar files. No development histories or replacement workflows are included.

## Sources and coverage

- SDK release: [`6f38a51a`](https://github.com/temporalio/sdk-typescript/tree/6f38a51a0b3cea6eb412bf392644522c1607e49a).
- Original release sources with opt-in capture hooks and explicit replay factories:
  [`61c89c38`](https://github.com/temporalio/sdk-typescript/tree/61c89c38b5819a64fe8a1194a6beabdfba0006c3).
  The durable branch and exact expected commit are recorded in [sources.json](sources.json)
  and have been independently fetched and verified from the public repository.
- Toolchain, original lock checksums, Core/native identity, environment and coverage
  counts: [releases/1.28.0.json](releases/1.28.0.json).

365 release registration sites expanded to 372 passing AVA instances across
41 test files, producing 514 fresh histories. One registration is in the original
runtime-inactive no-promiseHooks/Bun branch; four development-only registrations
are absent from this release. Executions without a completed workflow task were
omitted. This is the complete release-eligible selection of the recorded opt-ins,
not a sample or an older-release matrix.

Coverage includes parametrized cancellation and local activities, plain and
byte-skewer worker profiles, updates, signals, children and successors, event
groups, Nexus callers, SDK flags, metadata, type information, isolation, explicit
protobuf/interceptor configurations, and in-memory payload storage. No S3/GCS,
secret-bearing test or time-skipping server is used.

## Build and reproduce capture

Use Node 24.14.0, pnpm 10.27.0, Rust 1.100.0 and protoc 29.3.

```sh
git clone https://github.com/temporalio/sdk-typescript.git sdk-typescript
cd sdk-typescript
git fetch origin refs/heads/history-corpus/v1.28.0-full-61c89c38
test "$(git rev-parse FETCH_HEAD)" = 61c89c38b5819a64fe8a1194a6beabdfba0006c3
git checkout --detach 61c89c38b5819a64fe8a1194a6beabdfba0006c3
git submodule update --init --recursive
pnpm install --frozen-lockfile
(cd packages/core-bridge && RUSTUP_TOOLCHAIN=1.100 cargo metadata --locked --format-version 1 > /dev/null)
CARGO_BUILD_JOBS=2 RUSTUP_TOOLCHAIN=1.100 npm_config_workspace_concurrency=1 pnpm build
git diff --exit-code -- pnpm-lock.yaml packages/core-bridge/Cargo.lock
sh /path/to/sdk-history-corpus/typescript/capture-1.28.0.sh
```

Capture starts the real local Temporal CLI server and preserves passing tests'
original histories. A rerun creates new workflow/run IDs, timestamps and bytes;
it does not reproduce the stored histories byte-for-byte.

## Strict replay using the published source

The published source's `pnpm history:replay` command accepts a directory containing
cases. Each manifest-hash directory here contains exactly one case. From the built
checkout above, replay every such directory in a separate ordinary AVA invocation:

```sh
(
  set -eu
  CORPUS=$(cd /path/to/sdk-history-corpus/typescript && pwd)
  CASES=$(mktemp)
  trap 'rm -f "$CASES"' EXIT
  find "$CORPUS/1.28.0" -mindepth 1 -maxdepth 1 -type d -print | LC_ALL=C sort > "$CASES"
  test "$(wc -l < "$CASES" | tr -d ' ')" = 453
  count=0
  while IFS= read -r case_root; do
    test "$(find "$case_root" -name manifest.json -print | wc -l | tr -d ' ')" = 1
    pnpm history:replay "$case_root" --role producing
    count=$((count + 1))
  done < "$CASES"
  test "$count" = 453
)
```

Any failed case stops the loop and fails the command. One process per case bounds
the original source-map WASM allocator's retained memory without updating the
release's dependencies. This clean-checkout invocation was checked on an ordinary
case and a storage-bearing case. Full producing/current validation of all
514 fresh and 453 stored histories used the separate bounded-batch launcher;
those receipts are distinct from the two published-command checks.

To replay with another built SDK, use the same published launcher and add
`--runtime-root /absolute/path/to/the/built/sdk --role current` in place of
`--role producing`. Workflow, converter, interceptor and schema sources remain
pinned to the recorded commit; SDK imports resolve to the chosen runtime.
That runtime must support the repository's replay entry point.

## Publication rules

Before publication, 68 histories had their machine-local SDK checkout prefix
replaced with `/sdk-typescript/` in recorded failure `stackTrace` strings only.
The corresponding history and manifest checksums and directory names were
updated. All other history data, storage claims and sidecar bytes were
preserved. The five sidecar files restore seven storage claims. Every retained
history passed strict replay on both producing and current SDKs after this
change.

Before path sanitization, shared `core-history fingerprint` comparison retained
453 representatives and identified 61 aliases from the fresh 514-case set.
Matching history fingerprints
alone do not authorize aliases across different configurations. Five
storage-bearing cases remain conservatively retained because their alias identity
is unproven, despite verified storage restoration and successful replay.
No case is accepted through an expected-failure or skip policy.

Downstream SDK CI should pin a reviewed immutable corpus commit and replay only
`typescript/` with its SDK under test. Updating that pin is a separate SDK change;
this corpus does not perform live history export in downstream CI.

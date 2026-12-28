# Ruby replay corpus

Real local Temporal-server histories produced by the published Ruby **1.13.0**
gem, using that release's original test/workflow bodies and explicitly
test-owned replay factories. SDK PR CI replays only; collection belongs to
release automation.

## Immutable identities

- Producing SDK release: `589625e38f1c98f6ed6c0d4e1bbaab60f87caf58` (`v1.13.0`).
- Original released tests/workflows plus collection/factory plumbing:
  `5d22a1780701ad0ac27cb588027a879567367ff2`.
- Public SDK source ref:
  `refs/heads/history-corpus-source/1.13.0-5d22a1780701ad0ac27cb588027a879567367ff2`.
- The producing package, native bridge, Ruby/dependency versions and original
  Go fixture inputs are recorded in `runtime-pins.json` and individual manifests.
- Current-checkout validation used a freshly compiled native bridge with the
  repository-pinned Core `7b3b3f47bfa49240a5bb07ed328ab277860ad3f6`,
  Ruby 4.0.1 and Rust 1.100. See `validation/current-runtime.json` for exact
  loaded paths, SDK revision and native checksum.

The producing release and collection-source commits are different identities.
No newer workflow body was recorded under an older SDK label.

## Test-owned replay configuration

Each manifest directly names a public zero-argument class method, such as
`WorkerWorkflowTest.replay_payload_codec`. That method lives with its test
suite and constructs the complete `WorkflowReplayer`: workflows, converters,
interceptors, plugins, storage and other options.

Tests explicitly choose sharing by naming the same factory. Mutable replay
configuration is constructed afresh. There is no central profile switch,
duplicated enrollment workflow list, generated `HistoryFactories` adapter or
legacy-reference compatibility path.

The replay harness fetches the exact committed SDK source and invokes only
factories registered by its test declarations. Histories, manifests and
payload sidecars are retained as their original recorded bytes.

## Coverage and validation

| Measurement | Count |
|---|---:|
| Selected original released test methods | 193 |
| Minitest instances, including fiber variants | 197 |
| Passing capture assertions | 1,463 |
| Methods contributing durable histories | 188 |
| Distinct workflow-start input combinations | 782 |
| Fresh original histories | 847 |
| Strict producing-gem replay passes | 847 |
| Strict freshly-built current-SDK replay passes | 847 |
| Proven structural duplicates | 552 |
| Retained original histories | 295 |
| Unresolved comparisons | 0 |

The 193 methods are the complete available enrolled selection for this released
source. One current-main Nexus storage method was renamed after v1.13.0; its new
name is unavailable in the release and is not enrolled there. Five selected
methods produce no retained durable execution; executions without a completed
workflow task are omitted.

Input combinations are unique `(test method, workflow type, encoded start
input)` tuples, not a count of independently authored tests. Children and
successor runs have separate histories. Most fan-out volume comes from the
original 500-child test; comparison reduces its equivalent children while
preserving the parent fan-out.

All 847 fresh histories passed complete clean replay sessions on both runtimes
before deduplication. Every one of the exact 295 retained copies then passed
again on both runtimes, with no skips, errors, timeouts, failure exceptions or
acceptance whitelist. The shared Core comparator checksum and conservative
complete-source/factory/configuration gate are recorded in
`validation/deduplication.json`.

`index.json` enumerates every case file and checksum. There are 295 histories,
295 manifests and 111 payload sidecars. `validation/eligibility.json` binds
strict receipts to those exact bytes. The scoped privacy scan found no matching
credential, private-key or cloud-endpoint patterns; its limits are documented
in `validation/privacy.json`.

## Replay

Use the SDK history tooling from the coordinated sdk-ruby change, build the
actual SDK under test, then run from `sdk-ruby/temporalio/`:

```sh
bundle install
RUSTUP_TOOLCHAIN=1.100 bundle exec rake compile
ruby test/history/approved.rb check ../../sdk-history-corpus/ruby
ruby test/history/approved.rb fetch-sources ../../sdk-history-corpus/ruby
TEMPORAL_HISTORY_REPLAY_STRICT=1 \
  bundle exec ruby -Ilib test/history/replay.rb ../../sdk-history-corpus/ruby
```

For producing-runtime validation, activate the published `temporalio` 1.13.0
platform gem instead of checkout `lib/`, set
`TEMPORAL_HISTORY_REPLAY_SDK_VERSION=1.13.0`, and use its isolated `GEM_HOME`.
The historical factory implementation still comes from the exact recorded
source commit, not from current SDK tests.

```sh
GEM_HOME=/path/to/isolated-gems \
TEMPORAL_HISTORY_REPLAY_SDK_VERSION=1.13.0 \
TEMPORAL_HISTORY_REPLAY_STRICT=1 \
  ruby test/history/replay.rb ../../sdk-history-corpus/ruby
```

## Reproduce collection

Fetch the public recorded SDK source ref and extract its `temporalio/` source
tree into an empty workspace directory. At its root, write `source.json`:

```sh
git fetch https://github.com/temporalio/sdk-ruby.git \
  refs/heads/history-corpus-source/1.13.0-5d22a1780701ad0ac27cb588027a879567367ff2
mkdir -p /path/to/source
git archive 5d22a1780701ad0ac27cb588027a879567367ff2 temporalio \
  | tar -xf - -C /path/to/source
```

```json
{"release":"v1.13.0","sdk_release_revision":"589625e38f1c98f6ed6c0d4e1bbaab60f87caf58","source_revision":"5d22a1780701ad0ac27cb588027a879567367ff2"}
```

With the published 1.13.0 gem and recorded dependencies installed in an isolated
gem directory, run from the SDK Git checkout's `temporalio/` directory after
fetching the exact source ref. The launcher loads tests/factories from the
snapshot but uses the Git checkout to verify their recorded commit:

```sh
GEM_HOME=/path/to/isolated-gems \
TEMPORAL_TEST_HISTORY_DIR=/path/to/fresh \
  ruby test/history/release_test.rb 1.13.0 /path/to/source \
    --history-only --seed=73 --verbose
```

Use real `start_local` servers and automatically assigned loopback ports.
The original Go helper builds pinned fixture inputs unless supplied with the
matching checksum-verified original executable/provenance. Cloud, time-skipping,
in-memory servers and S3/GCS are not collection substitutes.

Fresh IDs and server scheduling vary, so reproduction need not produce
byte-identical recordings or identical counts. Strictly replay all fresh cases,
deduplicate using the shared comparator, and replay the exact retained set.
Future release additions are append-only proposals. After corpus review and
merge, update the SDK's approved corpus pin separately; never pin an unmerged
corpus head or a local stand-in.

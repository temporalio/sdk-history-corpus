# Ruby history corpus — SDK 1.13.0

This initial Ruby snapshot contains **281 original histories**, **281 original
manifests**, and **105 serialized payload sidecars**. Only the latest stable
published Ruby SDK, **1.13.0**, produced these cases. Upstream GitHub and
RubyGems both identified that release when collection was verified.

## Immutable identities

- Release tag: `v1.13.0`
- Release commit: `589625e38f1c98f6ed6c0d4e1bbaab60f87caf58`
- Original test/workflow sources plus collection annotations:
  `93341411e64ad14044af84af6969ffea34c9339d`
- Required durable source ref:
  `refs/heads/history-corpus-source/1.13.0-93341411e64ad14044af84af6969ffea34c9339d`
- SDK source repository: `https://github.com/temporalio/sdk-ruby.git`
- Capture Ruby: `4.0.1`, `arm64-darwin24`
- Published gem SHA-256:
  `b577de2f4c7dcfc97c4e3f6ae4c99926965e1f053ae14376dd9de0996fb9a383`
- Loaded native bridge SHA-256:
  `4a2c53d0ec9f46704f147a19b3196407d8224d5d4f55363d8d6a20ec0666b339`

`runtime-pins.json` records capture dependency versions and original fixture
checksums. `index.json` binds every case file and identifies the source ref.
The source commit is a direct child of the release commit. Collection changed
only method headers and test plumbing; original tagged method-body bytes and
workflow implementations were preserved.

The exact SDK source ref is published in `temporalio/sdk-ruby`. The separate
SDK CI change can pin a reviewed corpus commit once this corpus is merged.

## Selection and validation

The original released test selection passed **198 Minitest instances**, drawn
from **194 test methods**, with **1,469 assertions**, no failures/errors/skips,
and **849 fresh histories** on real local Temporal CLI servers.

- **830** histories belonged to complete clean replay sessions.
- **19** were excluded from this initial snapshot after session timeouts or
  incomplete validation following cleanup `EPERM`.
- Shared Core structural comparison proved **549 duplicates** among the 830
  candidates, retaining **281**, with **zero unresolved comparisons**.
- The exact retained 281 were replayed again strictly on the producing gem and
  current-checkout Ruby sources in a new shallow clean clone.
- Both exact-set runs passed, without nondurable-prefix skips or exceptions.

Current SDK implementation/native inputs match the release: all 245 Ruby
implementation files are byte-identical to the published gem, and the SDK
implementation/native-build Git paths are unchanged from the release. Local
current-source validation used those checkout files with the checksum-matching
released native bridge; it did not claim a fresh native build. SDK CI builds
the actual current checkout before replay.

`validation/` contains the two exact-set replay reports. Diagnostic sessions
are excluded from this corpus, not accepted as replay failures. No older SDK
case or prior recording was used to fill coverage. Published histories,
manifests, and sidecars are unchanged from the recorded cases.

## Replay from a clean checkout

The published source branch contains the release's replay harness and factories.
From a clean checkout:

```sh
git clone --recurse-submodules https://github.com/temporalio/sdk-ruby.git
git clone https://github.com/temporalio/sdk-history-corpus.git
git -C sdk-history-corpus checkout CORPUS_COMMIT_SHA
git -C sdk-ruby fetch origin refs/heads/history-corpus-source/1.13.0-93341411e64ad14044af84af6969ffea34c9339d
git -C sdk-ruby checkout --detach 93341411e64ad14044af84af6969ffea34c9339d
cd sdk-ruby/temporalio
bundle install
bundle exec rake compile
TEMPORAL_HISTORY_REPLAY_STRICT=1 \
  bundle exec ruby -Ilib test/history/replay.rb ../../sdk-history-corpus/ruby
```

The separate SDK CI change adds index validation and fetches the pinned source
before replaying with the SDK under test.

For producing-runtime replay, activate the published `temporalio` 1.13.0 gem
instead of loading checkout `lib/`, and set
`TEMPORAL_HISTORY_REPLAY_SDK_VERSION=1.13.0`. The original factory source is
still resolved from its pinned Git commit.

## Reproduce collection

Use the recorded source snapshot, Ruby 4.0.1, its original Go 1.25.0 fixture
inputs, and the versions in `runtime-pins.json`. Install dependencies in an
isolated gem directory; do not substitute the checkout SDK for the producing
gem. A normal native checkout build is not needed for release-gem capture.

```sh
git fetch https://github.com/temporalio/sdk-ruby.git \
  refs/heads/history-corpus-source/1.13.0-93341411e64ad14044af84af6969ffea34c9339d
git archive FETCH_HEAD temporalio | tar -x -C /path/to/released-source
```

Write `source.json` at `/path/to/released-source` with:

```json
{"release":"v1.13.0","sdk_release_revision":"589625e38f1c98f6ed6c0d4e1bbaab60f87caf58","source_revision":"93341411e64ad14044af84af6969ffea34c9339d"}
```

Then, from the SDK checkout's `temporalio/`:

```sh
GEM_HOME=/path/to/isolated-gems \
TEMPORAL_TEST_HISTORY_DIR=/path/to/fresh \
  ruby test/history/release_test.rb 1.13.0 /path/to/released-source \
    --history-only --seed=73 --verbose
GEM_HOME=/path/to/isolated-gems \
TEMPORAL_HISTORY_REPLAY_SDK_VERSION=1.13.0 \
TEMPORAL_HISTORY_REPLAY_STRICT=1 \
TEMPORAL_HISTORY_REPLAY_REPORT=/path/to/fresh-replay.json \
  ruby test/history/replay.rb /path/to/fresh
```

The original Go helper builds its pinned fixture on first use unless supplied
with the checksum-verified original fixture path/provenance. Use automatic
loopback ports; Cloud, time skipping, in-memory servers and S3/GCS are not
collection substitutes.

Publish only complete clean sessions, then run the shared prebuilt
`core-history` comparator through `test/history/dedup.rb` with checksum-bound
replay receipts. Copy each retained case directory unchanged and strictly replay
that exact candidate set again. Test-generated IDs, event timing and server
scheduling vary, so reproducing the procedure does not imply byte-identical
recordings or identical raw counts.

# Python replay corpus

This directory contains Temporal workflow histories exported by the Python SDK
test suite. Replaying them with another SDK version checks that the SDK can
still execute the recorded workflows without nondeterminism.

Each case contains an original history and a manifest identifying the workflow
test sources and replay configuration needed to interpret it. Some cases also
contain external-storage payloads. A history may describe a completed execution
or an open execution prefix; replay checks only the recorded portion.

## Contents

| Producing SDK | Replay cases | Test definitions represented |
|---|---:|---:|
| 1.37.0 | 633 | 326 |
| 1.36.1 | 737 | 460 |
| 1.34.0 | 489 | 296 |
| 1.30.0 | 591 | 357 |
| **Total** | **2,450** | |

Counts describe retained cases and their producing SDKs, not every test run or
SDK version that can produce an equivalent history.

- Histories come from local-server test runs; time-skipping histories are not
  retained.
- The 1.37.0 cases were generated with the published SDK wheel on CPython 3.11.
- Each release uses its own test and workflow implementations, with collection
  tooling and compatible replay factories backported as needed.
- External-storage capture supports the tests' in-memory drivers, not S3 or GCS.

### Deduplication

Keep one representative when workflow code and its test-code dependencies,
replay configuration dependencies, and normalized history structure match.
The same equivalence rule applies within and across producing SDK versions;
version, source commit, and test name alone do not justify separate cases.

Application payload values and incidental SDK/build metadata do not distinguish
cases. Payload formats, SDK flags, control markers, and storage representation
do. Preserve the representative's original history, payload bytes, and provenance;
normalization is for comparison, not rewriting recordings.

The SDK collector conservatively compares factory source and dependencies.
Unresolved dependencies and meaningful configuration differences retain separate
cases. Factory refactoring can prevent an automatic match even if its behavior
is unchanged; do not assume differently named factories are equivalent without
reviewing their implementations and checking replay.

When consolidating existing equivalents, prefer the oldest producing SDK, then
the lexicographically first case path. New collection runs should keep an existing
representative rather than replace it with a newer recording.

## Replay

Use a Python SDK checkout with the experimental `tests.history.replay` tool and
its test dependencies installed. That checkout must contain the SDK commits
referenced by the manifests' `source_revision` fields; fetch the corresponding
branches from `temporalio/sdk-python` before replaying.

The 1.37.0 sources are on `history-corpus-sdk-1.37.0`. The older release collection
overlays are on `history-corpus-sample-1.36.1`, `history-corpus-sample-1.34.0`, and
`history-corpus-sample-1.30.0` in that repository. Their exact commit IDs are
recorded in each case's manifest.

From a full `temporalio/sdk-python` clone:

```sh
git fetch origin history-corpus-sdk-1.37.0 history-corpus-sample-1.36.1 \
  history-corpus-sample-1.34.0 history-corpus-sample-1.30.0
uv run python -m tests.history.replay /path/to/sdk-history-corpus/python --jobs 8
```

The runner loads the producing test sources from their recorded commits and
replays using the SDK installed in the current environment. Replay executes
those test sources; use a trusted corpus and isolated environment.

### Compatibility and failures

Replay compatibility depends on both the installed SDK and the Python runtime.
Timing-sensitive histories can replay differently across Python versions, and
older test sources can import APIs removed from newer SDKs, such as
`temporalio.nexus.TemporalStartOperationContext`. Sandbox restrictions may also
change, including restrictions on `asyncio.as_completed`.

Distinguish source-loading failures from workflow nondeterminism when diagnosing
a run. Not every case passes on every SDK/Python combination. Keep any known
failure exceptions explicit and scoped to the case, runtime, and expected error;
do not silently skip failures.

## Layout

```text
<sdk-version>/<recipe-hash>/<history-fingerprint>/
  manifest.json
  history.json
  payloads/<sha256>.payload  # optional
```

The recipe identifies the producing SDK, parametrized test, replay factory,
environment, source commit, and normalization version. The history fingerprint
normalizes incidental fields for deduplication, without altering the saved
history. Archived storage checksums also contribute to the fingerprint.

The manifest records the readable recipe fields and any storage index.
Payload files preserve the exact serialized protobuf bytes. Replay preloads the
configured in-memory drivers under the original keys before each case.

Keep published cases immutable. Append new cases and keep collection reports
separate from their manifests.

## Adding cases

Use the SDK's history-export tooling to collect histories with the producing SDK
and that release's workflow/test implementations. Validate new histories by replay,
then compare them against this corpus using the SDK's structural deduplication
tooling before publication.

Retain a new case when it adds a distinct implementation, replay configuration,
or history structure, or when equivalence cannot be resolved confidently. Do not
modify an existing case's manifest to attribute it to a newer SDK. Keep collection
counts, pruning statistics, and one-off validation results in PR descriptions or
CI artifacts rather than in case manifests.

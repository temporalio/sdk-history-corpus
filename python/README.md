# Python replay corpus

This directory contains histories exported by the Python SDK test suite.

## Contents

| Producing SDK | Replay cases | Test definitions represented |
|---|---:|---:|
| 1.37.0 development | 967 | 552 |
| 1.36.1 | 797 | 489 |
| 1.34.0 | 702 | 441 |
| 1.30.0 | 633 | 381 |
| **Total** | **3,099** | |

Older-version entries passed replay on both their producing SDK and the candidate
SDK. They use the release's original test and workflow bodies, with collection
plumbing and compatible replay factories backported. The sample targets tests
represented in the development corpus; tests that did not exist in a release
cannot contribute histories.

The initial development corpus contains 967 cases produced by SDK `1.37.0`:
552 test definitions, 730 parametrized test IDs, and 353 workflow type names.
There are 858 closed executions and 109 open prefixes; 33 cases include archived
in-memory storage payloads. These cases accumulated across six test-source commits,
rather than one full-suite run.

All 967 cases passed replay on the candidate SDK with eight processes.
S3/GCS payload capture is not included.

### Older-version limitations

The collection runs completed 686 passing cases and one skip on 1.36.1,
570 passing cases on 1.34.0, and 503 passing cases on 1.30.0.
Only histories that subsequently passed both replay checks are retained:

- The old `test_temporal_operation` module references
  `temporalio.nexus.TemporalStartOperationContext`, which the candidate SDK no
  longer exposes. This prevents loading 92, 36, and 25 histories respectively.
- One sandbox test per release deliberately calls `asyncio.as_completed`, which
  the candidate SDK now rejects.
- Backported factory registration gaps exclude one additional history on 1.34.0
  and two on 1.30.0.

Parameter-specific configurations and other incompatible factory symbols were
not backported in this sample. Sampling of 1.20.0 and 1.10.0 was stopped after
encountering older test/dependency and shutdown issues; neither is included.

## Replay

Use a Python SDK checkout with the experimental `tests.history.replay` tool and
its test dependencies installed. That checkout must contain the SDK commits
referenced by the manifests' `source_revision` fields; fetch the corresponding
branches from `temporalio/sdk-python` before replaying.

The development sources are on `history-replay-corpus`. The release collection
overlays are on `history-corpus-sample-1.36.1`, `history-corpus-sample-1.34.0`, and
`history-corpus-sample-1.30.0` in that repository. Their exact commit IDs are
recorded in each case's manifest.

From a full `temporalio/sdk-python` clone:

```sh
git fetch origin history-replay-corpus history-corpus-sample-1.36.1 \
  history-corpus-sample-1.34.0 history-corpus-sample-1.30.0
uv run python -m tests.history.replay /path/to/sdk-history-corpus/python --jobs 8
```

The runner loads the producing test sources from their recorded commits and
replays using the SDK installed in the current environment. Replay executes
those test sources; use a trusted corpus and isolated environment.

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

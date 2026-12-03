# Python replay corpus

This directory contains histories exported by the Python SDK test suite.

## Contents

| Producing SDK | Replay cases | Test definitions represented |
|---|---:|---:|
| 1.37.0 (released wheel) | 633 | 326 |
| 1.36.1 | 737 | 460 |
| 1.34.0 | 489 | 296 |
| 1.30.0 | 591 | 357 |
| **Total** | **2,450** | |

Older-version entries passed replay on both their producing SDK and the candidate
SDK. They use the release's original test and workflow bodies, with collection
plumbing and compatible replay factories backported. The sample targets tests
represented in the original development inventory; tests absent from a release
cannot contribute histories.

The original `1.37.0` collection produced **947 histories generated with the
published 1.37.0 wheel on CPython 3.11**, not a development build:

- Local-server histories only; time-skipping histories are not retained.
- 548 test definitions, 723 parametrized test IDs, and 350 workflow type names.
- 837 closed executions and 110 open prefixes.
- 33 cases with archived in-memory payloads; S3/GCS capture is not included.

All 947 histories passed strict replay with their producing wheel. Collection
ran the release's tests with collection tooling backported onto the `1.37.0` tag.
The SDK implementation, dependency lock, and existing test/workflow bodies were
not forward-ported from development.

The source commit is `a3c4d6b5a54c679ba25ea105bcfe87e83ccc99cf`, available on
`sdk-python` branch `history-corpus-sdk-1.37.0`. Fetch it before replay:

```sh
git fetch origin history-corpus-sdk-1.37.0
```

This replaces the earlier, unmerged development snapshot. Its original recordings
remain in the preceding Git commits, rather than the active release corpus.

### Deduplication

The initial 3,079-case collection was pruned to 2,450 cases, keeping the oldest
producing SDK for equivalent cases (then the lexicographically first case path).
Of the 629 removed cases, 625 were redundant under the SDK collector's structural
equivalence policy. Four additional cases were redundant after treating three
inspected, otherwise identical plugin replay factories as equivalent despite
their different function names.

Equivalence requires matching workflow code and its test-code dependencies,
replay configuration dependencies, and normalized history structure. Application
payload values and incidental SDK/build metadata do not distinguish cases;
payload formats, SDK flags, control markers, and storage representation do.
Unresolved dependencies and meaningful factory/configuration differences retain
separate cases. The same rule applies within and across producing versions.

Every removed history passed cross-replay using its retained representative's
source revision and factory with the candidate SDK on CPython 3.13. Retained
files are byte-for-byte unchanged; removed recordings remain available in Git
history. The counts above describe retained provenance, not the full set of tests
originally collected.

All retained cases passed replay in at least one of two environments: 2,442
passed with the published 1.37.0 wheel on CPython 3.11, and the remaining eight
passed with the candidate SDK on CPython 3.13. Neither environment passed the
entire corpus alone: older timing-sensitive recordings differ on CPython 3.11,
while the candidate SDK has released Nexus source-import incompatibilities and
CPython 3.13 differs from some 3.11 recordings.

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

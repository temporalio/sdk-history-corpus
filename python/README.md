# Python replay corpus

This directory contains histories exported by the Python SDK test suite.

## Contents

The `1.37.0` corpus contains **947 histories generated with the published
1.37.0 wheel on CPython 3.11**, not a development build:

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

## Replay

Use a Python SDK checkout with the experimental `tests.history.replay` tool and
its test dependencies installed. That checkout must contain the SDK commits
referenced by the manifests' `source_revision` fields; fetch the corresponding
branches from `temporalio/sdk-python` before replaying.

From a full `temporalio/sdk-python` clone:

```sh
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

# Python replay corpus

This directory contains histories exported by the Python SDK test suite.

## Contents

The initial development corpus contains 967 cases produced by SDK `1.37.0`:
552 test definitions, 730 parametrized test IDs, and 353 workflow type names.
There are 858 closed executions and 109 open prefixes; 33 cases include archived
in-memory storage payloads. These cases accumulated across six test-source commits,
rather than one full-suite run.

All 967 cases passed replay on the candidate SDK with eight processes.
[Collection and validation metadata](reports/development.json) records the source
commits and results. S3/GCS payload capture is not included.

## Replay

Use a Python SDK checkout with the experimental `tests.history.replay` tool and
its test dependencies installed. The Git bundle supplies the otherwise unpublished
test-source commits referenced by the manifests.

From a full `temporalio/sdk-python` clone:

```sh
git fetch /path/to/sdk-history-corpus/python/sdk-test-sources.bundle \
  'refs/corpus/python/*:refs/corpus/python/*'
uv run python -m tests.history.replay /path/to/sdk-history-corpus/python --jobs 8
```

Fetching the bundle does not switch branches or change the installed SDK.
The runner loads the producing test sources from their recorded commits and
replays using the SDK installed in the current environment. Replay executes
those test sources; use a trusted corpus and isolated environment.

The bundle is incremental and requires SDK commit
`83f91fdfc1a08279f7298788ea15617374a43989`, included in release `1.37.0` ancestry.
Run `git bundle verify /path/to/sdk-test-sources.bundle` to check prerequisites.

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

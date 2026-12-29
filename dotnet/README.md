# .NET replay corpus

This directory contains **321 original histories produced by the published
Temporalio 1.23.0 NuGet packages**, including the release's native bridge.
Test/workflow implementations come from release tag `1.23.0`, commit
`cf7091b0bc1514ee1a57961bc25cd5ac4c10603d`. Current SDK workflows are not substituted.

| Producing SDK | Retained histories | Workflow types | Open prefixes |
|---|---:|---:|---:|
| 1.23.0 | 321 | 127 | 35 |

The retained cases represent 207 test definitions and 215 parametrized test
identities. They include nine in-memory storage indexes and 19 unchanged
serialized payload sidecars. Histories preserve their original storage references.
No S3, GCS, cloud credentials, or remote server is required.

Coverage includes workflow commands, activities, children and successor runs,
client operations, schedules, cancellation, converters, in-memory external
storage, Nexus query/update operations, Event Groups, worker tuning, and
Workflow Streams. Only real local-server recordings are retained.

## Source and runtime

Use .NET SDK **10.0.400** and Microsoft.NETCore.App **10.0.11**.
The recorded release-source harness is:

```text
repository: https://github.com/temporalio/sdk-dotnet.git
revision:   c44cad34c77661ebb72cff5d8870c86044e472e5
source ref: refs/heads/history-capture/1.23.0-c44cad34c776
```

The harness preserves original release test bodies, theory rows, workflow
implementations, fixtures, and compilation membership. Backports add opt-in
capture hooks, compatible factories, in-memory storage observation, and exact
released-package build configuration. Original compilation units and analyzers
remain enabled.

The recorded SDK source ref is published in `temporalio/sdk-dotnet`; fetching it
must resolve to the exact revision above. Never substitute current workflows or
include Git history, Git bundles, or producing binaries in this directory.

## Replay against the current SDK

Use a trusted full SDK checkout containing the corpus replay tooling and its
approved immutable corpus pin. Build the SDK under test through `dotnet test`,
then replay without exporting live histories:

```sh
git submodule update --init --recursive
dotnet test tests/Temporalio.Tests/Temporalio.Tests.csproj \
  --maxcpucount:1 -p:UseSharedCompilation=false \
  --filter 'FullyQualifiedName~Temporalio.Tests.History.HistoryCaptureTests'
git clone https://github.com/temporalio/sdk-history-corpus.git history-corpus
git -C history-corpus checkout APPROVED_IMMUTABLE_CORPUS_COMMIT
python3 scripts/history_ci.py fetch-sources history-corpus
python3 scripts/history_ci.py replay history-corpus \
  --runner tests/Temporalio.Tests/bin/Debug/net10.0/Temporalio.Tests.dll
```

The corpus checkout must match
`tests/Temporalio.Tests/History/corpus-pin.json`. An absent pin/corpus, changed
artifact, missing source, or loading/replay failure is an error, not a skip.
The launcher reconstructs the original recorded test assembly from its exact
sources and locked packages; SDK APIs bind to the current SDK under test.
Actual assembly hashes and MVIDs are reported, never forged to match capture.
Replay runs recorded factory code, so use only trusted sources.

## Reproduce the full capture from a clean checkout

```sh
git clone https://github.com/temporalio/sdk-dotnet.git producer
cd producer
git fetch origin history-capture/1.23.0-c44cad34c776
git checkout c44cad34c77661ebb72cff5d8870c86044e472e5
export TEMPORAL_TEST_HISTORY_DIR="$PWD/build/reproduced-history"
export TEMPORAL_HISTORY_EXPECT_SDK_VERSION=1.23.0
dotnet test tests/Temporalio.Tests/Temporalio.Tests.csproj \
  --maxcpucount:1 -p:UseSharedCompilation=false -p:RestoreLockedMode=true \
  --filter "$(cat /path/to/sdk-history-corpus/dotnet/capture-filter.txt)"
unset TEMPORAL_TEST_HISTORY_DIR
dotnet exec --fx-version 10.0.11 \
  tests/Temporalio.Tests/bin/Debug/net10.0/Temporalio.Tests.dll history-replay \
  "$PWD/build/reproduced-history" \
  "$PWD/tests/Temporalio.Tests/bin/Debug/net10.0/Temporalio.Tests.dll"
```

The filter covers **223 definitions / 233 original test instances**: every
reviewed baseline definition and all additional existing release opt-ins.
The fixture selects its own loopback port. Remove external-server overrides;
do not point capture at cloud/shared servers. New run IDs/timing differ, so
reproduction means original release behavior/configuration, not identical new bytes.

### Capture and publication accounting

The complete original test run passed all 233 instances. It observed 371
workflow executions, omitted 18 prefixes without completed workflow tasks, and
retained 353 raw histories. Fourteen test instances contributed no replayable
history: five only inspected schedule configuration; nine observed only
prefixes without completed workflow tasks. Per-instance details belong in the
capture/review artifacts, not rewritten case manifests.

Three raw histories intentionally do not enter this replay corpus:

- `WorkflowHandleTests.GetResultAsync_CanceledWithDetails_HasDetails(false)`
- `WorkflowHandleTests.GetResultAsync_CanceledWithDetails_HasDetails(true)`
- `ExternalStorageEndToEndTests.CancellationDetail_IsOffloadedAndRetrieved`

These original release tests manually complete a workflow task through
`TestUtils.CancelWithDetailsAsync`; their cancellation commands were not
generated by their registered workflow. Both producing and current SDK replay
reject them with `Complete workflow machine does not handle this event:
HistoryEvent(id: 5, WorkflowExecutionCanceled)`. Do not replace their original
bodies/workflows, add a general nondeterminism skip, or claim raw replay passes.
Fresh full-capture replay therefore exits nonzero for these exact cases.

The other **350 histories passed strict producing/current replay**. Publication
proved 29 structural/application/configuration duplicates and retained 321
unchanged representatives. Thirty source/configuration comparisons were
unresolved and conservatively retained. All 353 fresh histories and exact
per-case/error/checksum exclusions remain available in the capture review artifacts.

## Comparison and layout

Core determines structural history equivalence; the SDK compares reachable
application source and effective factory/configuration. Apply the same rule
irrespective of test identity, SDK label, or source commit. Preserve payload
formats, SDK feature flags, control markers, and storage representation.
Uncertainty retains cases. Never rewrite a history or payload to manufacture
equivalence; existing published representatives remain immutable.

```text
1.23.0.0/<recipe-sha256>/<history-sha256>/
  manifest.json
  history.json
  in-memory-storage.json    # when present
  storage/<sha256>.payload  # when present
```

`1.23.0.0` is the actual assembly version for package release 1.23.0.
`corpus.json` pins all included artifacts, source revisions, and runtime.

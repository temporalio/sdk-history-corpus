# Java and Kotlin replay corpus

The [1.42.0 corpus](1.42.0/README.md) contains 1,115 replay-eligible histories:
1,098 Java cases and 17 Kotlin cases. Each case represents a concrete workflow run,
not a workflow definition. Cases include workflows that failed or were canceled
when their histories remain valid replay inputs.

Each case contains:

- `manifest.json`: producing SDK, immutable replay-source pin, original capture
  provenance, test/factory identity, concrete execution, namespace, replay
  environment and checksums.
- `history.json`: complete history in Temporal's JSON representation.
- `history.pb`: the equivalent complete protobuf history, preserving payload bytes.

`case-index.json` identifies exactly the selected case directories and hashes all
three outgoing files. `sources.json` maps replay-source revisions to trusted
`temporalio/sdk-java` refs. No SDK source checkout, Git history, credentials or
compiled workflow bytecode is bundled.

Original recordings remain preserved outside this repository. Affected publication
copies replace only the private hostname component of protocol identities and
sticky task-queue names. Their manifests describe that transformation and retain
the original history checksums. Payloads and all other protocol values are
unchanged. See the release's [provenance notes](1.42.0/PROVENANCE.md).

Replay uses the historical workflow implementations and explicit factories from
the pinned SDK source, compiled with producing-release dependencies. Candidate
runtime dependencies must come from the candidate SDK, not the producer.
Compilation output is ephemeral: compile once per source revision and compatible
module/compiler settings, then reuse it across factories and runtime targets.

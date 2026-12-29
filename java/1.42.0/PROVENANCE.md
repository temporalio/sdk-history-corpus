# Recording and replay provenance

The producing SDK is published Java SDK **1.42.0**. Original tests and workflow
implementations were executed against a real local Temporal Server. Embedded and
time-skipping test-server recordings are not admitted. Each case names its test,
concrete workflow/run IDs, namespace, producing SDK and original capture commit.

The single `source_revision`,
`7a99b17551571ad025bc112d5cbf4b969d84f8b1`, is the fetchable replay-source pin.
The separate `capture_source_revision` preserves the actual original capture
commit. Consolidation did not recapture any history or substitute current
workflow logic. Source comparison checked the original workflow/test bodies,
fields, Kotlin factory files and effective factory configuration before repinning.
The old capture commits are provenance, not additional runtime fetch requirements.

Original recordings are unchanged and retained outside the published corpus.
Publication copies have one narrowly scoped privacy transformation: the private
hostname component in protocol identities, including nested failures, and sticky
task-queue names becomes `capture-host-001.invalid`. Distinct process identities
and queue suffixes remain distinct. No payloads, failure messages, stack traces,
execution IDs, SDK control fields or other protocol values are rewritten.
JSON/protobuf companions are checked for consistency. Original history hashes are
recorded in each affected manifest's `publication_transformations`; current hashes
and the case index identify publication bytes.

The root `release.json` resolves replay dependencies only. `capture-recipes/`
retains runner selections and options, all pinned to the consolidated source.
Future recordings must identify the source actually used to produce them.

No Git history, historical source archive, compiled workflow bytecode or prebuilt
replay application is included. Historical source is fetched from the documented
trusted SDK ref and compiled within the replay run.

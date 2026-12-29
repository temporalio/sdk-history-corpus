# Java/Kotlin 1.42.0

This release contains **1,115 concrete run histories: 1,098 Java and 17 Kotlin**.
They cover activities, retries and failures, timers, children, continue-as-new,
signals, queries, updates, cancellation, payload conversion, search attributes,
memo, worker behavior, Nexus, Workflow Streams and OpenTracing. This is a reviewed
replay selection, not a claim of complete SDK test-suite coverage. Raw capture and
replay failures are preserved separately and are not whitelisted into this corpus.

## Sources and provenance

All replay factories and historical workflow implementations come from the single
trusted SDK source ref `refs/heads/history-corpus/releases/1.42.0`, at immutable
commit `7a99b17551571ad025bc112d5cbf4b969d84f8b1`.
It is one capture/factory-plumbing commit directly atop original release
`v1.42.0`, `9fb5bfc614a3aec043e6a704c2fc99421834b6d0`.

Each manifest's `source_revision` is the replay-source fetch requirement.
`capture_source_revision` records the original commit that actually produced the
recording; it is provenance only, not another source-fetch dependency. These
histories were not recaptured from the consolidated commit. See
[PROVENANCE.md](PROVENANCE.md).

`release.json` bootstraps the union of replay dependencies and selects no capture
tests. `capture-recipes/` preserves original runner selections and configuration,
including distinct JUnit4, Jupiter and Kotlin modes. A new capture must record its
actual executing source commit; it must not claim an earlier capture's identity.

## Publication-only hostname substitution

In 1,109 publication copies, only the confirmed private hostname component was
replaced with `capture-host-001.invalid`:

- Protocol `identity` fields, including update metadata and nested failure
  identities.
- The hostname component in sticky task-queue names.

Process IDs, distinct identities, queue suffixes, run IDs, event ordering and
timing, payload bytes, and all other protocol fields are unchanged. Six already
clean histories are byte-for-byte original. Both JSON and protobuf companions
describe the same transformed history. Affected manifests include
`publication_transformations` with the original JSON/protobuf checksums; the usual
history checksums and case index describe the exact outgoing publication files.

## Reconstruct replay inputs

Use the independently published SDK tooling snapshot
`10bfac6556b97a07e98079861bdcb04f4d762ea7`, ref
`history-corpus/tooling/java-replay-10bfac65`. With JDK 17 and that trusted tooling
checkout, validate the corpus and fetch its source pin:

```sh
python3 scripts/history_ci.py validate "$CORPUS/java/1.42.0"
python3 scripts/history_ci.py fetch-sources "$CORPUS/java/1.42.0" \
  --repository "$SDK_SOURCE_REPOSITORY"
python3 scripts/history_capture.py "$CORPUS/java/1.42.0" \
  --repository "$SDK_SOURCE_REPOSITORY" --work "$FRESH_PRODUCER_WORK"
```

The canonical `scripts/history_capture` Gradle harness resolves the producing
SDK's published 1.42.0 artifacts, including Workflow Streams and OpenTracing.
OpenTracing also needs its **original test-scoped dependencies**, which are not
included in its published SDK artifact. Supply this init script:

```groovy
gradle.projectsEvaluated {
    def root = gradle.rootProject
    root.dependencies.add('releaseRuntime', 'io.opentracing:opentracing-mock:0.33.0')
    root.dependencies.add('releaseRuntime', 'io.jaegertracing:jaeger-client:1.8.1')
}
```

These coordinates come from the original release's OpenTracing build file; they
are test fixtures, not substitute SDK implementations. Resolve through the
canonical harness, without running capture tasks:

```sh
JAVA_HOME="$JDK17" ./gradlew --offline --no-daemon --max-workers=2 \
  -I "$ORIGINAL_OT_FIXTURES" -p scripts/history_capture \
  -PhistoryWork="$FRESH_PRODUCER_WORK" verifyArtifacts
```

Use `published-replay-classpath.txt` for producing-release compilation and
producing replay. For candidate replay, resolve the candidate SDK's own Gradle
graph, including Workflow Streams and OpenTracing. The older four-module
bootstrap alone is insufficient.

## Compilation and replay

Compile historical Java sources, required Java helpers and the frozen
`ReplayMain`/`ReplayFactory` launcher ABI **once**, using producing dependencies
and `javac --release 8`. Compile the 11 Kotlin factory files once with the recorded
Kotlin 1.9.24 compiler, JVM target 1.8, and the compiler arguments recorded in
their manifests. Keep Kotlin compiler output separate from Java input classes.

Reuse those same ephemeral outputs across all applicable factories and shards.
Separate JVMs may isolate mutable test statics; factory names,
case IDs, runtime targets and shards are not compilation-unit keys. Do not bundle
bytecode here or turn it into a durable release artifact.

The published tooling's older `history_corpus.py replay` command still compiles
per factory. It is not the compile-once admission strategy described above.
Use the pinned `ReplayMain` launcher with shared compiled outputs, retaining its
SDK version/code-source checks and per-manifest namespace checks. A real owned
loopback server is needed for official worker cleanup RPCs; replay is not claimed
to be entirely network-free.

For single-group diagnostics with the published launcher, group case paths by
factory and recorded environment/endpoint and use the manifest environment:

```sh
java -Dtemporal.history.expectedSdkVersion="$EXPECTED_SDK_VERSION" \
  -Dtemporal.history.expectedSdkCodeSource="$SDK_CODE_SOURCE_URI" \
  -Dtemporal.history.expectedServiceCodeSource="$SERVICE_CODE_SOURCE_URI" \
  -cp "$JAVA_CLASSES:$KOTLIN_CLASSES:$RUNTIME_CLASSPATH" \
  io.temporal.testing.internal.history.ReplayMain "$FACTORY" "$CASE_DIRECTORY"
```

The code-source URIs must identify the corresponding classes on the chosen
runtime classpath; the pinned tooling's `classpath_manifest` resolves them.
Additional case directories for the same group follow the first. The launcher
checks recorded namespace and Nexus endpoint configuration for every case.

Reports must contain exactly one passing outcome for every indexed case, with
no skips or whitelist:

```sh
python3 scripts/history_ci.py strict-report "$CORPUS/java/1.42.0" "$REPLAY_REPORT"
```

## Admission validation

All 1,115 exact indexed publication histories passed against candidate SDK
**1.43.0**, built from unmodified upstream source
`616053477d0ed62eda640b539e78d827521dadf6`. A second run with a different order
and shard count also passed every case, with no skips or whitelist. See
[validation.json](validation.json) for the input index checksum, runtime identity,
counts and local timing measurements.

The candidate-only CI entrypoint compiled historical Java and Kotlin sources once
per compatible configuration and used a bounded pool of JVM shards. Each group
received fresh application classes, an execution thread and a session while SDK
classes stayed loaded once per JVM. The process-global OpenTracing tracer case
ran in its own JVM within the same concurrency bound. The low-level diagnostic
command above is not the pooled admission execution strategy.

Producing SDK 1.42.0 remains the compiler/dependency input and recording provenance,
not an additional admission replay requirement. The producing-SDK replay of these
publication copies was stopped before completion; no full producing-SDK pass is
claimed. Admission is based on the two complete candidate-SDK passes.

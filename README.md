# SDK history corpus

Recorded Temporal workflow histories for SDK replay regression testing.

- [.NET corpus and replay instructions](dotnet/README.md)
- [Go corpus and replay instructions](go/README.md)
- [Python corpus and replay instructions](python/README.md)
- [Ruby corpus and replay instructions](ruby/README.md)
- [Rust corpus and replay instructions](rust/README.md)

Each language directory groups cases by the SDK version that produced them.
Cases retain their original histories and the metadata needed to reconstruct
their replay configuration. A successful replay does not require the workflow
execution itself to have succeeded.

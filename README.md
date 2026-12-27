# SDK history corpus

Recorded Temporal workflow histories for SDK replay regression testing.

- [Python corpus and replay instructions](python/README.md)
- [.NET corpus and replay instructions](dotnet/README.md)

Each language directory groups cases by the SDK version that produced them.
Cases retain their original histories and the metadata needed to reconstruct
their replay configuration. A successful replay does not require the workflow
execution itself to have succeeded.

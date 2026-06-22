[Home](Home) › [API Reference](Documentation) › [AslHelp.Memory.Scanning](AslHelp.Memory.Scanning) › [ScanPattern](ScanPattern) › Parse

# ScanPattern.Parse <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/memory/AslHelp.Memory/Scanning/ScanPattern.cs#L64" title="Go to source: ScanPattern.cs">≣↗︎</a></sup>

Parses an array-of-bytes signature (e.g. `"48 8B ?? 05"`).

```csharp
public static ScanPattern Parse(ReadOnlySpan<char> signature)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `signature` | ReadOnlySpan&lt;char&gt; | The signature to parse. |

**Returns:** [ScanPattern](ScanPattern) — The parsed pattern.


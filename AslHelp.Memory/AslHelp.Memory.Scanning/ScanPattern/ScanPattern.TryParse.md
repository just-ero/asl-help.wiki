[Home](Home) › [API Reference](Documentation) › [AslHelp.Memory.Scanning](AslHelp.Memory.Scanning) › [ScanPattern](ScanPattern) › TryParse

# ScanPattern.TryParse <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/memory/AslHelp.Memory/Scanning/ScanPattern.cs#L91" title="Go to source: ScanPattern.cs">≣↗︎</a></sup>

Attempts to parse an array-of-bytes signature (e.g. `"48 8B ?? 05"`).

```csharp
public static bool TryParse(ReadOnlySpan<char> signature, out ScanPattern pattern)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `signature` | ReadOnlySpan&lt;char&gt; | The signature to parse. |
| `pattern` | [ScanPattern](ScanPattern) | When this method returns [true](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool), the parsed pattern; otherwise, [default](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/default). |

**Returns:** bool — [true](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool) if *signature* was parsed successfully; otherwise, [false](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool).


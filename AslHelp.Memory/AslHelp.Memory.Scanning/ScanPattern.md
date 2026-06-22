[Home](Home) › [API Reference](Documentation) › [AslHelp.Memory.Scanning](AslHelp.Memory.Scanning) › ScanPattern

# ScanPattern struct <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/memory/AslHelp.Memory/Scanning/ScanPattern.cs#L13" title="Go to source: ScanPattern.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp.Memory  
> **Namespace:** [AslHelp.Memory.Scanning](AslHelp.Memory.Scanning)

Represents a parsed array-of-bytes signature, with optional wildcard nibbles, stored as packed little-endian words for fast scanning.

```csharp
public readonly struct ScanPattern
```

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [ByteLength](ScanPattern.ByteLength) | int | The number of bytes in the pattern. |
| [Masks](ScanPattern.Masks) | ulong[] | The packed byte masks of the pattern, or [null](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null) when every byte is fully fixed (no wildcards). |
| [Values](ScanPattern.Values) | ulong[] | The packed byte values of the pattern, eight bytes per ulong, stored in little-endian order within each word. |

## Methods

| Name | Summary |
| --- | --- |
| [Parse](ScanPattern.Parse) | Parses an array-of-bytes signature (e.g. `"48 8B ?? 05"`). |
| [ToString](ScanPattern.ToString) | Returns the canonical signature string (hex digits with `?` wildcard nibbles). |
| [TryParse](ScanPattern.TryParse) | Attempts to parse an array-of-bytes signature (e.g. `"48 8B ?? 05"`). |


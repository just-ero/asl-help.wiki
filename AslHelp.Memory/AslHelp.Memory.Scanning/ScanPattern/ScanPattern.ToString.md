[Home](Home) › [API Reference](Documentation) › [AslHelp.Memory.Scanning](AslHelp.Memory.Scanning) › [ScanPattern](ScanPattern) › ToString

# ScanPattern.ToString <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/memory/AslHelp.Memory/Scanning/ScanPattern.cs#L181" title="Go to source: ScanPattern.cs">≣↗︎</a></sup>

Returns the canonical signature string (hex digits with `?` wildcard nibbles).

```csharp
public override string ToString()
```

**Returns:** string — The rendered signature, e.g. `"48 ?? 1? 05"`.


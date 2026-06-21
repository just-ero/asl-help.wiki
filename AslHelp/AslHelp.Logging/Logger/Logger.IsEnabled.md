[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [Logger](Logger) › IsEnabled

# Logger.IsEnabled <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/Logger.cs#L46" title="Go to source: Logger.cs">≣↗︎</a></sup>

Returns whether any sink would write an event at *level*.

```csharp
public bool IsEnabled(LogLevel level)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `level` | [LogLevel](LogLevel) | The level to test. |

**Returns:** bool — [true](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/bool) if at least one sink accepts the level.


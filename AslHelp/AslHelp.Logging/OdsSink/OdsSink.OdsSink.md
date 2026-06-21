[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [OdsSink](OdsSink) › OdsSink

# OdsSink.OdsSink <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/OdsSink.cs#L18" title="Go to source: OdsSink.cs">≣↗︎</a></sup>

Creates a sink writing events at or above *minimumLevel*.

```csharp
public OdsSink(LogLevel minimumLevel, LogFormatter? formatter = null)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `minimumLevel` | [LogLevel](LogLevel) | The lowest severity to write. |
| `formatter` | [LogFormatter](LogFormatter) | The formatter to use, or [null](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null) for the default. |


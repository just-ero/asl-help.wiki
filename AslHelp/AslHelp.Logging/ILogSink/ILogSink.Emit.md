[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [ILogSink](ILogSink) › Emit

# ILogSink.Emit <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/ILogSink.cs#L18" title="Go to source: ILogSink.cs">≣↗︎</a></sup>

Writes *e*, indented by *indentLevel* scope levels.

```csharp
void Emit(in LogEvent e, int indentLevel)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `e` | [LogEvent](LogEvent) | The event to write. |
| `indentLevel` | int | The number of enclosing scopes to indent by. |


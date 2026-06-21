[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [FileSink](FileSink) › Emit

# FileSink.Emit <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/FileSink.cs#L85" title="Go to source: FileSink.cs">≣↗︎</a></sup>

Formats *e* and queues it for the background writer.

```csharp
public void Emit(in LogEvent e, int indentLevel)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `e` | [LogEvent](LogEvent) | The event to write. |
| `indentLevel` | int | The number of enclosing scopes to indent by. |


[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [OdsSink](OdsSink) › Emit

# OdsSink.Emit <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/OdsSink.cs#L28" title="Go to source: OdsSink.cs">≣↗︎</a></sup>

Writes *e*, indented by *indentLevel* scope levels.

```csharp
public void Emit(in LogEvent e, int indentLevel)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `e` | [LogEvent](LogEvent) | The event to write. |
| `indentLevel` | int | The number of enclosing scopes to indent by. |


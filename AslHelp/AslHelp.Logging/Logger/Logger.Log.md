[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [Logger](Logger) › Log

# Logger.Log <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/Logger.cs#L86" title="Go to source: Logger.cs">≣↗︎</a></sup>

Routes *e* to every sink that accepts its level, indented by the current scope depth as seen by each sink.

```csharp
public void Log(in LogEvent e)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `e` | [LogEvent](LogEvent) | The event to route. |


[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [LogEvent](LogEvent) › LogEvent

# LogEvent.LogEvent <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/LogEvent.cs#L11" title="Go to source: LogEvent.cs">≣↗︎</a></sup>

A single log entry: its message, severity, and the call site that produced it.

```csharp
public LogEvent(LogLevel Level, string Message, string CallerMemberName, string CallerFilePath, int CallerLineNumber)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Level` | [LogLevel](LogLevel) | The severity of the event. |
| `Message` | string | The message text. |
| `CallerMemberName` | string | The member that produced the event. |
| `CallerFilePath` | string | The source file that produced the event. |
| `CallerLineNumber` | int | The source line that produced the event. |


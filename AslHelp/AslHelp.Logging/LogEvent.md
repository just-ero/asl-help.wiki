[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › LogEvent

# LogEvent struct <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/LogEvent.cs#L11" title="Go to source: LogEvent.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp.Logging](AslHelp.Logging)

A single log entry: its message, severity, and the call site that produced it.

```csharp
public readonly record struct LogEvent : IEquatable<LogEvent>
```

**Implements:** IEquatable&lt;LogEvent&gt;

## Constructors

| Name | Summary |
| --- | --- |
| [LogEvent](LogEvent.LogEvent) | A single log entry: its message, severity, and the call site that produced it. |

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [CallerFilePath](LogEvent.CallerFilePath) | string | The source file that produced the event. |
| [CallerLineNumber](LogEvent.CallerLineNumber) | int | The source line that produced the event. |
| [CallerMemberName](LogEvent.CallerMemberName) | string | The member that produced the event. |
| [Level](LogEvent.Level) | [LogLevel](LogLevel) | The severity of the event. |
| [Message](LogEvent.Message) | string | The message text. |


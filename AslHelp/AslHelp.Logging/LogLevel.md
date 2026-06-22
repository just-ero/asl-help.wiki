[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › LogLevel

# LogLevel enum <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/LogLevel.cs#L6" title="Go to source: LogLevel.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp.Logging](AslHelp.Logging)

The severity of a [LogEvent](LogEvent), ordered from most to least verbose.

```csharp
public enum LogLevel
```

## Fields

| Name | Value | Summary |
| --- | --- | --- |
| [Critical](LogLevel.Critical) | `5` | A failure that requires immediate attention. |
| [Debug](LogLevel.Debug) | `1` | Detail useful while debugging. |
| [Error](LogLevel.Error) | `4` | A failure in the current operation. |
| [Information](LogLevel.Information) | `2` | The normal flow of the application. |
| [Off](LogLevel.Off) | `6` | Disables logging; no event at this level is emitted. |
| [Trace](LogLevel.Trace) | `0` | The most verbose level, for fine-grained diagnostic detail. |
| [Warning](LogLevel.Warning) | `3` | An abnormal or unexpected event that does not stop the application. |


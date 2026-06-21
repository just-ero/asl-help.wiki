[Home](Home) › [API Reference](Documentation) › AslHelp.Logging

# AslHelp.Logging namespace

## Classes

| Name | Summary |
| --- | --- |
| [FileSink](FileSink) | A sink that writes formatted events to a file on a background thread, trimming the oldest lines once the file grows past `maximumLines`. |
| [LogFormatterExtensions](LogFormatterExtensions) | Provides the built-in [LogFormatter](LogFormatter). |
| [Logger](Logger) | Routes log events to a set of [Sinks](Logger.Sinks) and tracks per-call-context scope nesting for indentation. |
| [LoggerExtensions](LoggerExtensions) | Provides level-specific logging convenience methods for [Logger](Logger). |
| [OdsSink](OdsSink) | A sink that writes formatted events to Trace (e.g. the debugger's output window via `OutputDebugString`). |

## Structs

| Name | Summary |
| --- | --- |
| [IndentScope](IndentScope) | The handle returned by [BeginScope(LogLevel)](Logger.BeginScope); disposing it restores the logger's previous nesting frame. |
| [LogEvent](LogEvent) | A single log entry: its message, severity, and the call site that produced it. |

## Interfaces

| Name | Summary |
| --- | --- |
| [ILogSink](ILogSink) | A destination that writes log events meeting its [MinimumLevel](ILogSink.MinimumLevel). |

## Enums

| Name | Summary |
| --- | --- |
| [LogLevel](LogLevel) | The severity of a [LogEvent](LogEvent), ordered from most to least verbose. |

## Delegates

| Name | Summary |
| --- | --- |
| [LogFormatter](LogFormatter) | Renders a [LogEvent](LogEvent) into the line of text a sink writes. |


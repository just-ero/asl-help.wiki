[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › Logger

# Logger class <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/Logger.cs#L12" title="Go to source: Logger.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp.Logging](AslHelp.Logging)

Routes log events to a set of [Sinks](Logger.Sinks) and tracks per-call-context scope nesting for indentation.

```csharp
public sealed class Logger : IDisposable
```

**Inheritance:** object → Logger

**Implements:** IDisposable

## Constructors

| Name | Summary |
| --- | --- |
| [Logger](Logger.Logger) | Creates a logger that owns its sinks and disposes them with it. |

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [Sinks](Logger.Sinks) | ICollection&lt;ILogSink&gt; | Gets the sinks events are routed to. |

## Methods

| Name | Summary |
| --- | --- |
| [BeginScope](Logger.BeginScope) | Opens a nesting scope at *level*; disposing the returned scope closes it. Subsequent events indent by one level per sink that writes *level*. |
| [Dispose](Logger.Dispose) | Disposes the sinks the logger owns. |
| [IsEnabled](Logger.IsEnabled) | Returns whether any sink would write an event at *level*. |
| [Log](Logger.Log) | Routes *e* to every sink that accepts its level, indented by the current scope depth as seen by each sink. |


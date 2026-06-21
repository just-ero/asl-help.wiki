[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › OdsSink

# OdsSink class <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/OdsSink.cs#L9" title="Go to source: OdsSink.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp.Logging](AslHelp.Logging)

A sink that writes formatted events to Trace (e.g. the debugger's output window via `OutputDebugString`).

```csharp
public sealed class OdsSink : ILogSink
```

**Inheritance:** object → OdsSink

**Implements:** [ILogSink](ILogSink)

## Constructors

| Name | Summary |
| --- | --- |
| [OdsSink](OdsSink.OdsSink) | Creates a sink writing events at or above *minimumLevel*. |

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [MinimumLevel](OdsSink.MinimumLevel) | [LogLevel](LogLevel) | Gets the lowest severity this sink writes; events below it are dropped. |

## Methods

| Name | Summary |
| --- | --- |
| [Emit](OdsSink.Emit) | Writes *e*, indented by *indentLevel* scope levels. |


[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › ILogSink

# ILogSink interface <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/ILogSink.cs#L6" title="Go to source: ILogSink.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp.Logging](AslHelp.Logging)

A destination that writes log events meeting its [MinimumLevel](ILogSink.MinimumLevel).

```csharp
public interface ILogSink
```

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [MinimumLevel](ILogSink.MinimumLevel) | [LogLevel](LogLevel) | Gets the lowest severity this sink writes; events below it are dropped. |

## Methods

| Name | Summary |
| --- | --- |
| [Emit](ILogSink.Emit) | Writes *e*, indented by *indentLevel* scope levels. |


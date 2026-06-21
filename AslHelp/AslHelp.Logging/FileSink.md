[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › FileSink

# FileSink class <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/FileSink.cs#L13" title="Go to source: FileSink.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp.Logging](AslHelp.Logging)

A sink that writes formatted events to a file on a background thread, trimming the oldest lines once the file grows past `maximumLines`.

```csharp
public sealed class FileSink : ILogSink, IDisposable
```

**Inheritance:** object → FileSink

**Implements:** [ILogSink](ILogSink), IDisposable

## Constructors

| Name | Summary |
| --- | --- |
| [FileSink](FileSink.FileSink) | Creates a sink that appends to *fileName*, seeding its line count from the existing file, and starts its background writer. |

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [FileName](FileSink.FileName) | string | Gets the full path of the log file. |
| [MinimumLevel](FileSink.MinimumLevel) | [LogLevel](LogLevel) | Gets the lowest severity this sink writes; events below it are dropped. |

## Methods

| Name | Summary |
| --- | --- |
| [Dispose](FileSink.Dispose) | Stops accepting events and waits briefly for the background writer to drain the queue. |
| [Emit](FileSink.Emit) | Formats *e* and queues it for the background writer. |


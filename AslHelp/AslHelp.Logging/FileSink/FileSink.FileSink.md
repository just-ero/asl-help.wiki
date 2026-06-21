[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [FileSink](FileSink) › FileSink

# FileSink.FileSink <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/FileSink.cs#L36" title="Go to source: FileSink.cs">≣↗︎</a></sup>

Creates a sink that appends to *fileName*, seeding its line count from the existing file, and starts its background writer.

```csharp
public FileSink(string fileName, LogLevel minimumLevel, int maximumLines = 4096, int linesToErase = 512, LogFormatter? formatter = null)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `fileName` | string | The path of the log file; created if it does not exist. |
| `minimumLevel` | [LogLevel](LogLevel) | The lowest severity to write. |
| `maximumLines` | int | The line count at which the file is trimmed. |
| `linesToErase` | int | The number of oldest lines removed per trim. |
| `formatter` | [LogFormatter](LogFormatter) | The formatter to use, or [null](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null) for the default. |


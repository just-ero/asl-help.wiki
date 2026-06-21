[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › LogFormatter

# LogFormatter delegate <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/LogFormatter.cs#L13" title="Go to source: LogFormatter.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp.Logging](AslHelp.Logging)

Renders a [LogEvent](LogEvent) into the line of text a sink writes.

```csharp
public delegate string LogFormatter(in LogEvent e, int indentLevel)
```


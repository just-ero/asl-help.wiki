[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [IndentScope](IndentScope) › IndentScope

# IndentScope.IndentScope <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/IndentScope.cs#L11" title="Go to source: IndentScope.cs">≣↗︎</a></sup>

The handle returned by [BeginScope(LogLevel)](Logger.BeginScope); disposing it restores the logger's previous nesting frame.

```csharp
public IndentScope(Logger logger, object? parentFrame)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `logger` | [Logger](Logger) | The logger whose nesting this scope restores. |
| `parentFrame` | object | The frame to restore on dispose. |


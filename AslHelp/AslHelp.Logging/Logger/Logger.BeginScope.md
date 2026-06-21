[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [Logger](Logger) › BeginScope

# Logger.BeginScope <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/Logger.cs#L72" title="Go to source: Logger.cs">≣↗︎</a></sup>

Opens a nesting scope at *level*; disposing the returned scope closes it. Subsequent events indent by one level per sink that writes *level*.

```csharp
public IndentScope BeginScope(LogLevel level)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `level` | [LogLevel](LogLevel) | The level the scope nests for. |

**Returns:** [IndentScope](IndentScope) — A scope that restores the previous nesting when disposed.


[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › IndentScope

# IndentScope struct <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Logging/IndentScope.cs#L11" title="Go to source: IndentScope.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp.Logging](AslHelp.Logging)

The handle returned by [BeginScope(LogLevel)](Logger.BeginScope); disposing it restores the logger's previous nesting frame.

```csharp
public readonly struct IndentScope : IDisposable
```

**Implements:** IDisposable

## Constructors

| Name | Summary |
| --- | --- |
| [IndentScope](IndentScope.IndentScope) | The handle returned by [BeginScope(LogLevel)](Logger.BeginScope); disposing it restores the logger's previous nesting frame. |

## Methods

| Name | Summary |
| --- | --- |
| [Dispose](IndentScope.Dispose) | Restores the logger's nesting to the frame in effect before this scope opened. |


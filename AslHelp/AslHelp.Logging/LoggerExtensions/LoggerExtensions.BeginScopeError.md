[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [LoggerExtensions](LoggerExtensions) › BeginScopeError

# LoggerExtensions.BeginScopeError

Logs a header at Error and opens an indented scope.

```csharp
public static IDisposable BeginScopeError(this Logger logger, string message, string callerMemberName, string callerFilePath, int callerLineNumber)
```


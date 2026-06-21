[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [LoggerExtensions](LoggerExtensions) › BeginScopeWarning

# LoggerExtensions.BeginScopeWarning

Logs a header at Warning and opens an indented scope.

```csharp
public static IDisposable BeginScopeWarning(this Logger logger, string message, string callerMemberName, string callerFilePath, int callerLineNumber)
```


[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [LoggerExtensions](LoggerExtensions) › BeginScopeTrace

# LoggerExtensions.BeginScopeTrace

Logs a header at Trace and opens an indented scope.

```csharp
public static IDisposable BeginScopeTrace(this Logger logger, string message, string callerMemberName, string callerFilePath, int callerLineNumber)
```


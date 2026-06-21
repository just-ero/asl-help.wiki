[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [LoggerExtensions](LoggerExtensions) › BeginScopeDebug

# LoggerExtensions.BeginScopeDebug

Logs a header at Debug and opens an indented scope.

```csharp
public static IDisposable BeginScopeDebug(this Logger logger, string message, string callerMemberName, string callerFilePath, int callerLineNumber)
```


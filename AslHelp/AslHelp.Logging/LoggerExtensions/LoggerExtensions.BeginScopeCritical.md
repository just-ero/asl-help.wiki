[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [LoggerExtensions](LoggerExtensions) › BeginScopeCritical

# LoggerExtensions.BeginScopeCritical

Logs a header at Critical and opens an indented scope.

```csharp
public static IDisposable BeginScopeCritical(this Logger logger, string message, string callerMemberName, string callerFilePath, int callerLineNumber)
```


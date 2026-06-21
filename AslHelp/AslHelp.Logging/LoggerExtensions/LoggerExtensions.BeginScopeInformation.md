[Home](Home) › [API Reference](Documentation) › [AslHelp.Logging](AslHelp.Logging) › [LoggerExtensions](LoggerExtensions) › BeginScopeInformation

# LoggerExtensions.BeginScopeInformation

Logs a header at Information and opens an indented scope.

```csharp
public static IDisposable BeginScopeInformation(this Logger logger, string message, string callerMemberName, string callerFilePath, int callerLineNumber)
```


[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ExceptionError](ExceptionError) › implicit operator

# ExceptionError.implicit operator <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/ResultError.cs#L67" title="Go to source: ResultError.cs">≣↗︎</a></sup>

Wraps *exception* as an [ExceptionError](ExceptionError).

```csharp
public static implicit operator ExceptionError(Exception exception)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `exception` | Exception | The exception to wrap. |

**Returns:** [ExceptionError](ExceptionError)


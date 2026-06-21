[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ExceptionError](ExceptionError) › ExceptionError

# ExceptionError.ExceptionError

## Overload 1

Wraps *exception*, taking its message as the error message.

```csharp
public ExceptionError(Exception exception)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `exception` | Exception | The exception to wrap. |

**Source:** [ResultError.cs](https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/ResultError.cs#L41) <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/ResultError.cs#L41" title="Go to source: ResultError.cs">≣↗︎</a></sup>

## Overload 2

Wraps *exception* under a custom *message*.

```csharp
public ExceptionError(Exception exception, string message)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `exception` | Exception | The exception to wrap. |
| `message` | string | The message to use instead of the exception's own. |

**Source:** [ResultError.cs](https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/ResultError.cs#L52) <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/ResultError.cs#L52" title="Go to source: ResultError.cs">≣↗︎</a></sup>


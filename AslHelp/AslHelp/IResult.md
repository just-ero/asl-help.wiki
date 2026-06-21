[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › IResult

# IResult interface <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result.cs#L10" title="Go to source: Result.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp](AslHelp)

The outcome of an operation that yields no value.

```csharp
public interface IResult
```

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [Error](IResult.Error) | [IResultError](IResultError) | Gets the failure, or [null](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null) when the result is a success. |
| [IsErr](IResult.IsErr) | bool | Gets whether the result is a failure. |
| [IsOk](IResult.IsOk) | bool | Gets whether the result is a success. |


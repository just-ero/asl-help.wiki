[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › Result

# Result struct <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result.cs#L36" title="Go to source: Result.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp](AslHelp)

Represents the outcome of an operation that yields no value: either success ([IsOk](Result.IsOk)) or failure carrying an [Error](Result.Error).

```csharp
public readonly struct Result : IResult
```

**Implements:** [IResult](IResult)

## Remarks

The presence of an [Error](Result.Error) is the single source of truth, so `default(Result)` is `Ok`.

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [Error](Result.Error) | [IResultError](IResultError) | Gets the failure, or [null](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null) when the result is a success. |
| [IsErr](Result.IsErr) | bool | Gets whether the result is a failure. |
| [IsOk](Result.IsOk) | bool | Gets whether the result is a success. |

## Methods

| Name | Summary |
| --- | --- |
| [ToString](Result.ToString) |  |

## Operators

| Name | Summary |
| --- | --- |
| [implicit operator](Result.op_Implicit) | Wraps *error* as a failed result. |


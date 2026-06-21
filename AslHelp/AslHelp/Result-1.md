[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › Result&lt;TValue&gt;

# Result&lt;TValue&gt; struct <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result%7BT%7D.cs#L28" title="Go to source: Result{T}.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp](AslHelp)

Represents the outcome of an operation that yields a *TValue* on success ([IsOk](Result-1.IsOk)) or carries an [Error](IResult.Error) on failure.

```csharp
public readonly struct Result<TValue> : IResult<TValue>, IResult
```

**Implements:** [IResult&lt;TValue&gt;](IResult-1), [IResult](IResult)

## Remarks

The presence of an [Error](IResult.Error) is the single source of truth, so `default(Result&lt;TValue&gt;)` is an `Ok` holding `default(TValue)`.

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [Error](Result-1.Error) | [IResultError](IResultError) | Gets the failure, or [null](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null) when the result is a success. |
| [IsErr](Result-1.IsErr) | bool | Gets whether the result is a failure. |
| [IsOk](Result-1.IsOk) | bool | Gets whether the result is a success. |
| [Value](Result-1.Value) | TValue | Gets the success value, or [default](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/default) when the result is a failure. |

## Methods

| Name | Summary |
| --- | --- |
| [ToString](Result-1.ToString) |  |

## Operators

| Name | Summary |
| --- | --- |
| [implicit operator](Result-1.op_Implicit) | Wraps *error* as a failed result. |


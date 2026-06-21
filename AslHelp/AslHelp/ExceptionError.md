[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › ExceptionError

# ExceptionError class <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/ResultError.cs#L35" title="Go to source: ResultError.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp](AslHelp)

A [ResultError](ResultError) that wraps a caught Exception.

```csharp
public sealed record ExceptionError : ResultError, IResultError, IEquatable<ResultError>, IEquatable<ExceptionError>
```

**Inheritance:** object → [ResultError](ResultError) → ExceptionError

**Implements:** [IResultError](IResultError), IEquatable&lt;ResultError&gt;, IEquatable&lt;ExceptionError&gt;

## Constructors

| Name | Summary |
| --- | --- |
| [ExceptionError](ExceptionError.ExceptionError) | Wraps *exception*, taking its message as the error message. |

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [Exception](ExceptionError.Exception) | Exception | Gets the wrapped exception. |

## Methods

| Name | Summary |
| --- | --- |
| [ToString](ExceptionError.ToString) | Formats the error as `{ExceptionType}: {Message}`. |

## Operators

| Name | Summary |
| --- | --- |
| [implicit operator](ExceptionError.op_Implicit) | Wraps *exception* as an [ExceptionError](ExceptionError). |


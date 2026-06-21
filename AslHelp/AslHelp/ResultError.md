[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › ResultError

# ResultError class <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/ResultError.cs#L20" title="Go to source: ResultError.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp](AslHelp)

A failure described by a [Message](ResultError.Message).

```csharp
public record ResultError : IResultError, IEquatable<ResultError>
```

**Inheritance:** object → ResultError

**Implements:** [IResultError](IResultError), IEquatable&lt;ResultError&gt;

## Constructors

| Name | Summary |
| --- | --- |
| [ResultError](ResultError.ResultError) | A failure described by a [Message](ResultError.Message). |

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [Message](ResultError.Message) | string | The message describing the failure. |

## Methods

| Name | Summary |
| --- | --- |
| [ToString](ResultError.ToString) | Formats the error as `{TypeName}: {Message}`. |


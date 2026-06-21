[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › IResult&lt;TValue&gt;

# IResult&lt;TValue&gt; interface <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result%7BT%7D.cs#L11" title="Go to source: Result{T}.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp](AslHelp)

The outcome of an operation that yields a *TValue* on success.

```csharp
public interface IResult<out TValue> : IResult
```

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [Value](IResult-1.Value) | TValue | Gets the success value, or [default](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/default) when the result is a failure. |


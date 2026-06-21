[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › ResultExtensions

# ResultExtensions class <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result%7BT%7D.cs#L103" title="Go to source: Result{T}.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp](AslHelp)

Railway-oriented combinators and extractors for [Result](Result) and [Result&lt;TValue&gt;](Result-1).

```csharp
public static class ResultExtensions
```

**Inheritance:** object → ResultExtensions

## Methods

| Name | Summary |
| --- | --- |
| [And](ResultExtensions.And) | Returns *other* when `Ok`; otherwise propagates this error. |
| [AndThen](ResultExtensions.AndThen) | Invokes *fn* when `Ok`; otherwise propagates this error without calling it. |
| [Expect](ResultExtensions.Expect) | Asserts the result is `Ok`, throwing an InvalidOperationException with *message* if it is `Err`. |
| [ExpectErr](ResultExtensions.ExpectErr) | Returns the error when `Err`; otherwise throws an InvalidOperationException with *message*. |
| [Inspect](ResultExtensions.Inspect) | Runs *action* when `Ok` and returns the result unchanged, for chaining side effects. |
| [InspectErr](ResultExtensions.InspectErr) | Runs *action* with the error when `Err` and returns the result unchanged, for chaining side effects. |
| [Map](ResultExtensions.Map) | Lifts *value* into a success when `Ok`; otherwise propagates this error. |
| [MapErr](ResultExtensions.MapErr) | Transforms the error with *fn* when `Err`; otherwise leaves the success unchanged. |
| [MapOr](ResultExtensions.MapOr) | Maps the value through *fn* when `Ok`; otherwise returns *default*. |
| [MapOrElse](ResultExtensions.MapOrElse) | Maps the value with *fn* when `Ok`; otherwise computes a fallback from the error with *fallback*. |
| [Match](ResultExtensions.Match) | Folds the result into a single value, invoking *onOk* when successful or *onErr* with the error otherwise. |
| [Or](ResultExtensions.Or) | Returns this result when `Ok`; otherwise returns *res*. |
| [OrElse](ResultExtensions.OrElse) | Returns this result when `Ok`; otherwise recovers via *fn*. |
| [TryUnwrap](ResultExtensions.TryUnwrap) | Returns the value and `true` when `Ok`; otherwise `false`. |
| [TryUnwrapErr](ResultExtensions.TryUnwrapErr) | Returns the error and `true` when `Err`; otherwise `false`. |
| [Unwrap](ResultExtensions.Unwrap) | Asserts the result is `Ok`, throwing an InvalidOperationException if it is `Err`. |
| [UnwrapErr](ResultExtensions.UnwrapErr) | Returns the error when `Err`; otherwise throws an InvalidOperationException. |
| [UnwrapOr](ResultExtensions.UnwrapOr) | Returns the value when `Ok`; otherwise returns *default*. |
| [UnwrapOrDefault](ResultExtensions.UnwrapOrDefault) | Returns the value when `Ok`; otherwise returns `default`. |
| [UnwrapOrElse](ResultExtensions.UnwrapOrElse) | Returns the value when `Ok`; otherwise computes one from the error via *fn*. |


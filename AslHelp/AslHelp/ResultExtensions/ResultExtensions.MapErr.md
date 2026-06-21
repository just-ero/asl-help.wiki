[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › MapErr

# ResultExtensions.MapErr

## Overload 1

Transforms the error with *fn* when `Err`; otherwise leaves the success unchanged.

```csharp
public static Result MapErr<TError>(this Result self, Func<IResultError, TError> fn)
```

## Overload 2

Transforms the error with *fn* when `Err`; otherwise leaves the success unchanged.

```csharp
public static Result<TValue> MapErr<TValue, TOtherErr>(this Result<TValue> self, Func<IResultError, TOtherErr> fn)
```


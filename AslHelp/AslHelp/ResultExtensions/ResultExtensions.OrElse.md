[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › OrElse

# ResultExtensions.OrElse

## Overload 1

Returns this result when `Ok`; otherwise recovers via *fn*.

```csharp
public static Result OrElse(this Result self, Func<IResultError, Result> fn)
```

## Overload 2

Returns this result when `Ok`; otherwise recovers via *fn*.

```csharp
public static Result<TValue> OrElse<TValue>(this Result<TValue> self, Func<IResultError, Result<TValue>> fn)
```


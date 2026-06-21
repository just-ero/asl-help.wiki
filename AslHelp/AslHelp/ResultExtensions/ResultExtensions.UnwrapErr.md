[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › UnwrapErr

# ResultExtensions.UnwrapErr

## Overload 1

Returns the error when `Err`; otherwise throws an InvalidOperationException.

```csharp
public static IResultError UnwrapErr(this Result self)
```

## Overload 2

Returns the error when `Err`; otherwise throws an InvalidOperationException.

```csharp
public static IResultError UnwrapErr<TValue>(this Result<TValue> self)
```


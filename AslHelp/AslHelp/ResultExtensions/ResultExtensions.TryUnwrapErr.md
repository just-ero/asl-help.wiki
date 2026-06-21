[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › TryUnwrapErr

# ResultExtensions.TryUnwrapErr

## Overload 1

Returns the error and `true` when `Err`; otherwise `false`.

```csharp
public static bool TryUnwrapErr(this Result self, out IResultError error)
```

## Overload 2

Returns the error and `true` when `Err`; otherwise `false`.

```csharp
public static bool TryUnwrapErr<TValue>(this Result<TValue> self, out IResultError error)
```


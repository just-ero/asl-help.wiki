[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › TryUnwrap

# ResultExtensions.TryUnwrap

## Overload 1

Returns the value and `true` when `Ok`; otherwise `false`.

```csharp
public static bool TryUnwrap<TValue>(this Result<TValue> self, out TValue value)
```

## Overload 2

Returns the value and `true` when `Ok`; otherwise `false`.

```csharp
public static bool TryUnwrap<TValue>(this Result<TValue> self, out TValue value, out IResultError error)
```


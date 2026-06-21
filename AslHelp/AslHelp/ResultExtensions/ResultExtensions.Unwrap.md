[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › Unwrap

# ResultExtensions.Unwrap

## Overload 1

Asserts the result is `Ok`, throwing an InvalidOperationException if it is `Err`.

```csharp
public static void Unwrap(this Result self)
```

## Overload 2

Asserts the result is `Ok`, throwing an InvalidOperationException if it is `Err`.

```csharp
public static TValue Unwrap<TValue>(this Result<TValue> self)
```


[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › Map

# ResultExtensions.Map

## Overload 1

Lifts *value* into a success when `Ok`; otherwise propagates this error.

```csharp
public static Result<TValue> Map<TValue>(this Result self, TValue value)
```

## Overload 2

Lifts *value* into a success when `Ok`; otherwise propagates this error.

```csharp
public static Result<TOther> Map<TValue, TOther>(this Result<TValue> self, Func<TValue, TOther> fn)
```


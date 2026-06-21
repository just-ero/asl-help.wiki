[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › Or

# ResultExtensions.Or

## Overload 1

Returns this result when `Ok`; otherwise returns *res*.

```csharp
public static Result Or(this Result self, Result res)
```

## Overload 2

Returns this result when `Ok`; otherwise returns *res*.

```csharp
public static Result<TValue> Or<TValue>(this Result<TValue> self, Result<TValue> res)
```


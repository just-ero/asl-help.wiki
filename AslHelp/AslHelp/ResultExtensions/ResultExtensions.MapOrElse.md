[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › MapOrElse

# ResultExtensions.MapOrElse

Maps the value with *fn* when `Ok`; otherwise computes a fallback from the error with *fallback*.

```csharp
public static TOther MapOrElse<TValue, TOther>(this Result<TValue> self, Func<TValue, TOther> fn, Func<IResultError, TOther> fallback)
```


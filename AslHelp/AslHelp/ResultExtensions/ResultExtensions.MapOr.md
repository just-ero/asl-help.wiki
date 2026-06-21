[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › MapOr

# ResultExtensions.MapOr

Maps the value through *fn* when `Ok`; otherwise returns *default*.

```csharp
public static TOther MapOr<TValue, TOther>(this Result<TValue> self, TOther default, Func<TValue, TOther> fn)
```


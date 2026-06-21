[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › UnwrapOrElse

# ResultExtensions.UnwrapOrElse

Returns the value when `Ok`; otherwise computes one from the error via *fn*.

```csharp
public static TValue UnwrapOrElse<TValue>(this Result<TValue> self, Func<IResultError, TValue> fn)
```


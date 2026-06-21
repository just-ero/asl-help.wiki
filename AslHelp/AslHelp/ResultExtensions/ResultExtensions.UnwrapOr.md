[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › UnwrapOr

# ResultExtensions.UnwrapOr

Returns the value when `Ok`; otherwise returns *default*.

```csharp
public static TValue UnwrapOr<TValue>(this Result<TValue> self, TValue default)
```


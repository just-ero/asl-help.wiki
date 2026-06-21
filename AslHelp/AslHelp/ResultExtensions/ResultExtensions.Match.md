[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › Match

# ResultExtensions.Match

## Overload 1

Folds the result into a single value, invoking *onOk* when successful or *onErr* with the error otherwise.

```csharp
public static TOut Match<TOut>(this Result self, Func<TOut> onOk, Func<IResultError, TOut> onErr)
```

## Overload 2

Folds the result into a single value, invoking *onOk* when successful or *onErr* with the error otherwise.

```csharp
public static TOut Match<TValue, TOut>(this Result<TValue> self, Func<TValue, TOut> onOk, Func<IResultError, TOut> onErr)
```


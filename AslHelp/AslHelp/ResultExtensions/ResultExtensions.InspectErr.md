[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › InspectErr

# ResultExtensions.InspectErr

## Overload 1

Runs *action* with the error when `Err` and returns the result unchanged, for chaining side effects.

```csharp
public static Result InspectErr(this Result self, Action<IResultError> action)
```

## Overload 2

Runs *action* with the error when `Err` and returns the result unchanged, for chaining side effects.

```csharp
public static Result<TValue> InspectErr<TValue>(this Result<TValue> self, Action<IResultError> action)
```


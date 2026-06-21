[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › Inspect

# ResultExtensions.Inspect

## Overload 1

Runs *action* when `Ok` and returns the result unchanged, for chaining side effects.

```csharp
public static Result Inspect(this Result self, Action action)
```

## Overload 2

Runs *action* when `Ok` and returns the result unchanged, for chaining side effects.

```csharp
public static Result<TValue> Inspect<TValue>(this Result<TValue> self, Action<TValue> action)
```


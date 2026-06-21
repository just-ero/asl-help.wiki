[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › ExpectErr

# ResultExtensions.ExpectErr

## Overload 1

Returns the error when `Err`; otherwise throws an InvalidOperationException with *message*.

```csharp
public static IResultError ExpectErr(this Result self, string message)
```

## Overload 2

Returns the error when `Err`; otherwise throws an InvalidOperationException with *message*.

```csharp
public static IResultError ExpectErr<TValue>(this Result<TValue> self, string message)
```


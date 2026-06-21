[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › AndThen

# ResultExtensions.AndThen

## Overload 1

Invokes *fn* when `Ok`; otherwise propagates this error without calling it.

```csharp
public static Result AndThen(this Result self, Func<Result> fn)
```

## Overload 2

Invokes *fn* when `Ok`; otherwise propagates this error without calling it.

```csharp
public static Result<TValue> AndThen<TValue>(this Result self, Func<Result<TValue>> fn)
```

## Overload 3

Invokes *fn* when `Ok`; otherwise propagates this error without calling it.

```csharp
public static Result AndThen<TValue>(this Result<TValue> self, Func<TValue, Result> fn)
```

## Overload 4

Invokes *fn* when `Ok`; otherwise propagates this error without calling it.

```csharp
public static Result<TOther> AndThen<TValue, TOther>(this Result<TValue> self, Func<TValue, Result<TOther>> fn)
```


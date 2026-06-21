[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › And

# ResultExtensions.And

## Overload 1

Returns *other* when `Ok`; otherwise propagates this error.

```csharp
public static Result And(this Result self, Result other)
```

## Overload 2

Returns *other* when `Ok`; otherwise propagates this error.

```csharp
public static Result<TValue> And<TValue>(this Result self, Result<TValue> other)
```

## Overload 3

Returns *other* when `Ok`; otherwise propagates this error.

```csharp
public static Result And<TValue>(this Result<TValue> self, Result res)
```

## Overload 4

Returns *other* when `Ok`; otherwise propagates this error.

```csharp
public static Result<TOther> And<TValue, TOther>(this Result<TValue> self, Result<TOther> res)
```


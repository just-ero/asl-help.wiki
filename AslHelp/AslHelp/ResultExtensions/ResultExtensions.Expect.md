[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ResultExtensions](ResultExtensions) › Expect

# ResultExtensions.Expect

## Overload 1

Asserts the result is `Ok`, throwing an InvalidOperationException with *message* if it is `Err`.

```csharp
public static void Expect(this Result self, string message)
```

## Overload 2

Asserts the result is `Ok`, throwing an InvalidOperationException with *message* if it is `Err`.

```csharp
public static TValue Expect<TValue>(this Result<TValue> self, string message)
```


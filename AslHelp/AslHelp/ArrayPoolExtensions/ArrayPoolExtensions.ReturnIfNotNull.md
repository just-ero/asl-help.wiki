[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [ArrayPoolExtensions](ArrayPoolExtensions) › ReturnIfNotNull

# ArrayPoolExtensions.ReturnIfNotNull

Returns *array* to the pool, treating `null` as a no-op.

```csharp
public static void ReturnIfNotNull<T>(this ArrayPool<T> self, T[] array, bool clearArray)
```


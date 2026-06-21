[Home](Home) › [API Reference](Documentation) › [AslHelp.Reflection](AslHelp.Reflection) › [UnsafeAccessor](UnsafeAccessor) › CreateFieldGetter

# UnsafeAccessor.CreateFieldGetter <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Reflection/UnsafeAccessor.cs#L43" title="Go to source: UnsafeAccessor.cs">≣↗︎</a></sup>

Compiles a getter for the field named *name* on *TTarget*.

```csharp
public static UnsafeAccessor.GetField<TTarget, TField> CreateFieldGetter<TTarget, TField>(string name, BindingFlags flags = BindingFlags.Instance | BindingFlags.Public | BindingFlags.NonPublic)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | string | The name of the field to read. |
| `flags` | BindingFlags | The binding flags used to locate the field. |

**Returns:** [UnsafeAccessor.GetField&lt;TTarget, TField&gt;](UnsafeAccessor.GetField-2) — A delegate that reads the field from a given instance.


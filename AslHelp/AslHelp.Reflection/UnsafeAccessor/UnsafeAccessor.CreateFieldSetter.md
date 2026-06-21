[Home](Home) › [API Reference](Documentation) › [AslHelp.Reflection](AslHelp.Reflection) › [UnsafeAccessor](UnsafeAccessor) › CreateFieldSetter

# UnsafeAccessor.CreateFieldSetter <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Reflection/UnsafeAccessor.cs#L74" title="Go to source: UnsafeAccessor.cs">≣↗︎</a></sup>

Compiles a setter for the field named *name* on *TTarget*.

```csharp
public static UnsafeAccessor.SetField<TTarget, TField> CreateFieldSetter<TTarget, TField>(string name, BindingFlags flags = BindingFlags.Instance | BindingFlags.Public | BindingFlags.NonPublic)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `name` | string | The name of the field to write. |
| `flags` | BindingFlags | The binding flags used to locate the field. |

**Returns:** [UnsafeAccessor.SetField&lt;TTarget, TField&gt;](UnsafeAccessor.SetField-2) — A delegate that writes the field on a given instance.


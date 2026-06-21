[Home](Home) › [API Reference](Documentation) › [AslHelp.Reflection](AslHelp.Reflection) › UnsafeAccessor

# UnsafeAccessor class <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Reflection/UnsafeAccessor.cs#L11" title="Go to source: UnsafeAccessor.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp  
> **Namespace:** [AslHelp.Reflection](AslHelp.Reflection)

Builds compiled field accessors via IL, trading the one-time emit cost for fast repeated access to a field (including non-public ones).

```csharp
public static class UnsafeAccessor
```

**Inheritance:** object → UnsafeAccessor

## Methods

| Name | Summary |
| --- | --- |
| [CreateFieldGetter](UnsafeAccessor.CreateFieldGetter) | Compiles a getter for the field named *name* on *TTarget*. |
| [CreateFieldSetter](UnsafeAccessor.CreateFieldSetter) | Compiles a setter for the field named *name* on *TTarget*. |


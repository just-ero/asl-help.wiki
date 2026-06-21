[Home](Home) › [API Reference](Documentation) › AslHelp.Reflection

# AslHelp.Reflection namespace

## Classes

| Name | Summary |
| --- | --- |
| [ReflectionExtensions](ReflectionExtensions) | Reflection helpers for reading and writing fields by name, including non-public ones. |
| [UnsafeAccessor](UnsafeAccessor) | Builds compiled field accessors via IL, trading the one-time emit cost for fast repeated access to a field (including non-public ones). |

## Delegates

| Name | Summary |
| --- | --- |
| [UnsafeAccessor.GetField&lt;TTarget, TField&gt;](UnsafeAccessor.GetField-2) | Reads a field of type *TField* from a *TTarget*. |
| [UnsafeAccessor.SetField&lt;TTarget, TField&gt;](UnsafeAccessor.SetField-2) | Writes a field of type *TField* on a *TTarget*. |


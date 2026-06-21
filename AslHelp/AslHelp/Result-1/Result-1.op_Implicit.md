[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [Result&lt;TValue&gt;](Result-1) › implicit operator

# Result&lt;TValue&gt;.implicit operator

## Overload 1

Wraps *error* as a failed result.

```csharp
public static implicit operator Result<TValue>(ResultError error)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `error` | [ResultError](ResultError) | The failure to carry. |

**Returns:** [Result&lt;TValue&gt;](Result-1)

**Source:** [Result{T}.cs](https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result%7BT%7D.cs#L73) <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result%7BT%7D.cs#L73" title="Go to source: Result{T}.cs">≣↗︎</a></sup>

## Overload 2

Captures *exception* as a failed result.

```csharp
public static implicit operator Result<TValue>(Exception exception)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `exception` | Exception | The exception to wrap. |

**Returns:** [Result&lt;TValue&gt;](Result-1)

**Source:** [Result{T}.cs](https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result%7BT%7D.cs#L83) <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result%7BT%7D.cs#L83" title="Go to source: Result{T}.cs">≣↗︎</a></sup>

## Overload 3

Wraps *value* as a successful result.

```csharp
public static implicit operator Result<TValue>(TValue value)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `value` | TValue | The success value. |

**Returns:** [Result&lt;TValue&gt;](Result-1)

**Source:** [Result{T}.cs](https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result%7BT%7D.cs#L64) <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result%7BT%7D.cs#L64" title="Go to source: Result{T}.cs">≣↗︎</a></sup>


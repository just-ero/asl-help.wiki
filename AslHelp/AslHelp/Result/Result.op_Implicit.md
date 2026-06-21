[Home](Home) › [API Reference](Documentation) › [AslHelp](AslHelp) › [Result](Result) › implicit operator

# Result.implicit operator

## Overload 1

Wraps *error* as a failed result.

```csharp
public static implicit operator Result(ResultError error)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `error` | [ResultError](ResultError) | The failure to carry. |

**Returns:** [Result](Result)

**Source:** [Result.cs](https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result.cs#L58) <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result.cs#L58" title="Go to source: Result.cs">≣↗︎</a></sup>

## Overload 2

Captures *exception* as a failed result.

```csharp
public static implicit operator Result(Exception exception)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `exception` | Exception | The exception to wrap. |

**Returns:** [Result](Result)

**Source:** [Result.cs](https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result.cs#L68) <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp/Result.cs#L68" title="Go to source: Result.cs">≣↗︎</a></sup>


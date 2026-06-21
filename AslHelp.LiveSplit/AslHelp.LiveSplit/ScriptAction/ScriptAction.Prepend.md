[Home](Home) › [API Reference](Documentation) › [AslHelp.LiveSplit](AslHelp.LiveSplit) › [ScriptAction](ScriptAction) › Prepend

# ScriptAction.Prepend <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp.LiveSplit/ScriptAction.cs#L77" title="Go to source: ScriptAction.cs">≣↗︎</a></sup>

Prepends *code* to the action's [Body](ScriptAction.Body). Call [Recompile()](ScriptAction.Recompile) to apply the change to the running script.

```csharp
public ScriptAction Prepend(string code)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `code` | string | The code to prepend. |

**Returns:** [ScriptAction](ScriptAction)


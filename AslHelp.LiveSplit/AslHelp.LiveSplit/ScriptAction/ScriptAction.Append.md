[Home](Home) › [API Reference](Documentation) › [AslHelp.LiveSplit](AslHelp.LiveSplit) › [ScriptAction](ScriptAction) › Append

# ScriptAction.Append <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp.LiveSplit/ScriptAction.cs#L66" title="Go to source: ScriptAction.cs">≣↗︎</a></sup>

Appends *code* to the action's [Body](ScriptAction.Body). Call [Recompile()](ScriptAction.Recompile) to apply the change to the running script.

```csharp
public ScriptAction Append(string code)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `code` | string | The code to append. |

**Returns:** [ScriptAction](ScriptAction)


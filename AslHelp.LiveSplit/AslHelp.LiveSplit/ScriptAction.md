[Home](Home) › [API Reference](Documentation) › [AslHelp.LiveSplit](AslHelp.LiveSplit) › ScriptAction

# ScriptAction class <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp.LiveSplit/ScriptAction.cs#L14" title="Go to source: ScriptAction.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp.LiveSplit  
> **Namespace:** [AslHelp.LiveSplit](AslHelp.LiveSplit)

Represents a single ASL script action (e.g. `startup`, `update`, `split`) and supports injecting code into it via [Append(string)](ScriptAction.Append) and [Prepend(string)](ScriptAction.Prepend).

```csharp
public sealed class ScriptAction
```

**Inheritance:** object → ScriptAction

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [Body](ScriptAction.Body) | string | Gets the current source code of the action's body. |
| [Line](ScriptAction.Line) | int | Gets the 1-based line at which the action's body begins in the script file. |
| [Module](ScriptAction.Module) | Module | Gets the module the action was compiled into, or [null](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null) when unavailable. |
| [Name](ScriptAction.Name) | string | Gets the name of the action. |

## Methods

| Name | Summary |
| --- | --- |
| [Append](ScriptAction.Append) | Appends *code* to the action's [Body](ScriptAction.Body). Call [Recompile()](ScriptAction.Recompile) to apply the change to the running script. |
| [Prepend](ScriptAction.Prepend) | Prepends *code* to the action's [Body](ScriptAction.Body). Call [Recompile()](ScriptAction.Recompile) to apply the change to the running script. |
| [Recompile](ScriptAction.Recompile) | Compiles the current [Body](ScriptAction.Body) and swaps it in as the script's method for this action, so subsequent runs execute the modified code. |


[Home](Home) › [API Reference](Documentation) › [AslHelp.LiveSplit.Asl.Attach](AslHelp.LiveSplit.Asl.Attach) › ScriptContext

# ScriptContext class <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp.LiveSplit/ScriptContext.cs#L19" title="Go to source: ScriptContext.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp.LiveSplit  
> **Namespace:** [AslHelp.LiveSplit.Asl.Attach](AslHelp.LiveSplit.Asl.Attach)

Provides access to the attached ASL script: its path, actions, variables, settings, and the action that loaded asl-help.

```csharp
public sealed class ScriptContext
```

**Inheritance:** object → ScriptContext

## Properties

| Name | Type | Summary |
| --- | --- | --- |
| [Actions](ScriptContext.Actions) | [ScriptActions](ScriptActions) | Gets the actions of the attached script. |
| [CallingAction](ScriptContext.CallingAction) | string | Gets the name of the ASL action that loaded asl-help (always `startup`). |
| [Current](ScriptContext.Current) | IDictionary&lt;string, object&gt; | Gets the state's `current` dictionary, or [null](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/null) before the script has a state. |
| [Game](ScriptContext.Game) | Process | Gets or sets the game process tracked by the script. |
| [Path](ScriptContext.Path) | string | Gets the full path of the running script file. |
| [SettingsBuilder](ScriptContext.SettingsBuilder) | [SettingsBuilder](SettingsBuilder) | Gets the settings builder for the attached script. |
| [Vars](ScriptContext.Vars) | IDictionary&lt;string, object&gt; | Gets the script's `vars` dictionary. |


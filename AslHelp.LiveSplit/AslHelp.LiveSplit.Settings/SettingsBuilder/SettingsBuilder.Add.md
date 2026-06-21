[Home](Home) › [API Reference](Documentation) › [AslHelp.LiveSplit.Settings](AslHelp.LiveSplit.Settings) › [SettingsBuilder](SettingsBuilder) › Add

# SettingsBuilder.Add

## Overload 1

Adds each entry as a setting whose id is the key and label is the value.

```csharp
public void Add(Dictionary<string, string> settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `settings` | Dictionary&lt;string, string&gt; | The id-to-label settings to add. |

**Source:** [SettingsBuilder.cs](https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp.LiveSplit/Settings/SettingsBuilder.cs#L19) <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp.LiveSplit/Settings/SettingsBuilder.cs#L19" title="Go to source: SettingsBuilder.cs">≣↗︎</a></sup>

## Overload 2

Adds settings from a 2-D array where each row supplies one to five values describing a setting (id, state, label, parent, tooltip).

```csharp
public void Add(dynamic?[,] settings)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `settings` | dynamic[,] | The settings rows to add. |

**Source:** [SettingsBuilder.cs](https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp.LiveSplit/Settings/SettingsBuilder.cs#L33) <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp.LiveSplit/Settings/SettingsBuilder.cs#L33" title="Go to source: SettingsBuilder.cs">≣↗︎</a></sup>


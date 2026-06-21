[Home](Home) › [API Reference](Documentation) › [AslHelp.LiveSplit.Settings](AslHelp.LiveSplit.Settings) › SettingsBuilder

# SettingsBuilder class <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/core/AslHelp.LiveSplit/Settings/SettingsBuilder.Xml.cs#L10" title="Go to source: SettingsBuilder.Xml.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp.LiveSplit  
> **Namespace:** [AslHelp.LiveSplit.Settings](AslHelp.LiveSplit.Settings)

Builds the script's settings tree, forwarding entries to LiveSplit's ASLSettingsBuilder.

```csharp
public sealed class SettingsBuilder
```

**Inheritance:** object → SettingsBuilder

## Constructors

| Name | Summary |
| --- | --- |
| [SettingsBuilder](SettingsBuilder.SettingsBuilder) | Builds the script's settings tree, forwarding entries to LiveSplit's ASLSettingsBuilder. |

## Methods

| Name | Summary |
| --- | --- |
| [Add](SettingsBuilder.Add) | Adds each entry as a setting whose id is the key and label is the value. |
| [FromJson](SettingsBuilder.FromJson) | Loads settings from the JSON file at *path* and adds them. |
| [FromXml](SettingsBuilder.FromXml) | Loads settings from the XML file at *path* and adds them. |


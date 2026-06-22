[Home](Home) › [API Reference](Documentation) › [AslHelp.Memory.Win32](AslHelp.Memory.Win32) › MemoryRangeType

# MemoryRangeType enum <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/memory/AslHelp.Memory/Win32/enums/MemoryRangeType.cs#L15" title="Go to source: MemoryRangeType.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp.Memory  
> **Namespace:** [AslHelp.Memory.Win32](AslHelp.Memory.Win32)

Provides memory page type constants.

```csharp
public enum MemoryRangeType : uint
```

## Remarks

For further information see: <i>[ MEMORY_BASIC_INFORMATION structure (winnt.h) ](https://docs.microsoft.com/windows/win32/api/winnt/ns-winnt-memory_basic_information#members)</i>

## Fields

| Name | Type | Summary |
| --- | --- | --- |
| [Image](MemoryRangeType.Image) | [MemoryRangeType](MemoryRangeType) | Indicates that the memory pages within the region are mapped into the view of an image section. |
| [Mapped](MemoryRangeType.Mapped) | [MemoryRangeType](MemoryRangeType) | Indicates that the memory pages within the region are mapped into the view of a section. |
| [Private](MemoryRangeType.Private) | [MemoryRangeType](MemoryRangeType) | Indicates that the memory pages within the region are private. |


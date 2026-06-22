[Home](Home) › [API Reference](Documentation) › [AslHelp.Memory.Win32](AslHelp.Memory.Win32) › MemoryRangeState

# MemoryRangeState enum <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/memory/AslHelp.Memory/Win32/enums/MemoryRangeState.cs#L15" title="Go to source: MemoryRangeState.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp.Memory  
> **Namespace:** [AslHelp.Memory.Win32](AslHelp.Memory.Win32)

Provides memory page state constants.

```csharp
public enum MemoryRangeState : uint
```

## Remarks

For further information see: <i>[ Memory Protection Constants ](https://docs.microsoft.com/windows/win32/memory/memory-protection-constants#constants)</i>

## Fields

| Name | Type | Summary |
| --- | --- | --- |
| [Commit](MemoryRangeState.Commit) | [MemoryRangeState](MemoryRangeState) | Allocates memory charges for the specified reserved memory pages. |
| [Decommit](MemoryRangeState.Decommit) | [MemoryRangeState](MemoryRangeState) | Decommits a range of the process' virtual address space. |
| [LargePages](MemoryRangeState.LargePages) | [MemoryRangeState](MemoryRangeState) | Allocates memory using large page support. |
| [Physical](MemoryRangeState.Physical) | [MemoryRangeState](MemoryRangeState) | Reserves an address range that can be used to map Address Windowing Extensions pages. |
| [Release](MemoryRangeState.Release) | [MemoryRangeState](MemoryRangeState) | Releases a range of the process' virtual address space. |
| [Reserve](MemoryRangeState.Reserve) | [MemoryRangeState](MemoryRangeState) | Reserves a range of the process' virtual address space. |
| [Reset](MemoryRangeState.Reset) | [MemoryRangeState](MemoryRangeState) | Indicates that data in the memory range is no longer of interest. |
| [ResetUndo](MemoryRangeState.ResetUndo) | [MemoryRangeState](MemoryRangeState) | Indicates that the data in the specified memory range is of interest to the caller and attempts to reverse the effects of [Reset](MemoryRangeState.Reset). |
| [TopDown](MemoryRangeState.TopDown) | [MemoryRangeState](MemoryRangeState) | Allocates memory at the highest possible address. |
| [WriteWatch](MemoryRangeState.WriteWatch) | [MemoryRangeState](MemoryRangeState) | Causes the system to track pages that are written to in the allocated region. |


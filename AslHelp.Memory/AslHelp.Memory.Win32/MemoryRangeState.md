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

| Name | Value | Summary |
| --- | --- | --- |
| [Commit](MemoryRangeState.Commit) | `4096` | Allocates memory charges for the specified reserved memory pages. |
| [Decommit](MemoryRangeState.Decommit) | `16384` | Decommits a range of the process' virtual address space. |
| [LargePages](MemoryRangeState.LargePages) | `536870912` | Allocates memory using large page support. |
| [Physical](MemoryRangeState.Physical) | `4194304` | Reserves an address range that can be used to map Address Windowing Extensions pages. |
| [Release](MemoryRangeState.Release) | `32768` | Releases a range of the process' virtual address space. |
| [Reserve](MemoryRangeState.Reserve) | `8192` | Reserves a range of the process' virtual address space. |
| [Reset](MemoryRangeState.Reset) | `524288` | Indicates that data in the memory range is no longer of interest. |
| [ResetUndo](MemoryRangeState.ResetUndo) | `16777216` | Indicates that the data in the specified memory range is of interest to the caller and attempts to reverse the effects of [Reset](MemoryRangeState.Reset). |
| [TopDown](MemoryRangeState.TopDown) | `1048576` | Allocates memory at the highest possible address. |
| [WriteWatch](MemoryRangeState.WriteWatch) | `2097152` | Causes the system to track pages that are written to in the allocated region. |


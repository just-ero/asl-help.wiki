[Home](Home) › [API Reference](Documentation) › [AslHelp.Memory.Win32](AslHelp.Memory.Win32) › MemoryRangeProtect

# MemoryRangeProtect enum <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/memory/AslHelp.Memory/Win32/enums/MemoryRangeProtect.cs#L15" title="Go to source: MemoryRangeProtect.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp.Memory  
> **Namespace:** [AslHelp.Memory.Win32](AslHelp.Memory.Win32)

Provides memory-protection constants.

```csharp
public enum MemoryRangeProtect : uint
```

## Remarks

For further information see: <i>[ Memory Protection Constants ](https://docs.microsoft.com/windows/win32/memory/memory-protection-constants#constants)</i>

## Fields

| Name | Type | Summary |
| --- | --- | --- |
| [Execute](MemoryRangeProtect.Execute) | [MemoryRangeProtect](MemoryRangeProtect) | Enables execute access to the committed region of pages. |
| [ExecuteRead](MemoryRangeProtect.ExecuteRead) | [MemoryRangeProtect](MemoryRangeProtect) | Enables execute or read-only access to the committed region of pages. |
| [ExecuteReadWrite](MemoryRangeProtect.ExecuteReadWrite) | [MemoryRangeProtect](MemoryRangeProtect) | Enables execute, read-only, or read/write access to the committed region of pages. |
| [ExecuteWriteCopy](MemoryRangeProtect.ExecuteWriteCopy) | [MemoryRangeProtect](MemoryRangeProtect) | Enables execute, read-only, or copy-on-write access to a mapped view of a file mapping object. |
| [Guard](MemoryRangeProtect.Guard) | [MemoryRangeProtect](MemoryRangeProtect) | Pages in the region become guard pages. |
| [NoAccess](MemoryRangeProtect.NoAccess) | [MemoryRangeProtect](MemoryRangeProtect) | Disables all access to the committed region of pages. |
| [NoCache](MemoryRangeProtect.NoCache) | [MemoryRangeProtect](MemoryRangeProtect) | Sets all pages to be non-cachable. |
| [ReadOnly](MemoryRangeProtect.ReadOnly) | [MemoryRangeProtect](MemoryRangeProtect) | Enables read-only access to the committed region of pages. |
| [ReadWrite](MemoryRangeProtect.ReadWrite) | [MemoryRangeProtect](MemoryRangeProtect) | Enables read-only or read/write access to the committed region of pages. |
| [WriteCombine](MemoryRangeProtect.WriteCombine) | [MemoryRangeProtect](MemoryRangeProtect) | Sets all pages to be write-combined. |
| [WriteCopy](MemoryRangeProtect.WriteCopy) | [MemoryRangeProtect](MemoryRangeProtect) | Enables read-only or copy-on-write access to a mapped view of a file mapping object. |


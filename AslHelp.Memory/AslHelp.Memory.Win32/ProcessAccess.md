[Home](Home) › [API Reference](Documentation) › [AslHelp.Memory.Win32](AslHelp.Memory.Win32) › ProcessAccess

# ProcessAccess enum <sup><a href="https://github.com/ero-qt/asl-help/blob/dev/src/memory/AslHelp.Memory/Win32/enums/ProcessAccess.cs#L15" title="Go to source: ProcessAccess.cs">≣↗︎</a></sup>

> **Assembly:** AslHelp.Memory  
> **Namespace:** [AslHelp.Memory.Win32](AslHelp.Memory.Win32)

Provides process-specific access rights.

```csharp
[Flags]
public enum ProcessAccess : uint
```

## Remarks

For further information see: <i>[ Process Security and Access Rights ](https://learn.microsoft.com/windows/win32/procthread/process-security-and-access-rights)</i>

## Fields

| Name | Value | Summary |
| --- | --- | --- |
| [CreateProcess](ProcessAccess.CreateProcess) | `128` | Required to use this process as the parent process. |
| [CreateThread](ProcessAccess.CreateThread) | `2` | Required to create a thread in the process. |
| [Delete](ProcessAccess.Delete) | `65536` | Required to delete the object. |
| [DuplicateHandle](ProcessAccess.DuplicateHandle) | `64` | Required to duplicate a handle. |
| [QueryInformation](ProcessAccess.QueryInformation) | `1024` | Required to retrieve certain information about a process. |
| [QueryLimitedInformation](ProcessAccess.QueryLimitedInformation) | `4096` | Required to retrieve certain information about a process. |
| [ReadControl](ProcessAccess.ReadControl) | `131072` | Required to read information in the security descriptor for the object. |
| [SetInformation](ProcessAccess.SetInformation) | `512` | Required to set certain information about a process. |
| [SetLimitedInformation](ProcessAccess.SetLimitedInformation) | `8192` |  |
| [SetQuota](ProcessAccess.SetQuota) | `256` | Required to set memory limits. |
| [SetSessionId](ProcessAccess.SetSessionId) | `4` |  |
| [SuspendResume](ProcessAccess.SuspendResume) | `2048` | Required to suspend or resume a process. |
| [Synchronize](ProcessAccess.Synchronize) | `1048576` | The right to use the object for synchronization. |
| [Terminate](ProcessAccess.Terminate) | `1` | Required to terminate a process. |
| [VmOperation](ProcessAccess.VmOperation) | `8` | Required to perform an operation on the address space of a process. |
| [VmRead](ProcessAccess.VmRead) | `16` | Required to read memory in a process. |
| [VmWrite](ProcessAccess.VmWrite) | `32` | Required to write to memory in a process. |
| [WriteDac](ProcessAccess.WriteDac) | `262144` | Required to modify the DACL in the security descriptor for the object. |
| [WriteOwner](ProcessAccess.WriteOwner) | `524288` | Required to change the owner in the security descriptor for the object. |


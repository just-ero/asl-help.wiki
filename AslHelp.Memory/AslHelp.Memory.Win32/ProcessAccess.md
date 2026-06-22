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

| Name | Type | Summary |
| --- | --- | --- |
| [CreateProcess](ProcessAccess.CreateProcess) | [ProcessAccess](ProcessAccess) | Required to use this process as the parent process. |
| [CreateThread](ProcessAccess.CreateThread) | [ProcessAccess](ProcessAccess) | Required to create a thread in the process. |
| [Delete](ProcessAccess.Delete) | [ProcessAccess](ProcessAccess) | Required to delete the object. |
| [DuplicateHandle](ProcessAccess.DuplicateHandle) | [ProcessAccess](ProcessAccess) | Required to duplicate a handle. |
| [QueryInformation](ProcessAccess.QueryInformation) | [ProcessAccess](ProcessAccess) | Required to retrieve certain information about a process. |
| [QueryLimitedInformation](ProcessAccess.QueryLimitedInformation) | [ProcessAccess](ProcessAccess) | Required to retrieve certain information about a process. |
| [ReadControl](ProcessAccess.ReadControl) | [ProcessAccess](ProcessAccess) | Required to read information in the security descriptor for the object. |
| [SetInformation](ProcessAccess.SetInformation) | [ProcessAccess](ProcessAccess) | Required to set certain information about a process. |
| [SetLimitedInformation](ProcessAccess.SetLimitedInformation) | [ProcessAccess](ProcessAccess) |  |
| [SetQuota](ProcessAccess.SetQuota) | [ProcessAccess](ProcessAccess) | Required to set memory limits. |
| [SetSessionId](ProcessAccess.SetSessionId) | [ProcessAccess](ProcessAccess) |  |
| [SuspendResume](ProcessAccess.SuspendResume) | [ProcessAccess](ProcessAccess) | Required to suspend or resume a process. |
| [Synchronize](ProcessAccess.Synchronize) | [ProcessAccess](ProcessAccess) | The right to use the object for synchronization. |
| [Terminate](ProcessAccess.Terminate) | [ProcessAccess](ProcessAccess) | Required to terminate a process. |
| [VmOperation](ProcessAccess.VmOperation) | [ProcessAccess](ProcessAccess) | Required to perform an operation on the address space of a process. |
| [VmRead](ProcessAccess.VmRead) | [ProcessAccess](ProcessAccess) | Required to read memory in a process. |
| [VmWrite](ProcessAccess.VmWrite) | [ProcessAccess](ProcessAccess) | Required to write to memory in a process. |
| [WriteDac](ProcessAccess.WriteDac) | [ProcessAccess](ProcessAccess) | Required to modify the DACL in the security descriptor for the object. |
| [WriteOwner](ProcessAccess.WriteOwner) | [ProcessAccess](ProcessAccess) | Required to change the owner in the security descriptor for the object. |


---

title: "Beyond the Basic Process: New Findings in Windows 11"
date: 2026-12-29

description: "System DLL Mapping, Handle Inheritance, and Basic Process Capabilities."

categories:
  - Windows Internals

image:
  path: /assets/img/posts/BasicProcessCover.png
  alt: "Windows 11 basic process findings"

---

**Target Environment:** Windows 11 Pro Insider Preview  
**Target Build:** `10.0.29728.1002`  

---

## Introduction

This article presents new findings from my investigation of the Basic Process architecture in Windows 11.

The goal is to avoid repeating information that has already been extensively covered by other researchers and instead focus on my own observations and experiments. I also aim to independently verify previously published findings wherever possible.

All execution results presented in this article were obtained from real experiments on the target Windows environment. They are actual outputs captured from the tested processes, not simulated examples.

The investigation focuses on the following areas:

- The relationship between `SYSTEM_DLL_TYPE` and Basic Process Runtime initialization.
- The ability of `NtBpTerminateProcess` to operate on handles referring to other processes.
- Changes in handle inheritance behavior between Windows Insider builds 29716.1001 and 29728.1002.
- The relationship between PE Subsystem configurations and Basic Process behavior.

## 1. NtBpTerminateProcess: Terminating Another Process

During this investigation, I examined whether `NtBpTerminateProcess` can operate on a handle referring to a process other than the current Basic Process.

My experiment confirmed that it can.

The parent process opened Notepad and provided its process handle to the Basic Process through handle inheritance.

The Basic Process successfully received the handle and terminated the target process.

This demonstrates that `NtBpTerminateProcess` is not restricted to terminating the current process when an appropriate external process handle is available.

## 2. A New SYSTEM_DLL_TYPE Entry in Build 29728.1002

During my examination of the kernel in Windows 11 Pro Insider Preview build 29728.1002, an additional enumeration value was identified in `_SYSTEM_DLL_TYPE`:

```c
enum _SYSTEM_DLL_TYPE
{
    PsNativeSystemDll = 0,
    PsWowX86SystemDll = 1,
    PsWowChpeX86SystemDll = 2,
    PsChpeV2SystemDll = 3,
    PsVsmEnclaveRuntimeDll = 4,
    PsTrustedAppsRuntimeDll = 5,
    PsBasicProcessRuntimeDll = 6,

    PsSystemDllTotalTypes = 7
};
```

The newly observed entry is:

```c
PsBasicProcessRuntimeDll = 6
```

For comparison, the enumeration in Windows 11 26H2 (2026 Update, Germanium R3) is:

```c
enum _SYSTEM_DLL_TYPE
{
    PsNativeSystemDll = 0,
    PsWowX86SystemDll = 1,
    PsWowChpeX86SystemDll = 2,
    PsChpeV2SystemDll = 3,
    PsVsmEnclaveRuntimeDll = 4,
    PsTrustedAppsRuntimeDll = 5,

    PsSystemDllTotalTypes = 6
};
```

The comparison reveals the addition of a dedicated Basic Process Runtime entry in build 29728.1002.

## 3. Investigating PsMapSystemDlls

Previous research suggested that `bpdll.dll` is mapped by the kernel as a System DLL through `PsMapSystemDlls`.

To investigate this observation, I examined the process initialization path using kernel debugging on build 29728.1002.

The following call stack was captured:

```text
[0x0]   nt!PsMapSystemDlls+0x87   0xffffbaf7f964b540   0xfffff800ba6e7d64
[0x1]   nt!MiMapProcessExecutable+0x110   0xffffbaf7f964b5f0   0xfffff800ba7c7f79
[0x2]   nt!MmInitializeProcessAddressSpace+0x319   0xffffbaf7f964b6c0   0xfffff800ba4337da
[0x3]   nt!PspAllocateProcess+0x2736   0xffffbaf7f964b8c0   0xfffff800ba42ff94
[0x4]   nt!NtCreateUserProcess+0xc64   0xffffbaf7f964c1b0   0xfffff800ba36c265
```

This call stack shows that `PsMapSystemDlls` executes during process creation and address-space initialization.

The observed execution chain is:

```text
NtCreateUserProcess
        |
        v
PspAllocateProcess
        |
        v
MmInitializeProcessAddressSpace
        |
        v
MiMapProcessExecutable
        |
        v
PsMapSystemDlls
```

During further examination, the following calls were identified inside `PsMapSystemDlls`:

```asm
call ntkrnlmp!KiStackAttachProcess
call ntkrnlmp!PsWow64GetProcessNtdllType
call ntkrnlmp!PspMapSystemDll
call ntkrnlmp!KiUnstackDetachProcess
call ntkrnlmp!__security_check_cookie
```

The presence of `PsBasicProcessRuntimeDll` in the newer enumeration, combined with the captured call stack, provides an interesting direction for investigating how `bpdll.dll` is selected and mapped during Basic Process initialization.

## 4. Investigating PE Subsystem Behavior in Basic Process

Another part of this investigation focused on the relationship between the PE Subsystem field and Basic Process execution.

I wanted to determine whether changing the executable's PE Subsystem type could influence Basic Process behavior or provide functionality normally available to conventional Win32 applications.

To investigate this, I modified the PE Subsystem field and tested several different Subsystem configurations, including:

```text
IMAGE_SUBSYSTEM_WINDOWS_CUI
```

The purpose was to determine whether selecting different Subsystem types would cause Basic Process to initialize a different execution environment or expose additional functionality.

However, the results were consistent across the tested configurations.

Changing the PE Subsystem value did not produce any observable change in the Basic Process execution environment. The process continued to initialize successfully, but none of the tested configurations introduced additional runtime capabilities.

In particular, setting:

```text
IMAGE_SUBSYSTEM_WINDOWS_CUI
```

did not provide a conventional console environment or enable standard console output through functions such as `printf`.

Similarly, changing the Subsystem type did not provide a different Basic Process runtime or introduce additional Win32 functionality.

These experiments suggest that, for the tested build, the PE Subsystem field alone does not determine or expand the capabilities available to a Basic Process.

The Basic Process continues to operate through its dedicated runtime and kernel initialization mechanisms rather than simply inheriting the behavior associated with the executable's PE Subsystem value.

### 4.1. Output Handling

Since a conventional console environment was unavailable, I used an alternative output mechanism.

The parent process opens a log file before creating the Basic Process and makes its file handle available to the child through handle inheritance.

The Basic Process then writes its output using:

```c
NtBpWriteFile
```

This approach allows the Basic Process to record execution information without requiring `CreateFile`, a conventional Win32 console, or the standard `printf` infrastructure.

## 5. Handle Inheritance: An Important Difference Between Build 29716 and 29728

One of the most interesting observations concerns handle inheritance during Basic Process creation.

The earlier investigation published by TeamH4C examined:

```text
Windows 11 Pro Insider Preview
10.0.29716.1001
x64
```

In that build, the researcher successfully created a Basic Process using the Basic Process creation attribute.

However, enabling ordinary handle inheritance through:

```c
PROCESS_CREATE_FLAGS_INHERIT_HANDLES = 0x4
```

resulted in:

```text
STATUS_INVALID_PARAMETER
```

The researcher therefore used `DuplicateHandle` to provide the required handle to the child.

In my experiments on Windows 11 Pro Insider Preview build 29728.1002, I successfully created a Basic Process with handle inheritance enabled through `NtCreateUserProcess`.

### 5.1. Parent Process Results

The creator was executed with the following command:

```text
BpCreater.exe 6052
```

Here, `6052` is the PID of the target Notepad process, which is passed as an argument to `BpCreater.exe`.

The following output was captured from the creator:

**BpCreater.exe**

```text
[+] notepad.exe opened (0xB8)
[+] Logfile opened (0xBC)
[+] Basic process created: 0x00000000, PID=2820
```

The output confirms that:

- Notepad with PID `6052` was opened, and its handle was `0xB8`.
- The log file was opened, and its handle was `0xBC`.
- Basic Process creation completed successfully with `STATUS_SUCCESS`.
- The newly created Basic Process received PID `2820`.

The handles have different purposes:

| Handle | Object | Purpose |
|---|---|---|
| `0xB8` | Notepad Process | Process handle supplied to the Basic Process |
| `0xBC` | Log file | File handle used for recording Basic Process output |

### 5.2. Basic Process Results

After creation, the Basic Process received the inherited Notepad process handle and successfully terminated the target process.

The following output was recorded in the log file by `BasicProcess.exe`:

```text
[+] [Basic Process] > Hello :)
[+] [Basic Process] > Handle received: 0xB8
[+] [Basic Process] > The process (6052) was successfully killed.
```

The result demonstrates that the Basic Process successfully used the inherited handle referring to Notepad.

No `NtOpenProcess` call was required inside the Basic Process.

### 5.3. Logging Through the Inherited File Handle

The second inherited handle, `0xBC`, belongs to the log file.

The Basic Process uses this handle with:

```c
NtBpWriteFile
```

This allows the process to write its execution output to the log file without requiring a console or an ordinary Win32 `CreateFile` implementation inside the child.

This experiment demonstrates both process-handle inheritance and file-handle inheritance in build 29728.1002.

### 5.4. Build Comparison

| Feature | Build 29716.1001 | Build 29728.1002 |
|---|---|---|
| Basic Process creation | Successful | Successful |
| Ordinary handle inheritance using `0x4` | Failed in the published test | Successful in my experiment |
| Separate `DuplicateHandle` approach | Successful | Not required for the tested inheritance case |
| File logging through supplied handles | Demonstrated | Demonstrated |
| Termination through another process handle | Not demonstrated in the referenced test | Successfully demonstrated in my experiment |

The difference in behavior between these two builds is worth further investigation.

In build 29716.1001, the published experiment relied on explicitly duplicating the required handle.

In build 29728.1002, ordinary handle inheritance through `NtCreateUserProcess` was successful in my experiment.

## 6. Conclusion

This investigation presents several new observations about Basic Process in Windows 11 Pro Insider Preview build 29728.1002.

The main findings are:

- `NtBpTerminateProcess` can terminate another process using a supplied process handle.
- A new `PsBasicProcessRuntimeDll` entry exists in the `_SYSTEM_DLL_TYPE` enumeration.
- Kernel debugging captured `PsMapSystemDlls` in the process initialization call stack.
- Changing different PE Subsystem types did not introduce additional functionality or alter the observed Basic Process behavior.
- Ordinary handle inheritance through `NtCreateUserProcess` succeeded in my build 29728.1002 experiment.
- An inherited file handle can be used with `NtBpWriteFile` to record Basic Process output.

These observations provide additional insight into Basic Process initialization, System DLL mapping, and the capabilities available through inherited handles.

### About the Next Part

The complete source code has intentionally not been included in this article because I plan to publish a separate part covering this subject in greater detail.

That follow-up article will include the complete implementation, source code, process creation logic, handle inheritance, logging mechanism, and the experiments discussed here.

All relevant code and implementation details will be presented in that next part.

---

## References

**[1] TeamH4C — Basic Process in Windows 11 Canary**

https://h4c.team/en/posts/115

**[2] nuf_cc — bpdll.dll System DLL Mapping Observation**

https://x.com/nuf_cc/status/2131145306351759427

**[3] Vergilius Project — SYSTEM_DLL_TYPE, Windows 11 26H2**

https://www.vergiliusproject.com/kernels/x64/windows-11/26h2/_SYSTEM_DLL_TYPE

---

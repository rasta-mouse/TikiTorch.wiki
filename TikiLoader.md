The TikiLoader is the core of TikiTorch and contains all the process injection code.

It's written as a .NET Class Library that can be used as a reference for additional projects.  These include the Tiki projects such as TikiSpawn, but can also be used in your own custom assemblies.

This provides a fast and easy way to just take process injection code "off-the-shelf", without having to worry about the intricacies of P/Invoke or the Windows APIs.

## Process Hollowing
`Hollower.cs` starts a new process, and uses the `ZwUnmapViewOfSection`/`ZwMapViewOfSection`/`ResumeThread` pattern to copy and run shellcode within that process.  It exposes several public methods such as `Hollow`, `HollowWithoutPid` and `HollowAs`.

## Create Remote Thread
`Injector.cs` starts a new process, and uses the `VirtualAllocEx`/`WriteProcessMemory`/`QueueUserAPC`/`ResumeThread` pattern to copy and run shellcode within that process.  It exposes several public methods such as `CRTInject`, `CRTInjectWithoutPid` and `CRTInjectAs`.

## QueueUserAPC
`Injector.cs` starts a new process, and uses the `VirtualAllocEx`/`WriteProcessMemory`/`CreateRemoteThread` pattern to copy and run shellcode within that process.  It exposes several public methods such as `QUAPCInject`, `QUAPCInjectWithoutPid` and `QUAPCInjectAs`.

## Methods
These public methods utilise the same process injection code in the background but create the initial process in different ways depending on your needs and situation.

### Hollow/CRTInject/QUAPCInject
Uses `CreateProcess` to start a process with PPID spoofing.

### (H/CRT/QUAPC)WithoutPid
Uses `CreateProcess` to start a process without PPID spoofing.  Useful when using with lateral movement where code exec happens in a different desktop session.

### (H/CRT/QUAPC)As
Uses `CreateProcessWithLogonW` to start a process with the specified username and password. Uses logon type `LogonWithProfile`.

### (H/CRT/QUAPC)AsSystem
Duplicates the token of a SYSTEM process and uses `CreateProcessAsUser` to start a process as SYSTEM.

### (H/CRT/QUAPC)Elevated
Uses `CreateProcessWithLogonW` with the Token Duplication UAC Bypass trick to create a new high integrity process.

## Usage
The default injection method in the TikiTorch projects is process hollowing. For instance:

```c#
var hollower = new Hollower();
hollower.Hollow(binary, shellcode, ppid);
```

To use an alternate injection method, simply replace the above with something like:

```c#
Injector.CRTInject(binary, shellcode, ppid);
```
or
```c#
Injector.QUAPCInject(binary, shellcode, ppid);
```
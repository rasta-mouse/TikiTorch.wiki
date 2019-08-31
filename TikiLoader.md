The TikiLoader is the core of TikiTorch and contains all the process injection code.

It's written as a .NET Class Library that can be used as a reference for additional projects.  These include the Tiki projects such as TikiSpawn, but can also be used in your own custom assemblies.

This provides a fast and easy way to just take process injection code "off-the-shelf", without having to worry about the intricacies of P/Invoke or the Windows APIs.

## Process Hollowing
`Hollower.cs` starts a new process, and uses the `ZwUnmapViewOfSection`/`ZwMapViewOfSection`/`ResumeThread` pattern to copy and run shellcode within that process.  It exposes several public methods such as `Hollow`, `HollowWithoutPid` and `HollowAs`.

These methods utilise the same process injection code in the background but create the initial process in different ways depending on your needs and situation.

### Hollow
Uses `CreateProcess` to start a process with PPID spoofing.
### HollowWithoutPid
Uses `CreateProcess` to start a process without PPID spoofing.  Useful when using with lateral movement where code exec happens in a different desktop session.
### HollowAs
Uses `CreateProcessWithLogonW` to start a process with the specified username and password. Uses logon type `LogonWithProfile`.
### HollowAsSystem
Duplicates the token of a SYSTEM process and uses `CreateProcessAsUser` to start a process as SYSTEM.
### HollowElevated
Uses `CreateProcessWithLogonW` with the Token Duplication UAC Bypass trick to create a new high integrity process.

## Create Remote Thread
`Injector.cs`
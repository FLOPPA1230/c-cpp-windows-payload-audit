# Comprehensive Technical Audit Report for 100 Windows C/C++ Code Files

## Result and General Summary

The comprehensive technical review of the 100 files written in C/C++ targeting the **Windows** operating system shows that these code samples focus primarily on **destructive, disruptive, and resource-exhaustion operations**, including: corrupting boot and startup structures (`MBR` / `GPT` / `BCD` / `UEFI`), corrupting file system structures (`$MFT`, `$UsnJrnl`, `$LogFile`), stopping or disabling security, system, and connectivity services and tools, modifying `Registry` keys, exhausting memory, threads, or graphics objects (`GDI`), and attempting to tamper with kernel policies and signatures.

At the same time, code inspection reveals that the **actual impact** of these files does not occur automatically upon execution in all cases, due to several core factors:
1. **Dependence on Privileges and Protection Mechanisms:** Most sensitive operations (modifying `HKLM` keys, direct access to disks/volumes, stopping protected services, or deleting `System32` and `drivers` files) require elevated privileges or `SYSTEM` privileges, and may be blocked by file protection (`WFP`/`WRP`), active file locks, or tamper protection (`Tamper Protection`).
2. **Programming Errors and Incomplete Files:** Several files contain syntax errors, missing includes/definitions, truncated sections, or incorrect parameter or loop calls, which prevents direct compilation of some of them or causes partial or complete execution failure.
3. **Logical and Environmental Conflicts:** Some commands invoke external tools not built-in by default, use command-line syntaxes that do not match the execution context, or execute temporally contradictory steps within the same function.

---

## Comprehensive Reference of Functions and Commands and What Each Function Does

Below is a literal explanation of the main functions (`Win32 API`, `ntdll.dll`, and standard `C/C++` functions) and commands used across this set and the role of each one:

### 1. Process, Thread, and Synchronization Management
* **`WinMain`**: The main entry point for graphical Windows applications; starts program execution and initializes threads or core tasks.
* **`CreateThread`**: Creates a new execution `Thread` inside the current process to run concurrently with the main thread.
* **`NtCreateThreadEx`**: A native function (`Native API`) from `ntdll.dll` (often called via `GetProcAddress`) to create a thread inside the current process or a remote process while passing advanced attributes.
* **`CreateRemoteThread`**: Creates an executing thread inside the address space of another process (`hProc`) after obtaining a suitable handle to it.
* **`NtQueueApcThread`**: A function from `ntdll.dll` that adds an asynchronous procedure call (`APC`) to the target thread's queue to run when the thread enters an `Alertable` wait state.
* **`OpenProcess`**: Opens a `HANDLE` to an existing process based on the process identifier (`PID`) and requested access rights.
* **`TerminateProcess`**: Immediately ends the process associated with the specified handle.
* **`TerminateThread`**: Immediately ends a specified thread (an unsafe function that may leave locks or resources unreleased).
* **`SetThreadPriority`**: Changes the scheduling priority of a thread (such as `THREAD_PRIORITY_TIME_CRITICAL`) to affect its share of CPU time.
* **`ResumeThread`**: Decrements the thread's `Suspend Count` to allow execution to continue.
* **`GetCurrentThread`**: Returns a pseudo-handle representing the currently executing thread.
* **`GetCurrentProcess`**: Returns a pseudo-handle representing the current process.
* **`WaitForSingleObject`**: Waits until the specified object (such as a thread handle) becomes `Signaled` or the wait time (`INFINITE`) elapses.
* **`Sleep`**: Temporarily pauses execution of the current thread for a specified number of milliseconds.
* **`CreateToolhelp32Snapshot` / `Process32First` / `Process32Next`**: Captures a snapshot of running processes and iterates through them one by one to obtain executable names and process identifiers (`PIDs`).
* **`EnumProcesses`**: Retrieves a list of active process identifiers (`PIDs`) in the system.

### 2. Memory, `Heap`, and `Handles` Management
* **`VirtualAlloc`**: Reserves or commits a region of virtual memory within the current process's address space with specified permissions (`PAGE_READWRITE` or others).
* **`VirtualAllocEx`**: Reserves or commits a region of virtual memory within another process (`hProc`), possibly with executable permissions (`PAGE_EXECUTE_READWRITE`).
* **`VirtualFree`**: Releases or decommits a region of virtual memory allocated via `VirtualAlloc`.
* **`NtAllocateVirtualMemory`**: A native function from `ntdll.dll` to allocate virtual memory in a specified process at a lower level than `VirtualAlloc`.
* **`NtFreeVirtualMemory`**: A native function from `ntdll.dll` to free allocated virtual memory.
* **`GetProcessHeap`**: Returns the handle to the `Default Heap` of the current process.
* **`HeapCreate`**: Creates a new `Private Heap` independent of the process's default heap.
* **`HeapAlloc`**: Allocates a memory block from the specified heap.
* **`HeapSize`**: Returns the actual allocated size of a memory block within a given heap.
* **`HeapFree`**: Frees a memory block that was allocated from a given heap.
* **`HeapDestroy`**: Destroys a heap created via `HeapCreate` and frees its memory.
* **`HeapCompact`**: Coalesces adjacent free blocks to reduce fragmentation inside the heap.
* **`HeapLock` / `HeapUnlock`**: Locks the heap to prevent other threads from accessing it temporarily, then unlocks it.
* **`HeapWalk`**: Iterates through entries and elements of the heap to inspect or process them.
* **`NtQuerySystemInformation`**: A function from `ntdll.dll` that queries various system information (such as kernel modules, handles, or `Pool Tags`) according to the query class.
* **`NtDuplicateObject`**: A function from `ntdll.dll` that duplicates a `HANDLE` and may close it in the source process when using `DUPLICATE_CLOSE_SOURCE`.
* **`CloseHandle`**: Closes an open handle (file, thread, process, device, etc.) and releases its associated resource.

### 3. Files, Disks, File Systems, and Device Control
* **`CreateFileA`**: Opens or creates a file, logical volume (`\\.\C:`), physical disk (`\\.\PhysicalDrive0`), device (`\\.\WMIDATA`, `\\.\TPM`), or object path.
* **`WriteFile`**: Writes data from a buffer to an open file, device, or volume.
* **`SetFilePointer`**: Moves the read/write pointer inside an open file or volume to a specified offset.
* **`DeleteFileA`**: Deletes an existing file from the file system.
* **`CopyFileA`**: Copies a file from a source path to a destination path.
* **`SetFileAttributesA`**: Modifies attributes of a file or folder (such as hidden `FILE_ATTRIBUTE_HIDDEN`, system `FILE_ATTRIBUTE_SYSTEM`, or read-only).
* **`FindFirstFileA` / `FindNextFileA` / `FindClose`**: Searches for files or paths matching a pattern, iterates through results, and closes the search handle.
* **`GetModuleFileNameA`**: Retrieves the full path of the executable file for the current module or process.
* **`GetLogicalDriveStringsA` / `GetDriveTypeA`**: Queries logical drive letters in the system and determines the type of each volume (`DRIVE_REMOVABLE`, `DRIVE_FIXED`, etc.).
* **`CreateSymbolicLinkA`**: Creates a `Symbolic Link` pointing to a target file or directory.
* **`DeviceIoControl`**: Sends a control code (`IOCTL` or `FSCTL`) to a driver, storage volume, or device to perform operations such as locking a volume, dismounting it, querying disk geometry, or sending control requests.

### 4. System `Registry`
* **`RegCreateKeyExA`**: Opens an existing key in the system registry or creates it if it does not exist, returning a handle to the key.
* **`RegOpenKeyExA`**: Opens an existing key in the system registry with specified permissions.
* **`RegSetValueExA`**: Sets or creates a value inside an open registry key (such as `REG_DWORD`, `REG_SZ`, `REG_EXPAND_SZ`, `REG_MULTI_SZ`, `REG_BINARY`).
* **`RegCloseKey`**: Closes a registry key handle after finishing its use.

### 5. Graphics (`GDI`), Display, Timers, Power, and Certificates
* **`GetDC` / `ReleaseDC`**: Obtains a display device context (`HDC`) for a window or the entire screen (`NULL`) and releases it after use.
* **`GetSystemMetrics`**: Queries system dimensions and metrics such as screen width and height (`SM_CXSCREEN`, `SM_CYSCREEN`).
* **`CreateCompatibleBitmap` / `CreateCompatibleDC` / `SelectObject`**: Creates a compatible bitmap and memory context and selects graphics objects into it.
* **`CreateSolidBrush` / `CreatePen` / `CreateRectRgn` / `CreateFontA`**: Creates `GDI` objects (brush, pen, region, font).
* **`Rectangle` / `Ellipse` / `TextOutA` / `BitBlt`**: Draws geometric shapes and text and copies graphics blocks to a display context.
* **`DeleteObject` / `DeleteDC`**: Deletes `GDI` objects and memory contexts to release their handles.
* **`EnumDisplaySettings` / `ChangeDisplaySettings`**: Queries display settings and changes resolution, color depth, or display mode.
* **`timeBeginPeriod` / `timeEndPeriod` / `timeSetEvent` / `timeGetTime`**: Multimedia (`winmm`) functions for controlling timer resolution, scheduling periodic events, and reading time.
* **`CreateWaitableTimer` / `SetWaitableTimer` / `CancelWaitableTimer`**: Creates, sets, and cancels a waitable timer.
* **`QueryPerformanceCounter` / `GetSystemInfo` / `NtQueryTimerResolution`**: Queries the high-resolution performance counter, processor information, or timer resolution.
* **`SetThreadExecutionState` / `SetSuspendState` / `ExitWindowsEx` / `InitiateSystemShutdownA` / `OpenProcessToken` / `LookupPrivilegeValueA` / `AdjustTokenPrivileges`**: Functions for managing execution state, enabling privileges (such as `SeShutdownPrivilege`), and shutting down, rebooting, or suspending.
* **`CertOpenStore` / `CertEnumCertificatesInStore` / `CertDeleteCertificateFromStore` / `CertAddSerializedElementToStore` / `CertCloseStore` / `WinVerifyTrust`**: Functions for managing certificate stores and verifying digital signatures.

### 6. Standard Functions and External Commands (`C/C++` & `system`)
* **`memset` / `memcpy` / `strlen` / `strcpy` / `strrchr` / `strstr` / `snprintf` / `rand` / `toupper`**: Standard C/C++ functions for manipulating memory and strings, formatting paths, generating random numbers, and converting characters.
* **`fopen` / `fprintf` / `fwrite` / `fclose`**: Standard functions for opening text or binary files, writing to them, and closing them.
* **`system`**: Passes a command string to the command interpreter (`cmd.exe`) to run commands such as `sc`, `net`, `reg`, `bcdedit`, `dism`, `wevtutil`, `fsutil`, `vssadmin`, `diskpart`, `gpupdate`, `certutil`, `pnputil`, `mountvol`, `wmic`, `wsl`, `taskkill`, `del`, and `rd`.

---

## Detailed Index of Files Number 1 to Number 100

The reviewed files are divided into ten sequential groups from **1 to 100** (documenting the literal functions and commands completely for the ten samples displayed in full in the session, and recording the idea, impacts, and patterns for the earlier files based on the completed review):

### First Group (Files 1 – 10)
1. **`ACTIVE DIRECTORY CACHE POISONER.txt`**: Targets Active Directory cache and settings and associated services and authentication (`system`, registry and file functions); high impact on domain environments when privileges are available.
2. **`ARRAY DISK DESTROYER.txt`**: Targets disk arrays, storage, and direct access (`CreateFileA`, `DeviceIoControl`, `WriteFile`, `system`); very high impact on data and disk integrity when privileges are available.
3. **`BIOS DESTROYER.txt`**: Targets boot and core system settings and components (`system`, file and registry functions); high impact on startup paths and settings when privileges are available.
4. **`BITLOCKER & ENCRYPTION KEY DESTROYER.txt`**: Targets `BitLocker` encryption settings and status and recovery keys (`system`, registry/file functions); high impact on encrypted drive protection when privileges are available.
5. **`BLUETOOTH - INFRARED DESTROYER.txt`**: Targets `Bluetooth` and infrared services, drivers, and settings (`system`, registry functions); moderate impact on short-range wireless connectivity.
6. **`BOOTLOADER REPLACER.txt`**: Targets the bootloader and initial boot sectors (`CreateFileA`, `WriteFile`, `system`); very high impact on system boot if writing succeeds.
7. **`CERTIFICATE CHAIN POISONER.txt`**: Targets certificate chains, trust stores, and verification (`Cert*`, `system`); high impact on digital trust and signature verification.
8. **`CLIPBOARD FLIPPER & KEYLOGGER POISON.txt`**: Targets the clipboard or input monitoring via system interfaces; moderate impact on clipboard data or input experience during execution.
9. **`COMMAND PROMPT - POWERSHELL - SHELL DESTROYER.txt`**: Targets `cmd`, `PowerShell`, and shell tools, files, and settings (`system`, registry and files); high impact on command and script execution.
10. **`COMS CHIP & BootROM KILLER + FIRMWARE MERGER.txt`**: Combines attempts to affect low-level settings/components with merging/writing data (`CreateFileA`, `WriteFile`, `system`); very high theoretical impact, with practical limits governed by protection and privileges.

### Second Group (Files 11 – 20)
11. **`CPU BURNER THERMAL THROTTLING.txt`**: Increases CPU usage via threads and compute loops (`CreateThread`, processing loops); moderate to high impact on CPU usage and thermal behavior during execution.
12. **`DEVICE MAPPER - DRIVER LOADER POISONER.txt`**: Targets driver loading, device mapping, and their paths (`CreateFileA`, `DeviceIoControl`, `system`); high impact on driver management when privileges are available.
13. **`DISK CONSUMER.txt`**: Consumes storage space by creating or writing large files (`CreateFileA`/`fopen`, `WriteFile`/`fwrite`); moderate to high impact on free disk space.
14. **`DLL LOADER & SIDE-LOADING POISONER.txt`**: Targets library loading mechanisms or paths; moderate to high impact on library loading in targeted contexts.
15. **`FAKE REGISTRY FLOODER.txt`**: Adds a large number of fake keys or values in the registry (`RegCreateKeyExA`, `RegSetValueExA`); moderate impact on registry size and organization.
16. **`FILE - IMAGE & VIDEO CORRUPTER.txt`**: Tampers with the content of files and media, image, or video files (`CreateFileA`/`fopen`, `WriteFile`/`fwrite`); high impact on targeted files' integrity.
17. **`FIREWALL & NETWORK DRIVER POISONER.txt`**: Targets firewall and network services, drivers, and settings (`system`, registry); high impact on network protection and connectivity when privileges are available.
18. **`FIRMWARE DESTROYER.txt`**: Targets components, files, or settings related to firmware (`system`, files/devices); high impact when privileges and matching paths are available.
19. **`GDI + MBR DESTROYER.txt`**: Combines `GDI` drawing/exhaustion with writing to the start of the disk (`GetDC`/`BitBlt`, `CreateFileA`, `WriteFile`); very high impact on display and system boot.
20. **`GLOBAL ACPI & BATTERY DESTROYER.txt`**: Targets power, `ACPI`, and battery settings (`system`, registry); moderate to high impact on power and battery management.

### Third Group (Files 21 – 30)
21. **`GPU BURNER.txt`**: Stresses the graphics processing unit via repeated graphical or compute operations; moderate to high impact on graphics performance and power draw.
22. **`HARD DISK PHYSICAL DESTROYER.txt`**: Targets physical disks directly via `PhysicalDrive` (`CreateFileA`, `DeviceIoControl`, `WriteFile`); very high destructive impact on data and system.
23. **`HYPERVISOR - VIRTUALIZATION DETECTION BREAKER.txt`**: Targets virtualization settings, features, or checks (`system`, registry); moderate to high impact on virtualization environments.
24. **`KEYBOARD - MOUSE DISABLER.txt`**: Disables keyboard and mouse devices, drivers, or services (`system`, registry/devices); high impact on input and system control.
25. **`KEYBOARD RANDOM KEYS (ALL LANGUAGES).txt`**: Generates random key inputs or simulated key presses; moderate impact on user experience and input during execution.
26. **`MBR + GPT DESTROYER.txt`**: Targets `MBR` and `GPT` partitioning structures on disks (`CreateFileA`, `WriteFile`, `DeviceIoControl`); very high destructive impact on partition tables and boot.
27. **`MBR DESTROYER.txt`**: Targets the Master Boot Record `MBR` on disk (`CreateFileA`, `SetFilePointer`, `WriteFile`); very high impact on system boot.
28. **`MSI INSTALLER & WINDOWS INSTALLER POISONER.txt`**: Targets the Windows `MSI` installer service and component (`system`, registry/files); moderate to high impact on installing or removing software.
29. **`NETWORK CARD & WIFI PROFILE DESTROYER.txt`**: Targets network adapters and `Wi-Fi` profiles (`system`, registry); moderate to high impact on network and wireless connectivity.
30. **`PAGEFILE - VIRTUAL MEMORY DESTROYER.txt`**: Targets the pagefile and virtual memory management (`system`, registry); high impact on memory management and crash dumps.

### Fourth Group (Files 31 – 40)
31. **`PATCHGUARD & KERNEL INTEGRITY BREAKER.txt`**: Targets kernel integrity and integrity checks (`bcdedit`, registry/system); high impact on security settings when privileges are available.
32. **`PRINT SPOOLER POISONER.txt`**: Targets the print spooler service, folder, and files (`system`, files/registry); moderate to high impact on printing service.
33. **`RAID DESTROYER.txt`**: Targets `RAID` array settings or disks (`CreateFileA`, `WriteFile`, `system`); very high impact on storage arrays when privileges are available.
34. **`RAM FLOODER.txt`**: Repeatedly allocates memory to consume RAM (`VirtualAlloc`/`NtAllocateVirtualMemory`, `memset`); high impact on system stability and memory during execution.
35. **`RANDOM KEY FILE ENCRYPTOR.txt`**: Encrypts files with a randomly generated key; high impact on accessing targeted files without the key.
36. **`Ransomware.txt`**: Targets files to encrypt them or disable their recovery; high impact on data if privileges and paths are available.
37. **`RDP - REMOTE ACCESS DESTROYER.txt`**: Targets Remote Desktop `RDP` services and settings (`system`, registry); moderate to high impact on remote access.
38. **`SCHEDULED TASK POISONER.txt`**: Targets scheduled tasks or creates/modifies/deletes tasks (`system`, files/registry); moderate to high impact on scheduling and auto-execution.
39. **`SOUND BLASTERSPEAKER DESTROYER.txt`**: Targets audio, speakers, or audio services (`system`, registry/files); moderate impact on audio output.
40. **`SYSTEM SETTINGS VANDAL.txt`**: Modifies Explorer and system policies, language, time zone, power, time/date, and display resolution (`NtCreateThreadEx`, `RegCreateKeyExA`, `RegSetValueExA`, `ChangeDisplaySettings`, `EnumDisplaySettings`, `system`); moderate to high impact, with a syntax error (`val =  rentanggal 1;`) preventing direct compilation.

### Fifth Group (Files 41 – 50)
41. **`TIMELINE POISONER (NTFS USN Journal + $MFT Corruption).txt`**: Attempts to lock and dismount volume `C:`, write to its beginning, delete the `USN` journal, write to NTFS metadata files (`$MFT`, `$UsnJrnl`, `$LogFile`, `$Bitmap`, `$Boot`), and run `chkdsk` (`NtCreateThreadEx`, `CreateFileA`, `DeviceIoControl`, `WriteFile`, `SetFilePointer`, `VirtualAlloc`, `system`); very high impact on file system integrity if successful, though internal NTFS files are often protected while running.
42. **`TLS-SSL SESSION CACHE POISONER.txt`**: Modifies `SCHANNEL` keys and TLS/SSL protocols in the registry and runs `certutil` and `gpupdate` (`CreateThread`, `RegCreateKeyExA`, `RegSetValueExA`, `system`); high impact on encryption settings and policies when privileges are available.
43. **`UEFI FILES DESTROYER.txt`**: Searches for `EFI` and boot files and paths to overwrite and delete them, using `GLOBALROOT`, `mountvol`, `bcdedit`, and `diskpart` (`NtCreateThreadEx`, `FindFirstFileA`, `FindNextFileA`, `FindClose`, `CreateFileA`, `WriteFile`, `DeleteFileA`, `VirtualAlloc`, `system`); very high impact on UEFI boot when privileges are available, with coding errors and path notes.
44. **`USB PORT KILLER.txt`**: Disables `USB` and `USBHUB` devices via `SetupDi*`, disables USB services in the registry, sends `IOCTL` to USB controllers, and attempts to delete `.sys` files and run `pnputil` (`NtCreateThreadEx`, `SetupDiGetClassDevsA`, `SetupDiEnumDeviceInfo`, `SetupDiSetClassInstallParamsA`, `SetupDiCallClassInstaller`, `SetupDiSetDevicePropertyW`, `SetupDiDestroyDeviceInfoList`, `RegOpenKeyExA`, `RegSetValueExA`, `CreateFileA`, `DeviceIoControl`, `DeleteFileA`, `system`); high impact on USB ports and devices, and does not physically raise voltage.
45. **`USB SPREADER SELF-REPLICATING.txt`**: Monitors removable drives every two seconds and copies itself onto them under names resembling system files while creating `autorun.inf` and `Desktop.ini` (`NtCreateThreadEx`, `GetModuleFileNameA`, `CopyFileA`, `SetFileAttributesA`, `GetLogicalDriveStringsA`, `GetDriveTypeA`, `fopen`, `fprintf`, `fclose`, `Sleep`); moderate to high impact on spreading via removable drives.
46. **`WINDOWS ACTIVATION () LICENSING DESTROYER.txt`**: Attempts to delete licensing and `spp` files, stops/disables `sppsvc` and `sppuinotify`, modifies the registry, runs `slmgr.vbs`, and creates a large `tokens.dat` file (`CreateThread`, `RegCreateKeyExA`, `RegSetValueExA`, `CreateFileA`, `VirtualAlloc`, `WriteFile`, `system`); moderate to high impact on activation status and licensing files.
47. **`WINDOWS APP LOCKER DESTROYER.txt`**: Stops/disables `AppIDSvc` and `AppLocker`, attempts to delete their files, modifies the registry for `AppLocker` and `SRP`, and runs `GPUpdate /force` (`CreateThread`, `RegCreateKeyExA`, `RegSetValueExA`, `system`); moderate to high impact, with a quote error preventing direct compilation.
48. **`WINDOWS AUDIO COMPLETE DESTROYER.txt`**: Stops/disables audio services, attempts to delete audio files and drivers, modifies the registry and `Drivers32`, and invokes `nircmd` (`CreateThread`, `RegCreateKeyExA`, `RegSetValueExA`, `system`); moderate to high impact on audio, relying on external tool `nircmd`.
49. **`WINDOWS BOOT CONFIGURATION DATA (BCD) COMPLETE WIPE.txt`**: Attempts to delete `BCD` and `bootmgr` files, writes zero to the start of `C:`, deletes `bcdedit` entries, writes to `BCD` and `bootmgr`, and wipes a partition mounted via `mountvol` (`CreateThread`, `CreateFileA`, `SetFilePointer`, `WriteFile`, `system`); very high impact on system boot when privileges are available.
50. **`WINDOWS CONTAINER - DOCKER DESTROYER.txt`**: Stops/disables Docker services, attempts to stop/delete containers, images, files, and folders, creates `layer.tar` (100 MB), and disables container features via `dism`.
    * **Functions and Commands and What Each Does:** `WinMain` (entry point), `CreateThread` (creates `ContainerKiller` thread), `GetCurrentThread` (current thread handle), `WaitForSingleObject` (waits until `INFINITE`), `system` (executes `net`, `sc`, `docker`, `del`, `dism` commands), `CreateFileA` (opens/creates `layer.tar`), `VirtualAlloc` (allocates 100 MB), `memset` (fills with `0xDE`), `WriteFile` (writes to file), `VirtualFree` (frees memory), `CloseHandle` (closes handle).
    * **Potential Impacts:** Disables the Docker environment and deletes its local data when privileges are available and consumes extra disk space, with some commands hindered by file locks or command-line syntax.

### Sixth Group (Files 51 – 60)
51. **`WINDOWS CRYPTO API DESTROYER.txt`**: Attempts to delete crypto libraries and folders, disables crypto providers in the registry, and starts opening `rsaenh.dll` for writing (code is truncated at this line).
    * **Functions and Commands and What Each Does:** `system` (deletes crypto files and folders), `RegCreateKeyExA` (opens/creates provider keys), `RegSetValueExA` (sets `Enabled = 0`), `RegCloseKey` (closes key), `CreateFileA` (opens `rsaenh.dll`).
    * **Potential Impacts:** Disables or weakens encryption and verification operations relying on affected providers and libraries when privileges are available, while the file remains incomplete programmatically and active system files are protected.
52. **`WINDOWS DEFENDER - AV COMPLETE OBLITERATION.txt`**: Stops/disables Defender and Security Center services and drivers, modifies the registry to disable real-time and behavioral protection, and attempts to delete Defender files.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `DefenderKiller` and waits), `system` (executes `net`, `sc`, `reg add`, `del` commands).
    * **Potential Impacts:** Weakens or disables protection when privileges are available and tamper protection is absent, with some delete commands potentially failing due to file locks or `del` switch ordering.
53. **`WINDOWS DEVICE - HARDWARE MANAGER DESTROYER.txt`**: Attempts to delete device management tools and libraries, modifies device installation restrictions, runs `pnputil` and `mountvol`, and sends an `IOCTL` to `\\.\WMIDATA`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `DeviceManagerKiller` and waits), `system` (deletes files and runs `pnputil` and `mountvol`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifies `DeviceInstall\Restrictions`), `CreateFileA` (opens `\\.\WMIDATA`), `memset` (fills 1024 bytes with `0xFF`), `DeviceIoControl` (sends `0x10000000`), `CloseHandle` (closes handle).
    * **Potential Impacts:** Disables device and driver management and affects mount points with administrative privileges, with potential blocks against touching active system libraries.
54. **`WINDOWS DEVICE GUARD & HVCI DESTROYER.txt`**: Modifies `DeviceGuard` and `HVCI` keys in the registry and runs `bcdedit`, `dism`, `wmic`, and `reg add` commands to disable virtualization features and associated protections.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `HVCIKiller` and waits), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifies `DeviceGuard` and `HVCI` values and application path), `system` (executes disable commands).
    * **Potential Impacts:** Weakens or disables `VBS` and `HVCI` features when privileges are available (often requiring a reboot), and may be blocked if settings are locked.
55. **`WINDOWS ERROR REPORTING & CRASH DUMP POISONER.txt`**: Stops/disables `WerSvc`, deletes and recreates `WER` folders, clears `WER` logs, disables reporting in the registry, and creates thousands of fake files.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `ErrorReportingPoison` and waits), `system` (stops/disables service, deletes files, clears logs, modifies registry), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (sets `Disabled` and `DefaultConsent`), `snprintf` (formats file names), `memset` (fills data), `fopen`, `fwrite`, `fclose` (creates, writes, and closes fake files).
    * **Potential Impacts:** Disables error reporting, deletes previous crash data, and consumes disk space.
56. **`WINDOWS EVENT LOG DESTROYER.txt`**: Dynamically calls `NtCreateThreadEx` to run `EventLogDestroyer`, clears logs via `wevtutil`, deletes log files, overwrites specific log files, stops/disables `EventLog` and `wecsvc`, modifies the registry, and deletes the `USN` journal.
    * **Functions and Commands and What Each Does:** `WinMain`, `GetModuleHandleA` (gets `ntdll.dll` handle), `GetProcAddress` (gets `NtCreateThreadEx` address), `pNCTE` (`NtCreateThreadEx` to create thread), `WaitForSingleObject` (waits for thread), `system` (`wevtutil`, `del`, `net`, `sc`, `fsutil` commands), `CreateFileA`, `VirtualAlloc`, `memset`, `WriteFile`, `VirtualFree`, `CloseHandle` (overwrites log files with `0xDE` and frees resources), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifies `MaxSize` and `Retention`).
    * **Potential Impacts:** Corrupts or hides logs and evidence if execution succeeds, though `EventLog` service protection and active file locks often limit this.
57. **`WINDOWS FILE SYSTEM FILTER & MINIFILTER DESTROYER.txt`**: Attempts to delete `.sys` files and filter drivers, sets `Start` for `FltMgr` to `4`, and runs `fltmc` commands.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `MiniFilterKiller` and waits), `system` (deletes drivers and runs `fltmc`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (sets `Start = 4` for `FltMgr`).
    * **Potential Impacts:** Disables file filters when privileges are available, and can severely harm system stability or boot if unlocked core drivers are deleted, while protected or active drivers resist deletion.
58. **`WINDOWS FONT - TEXT RENDERING DESTROYER.txt`**: Deletes fonts, `FNTCACHE.DAT`, and caches, stops/disables `FontCache` services, creates 1000 fake font files, adds 500 registry entries, and disables font features via `dism`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `FontDestroyer` and waits), `system` (deletes files, stops services, disables features), `snprintf`, `memset`, `fopen`, `fwrite`, `fclose` (creates fake font files), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (adds registry entries).
    * **Potential Impacts:** Distorts text and font rendering and increases disk space usage, while active fonts remain protected.
59. **`WINDOWS GDI OBJECT & HANDLE LEAKER.txt`**: Runs 8 threads that create `GDI` objects and draw on screen while freeing only a very small fraction (~5%) of them.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (creates 8 threads and waits), `GetDC`, `ReleaseDC` (display context), `GetSystemMetrics` (screen dimensions), `CreateCompatibleBitmap`, `CreateCompatibleDC`, `SelectObject`, `CreateSolidBrush`, `CreatePen`, `CreateRectRgn`, `CreateFontA` (creates and selects `GDI` objects), `Rectangle`, `Ellipse`, `TextOutA`, `BitBlt` (drawing and copying to screen), `DeleteObject`, `DeleteDC` (partial resource deletion), `Sleep` (10 ms pause).
    * **Potential Impacts:** Exhausts `GDI` objects, distorts the display, and slows or crashes graphical applications during execution.
60. **`WINDOWS HEAP - MEMORY MANAGER POISONER.txt`**: Runs 16 threads that allocate and free memory and heap, lock the heap, and walk its entries to fill them with `0xFF`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (creates 16 threads and waits), `GetModuleHandleA`, `GetProcAddress` (gets `ntdll` functions), `NtAllocateVirtualMemory`, `NtFreeVirtualMemory` (virtual allocate/free), `GetProcessHeap`, `HeapAlloc`, `HeapFree`, `HeapCompact`, `HeapLock`, `HeapWalk`, `HeapUnlock` (manages and processes heap), `memset` (fills with `0xFF`), `Sleep` (10 ms pause).
    * **Potential Impacts:** Exhausts process memory, stresses the memory manager, and may crash the process due to writing inside heap blocks during `HeapWalk`.

### Seventh Group (Files 61 – 70)
61. **`WINDOWS HEAP CORRUPTION & MEMORY POOL POISONER.txt`**: Runs 32 threads that create and destroy heaps and allocate large blocks via `NtAllocateVirtualMemory` and fill them without freeing.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (creates 32 threads and waits), `GetModuleHandleA`, `GetProcAddress`, `NtAllocateVirtualMemory` (allocates virtual memory), `HeapCreate`, `HeapAlloc`, `HeapSize`, `HeapFree`, `HeapDestroy` (creates, manages, and destroys heaps), `memset` (fills with `0xCC`, `0xFF`, `0xAA`, and `0xDE`).
    * **Potential Impacts:** Exhausts virtual and physical memory and stresses the user-mode heap manager (without directly accessing the kernel pool).
62. **`WINDOWS HIBERNATION - SLEEP STATE DESTROYER.txt`**: Disables hibernation via `powercfg`, deletes `hiberfil.sys`, `winresume`, and `hidkbd.sys` and `hidmou.sys` drivers, and modifies the registry and power timers.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `HibernateKiller` and waits), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifies hibernation settings in registry), `system` (executes `powercfg`, `del`, `reg add` commands).
    * **Potential Impacts:** Disables hibernation and changes power timers when privileges are available, and may disable HID input devices after reboot if their drivers are deleted.
63. **`WINDOWS I()O MANAGER & DRIVER DISPATCH DESTROYER.txt`**: Queries pool tags (`SystemPoolTagInformation`), allocates memory, attempts to send an `IOCTL` to `\\.\Global\NtControl`, and attempts to delete `*.sys` files.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `IOManagerKiller` and waits), `GetModuleHandleA`, `GetProcAddress`, `NtQuerySystemInformation` (class 8 query), `VirtualAlloc`, `memset` (allocates and fills memory), `CreateFileA`, `DeviceIoControl`, `CloseHandle` (communicates with `\\.\Global\NtControl` using code `0x99999999`), `system` (deletes `*.sys`).
    * **Potential Impacts:** Severe damage to boot and drivers if deleting `*.sys` succeeds with administrative privileges, while the query does not directly touch the kernel I/O manager.
64. **`WINDOWS KERBEROS & AUTHENTICATION DESTROYER.txt`**: Stops/disables Kerberos and `kdc` services, attempts to delete authentication libraries/drivers, modifies the registry, and clears `klist` tickets, `cmdkey` data, and `Credentials`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `KerberosKiller` and waits), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifies Kerberos settings), `system` (executes `net`, `sc`, `del`, `klist`, `reg add`, `cmdkey` commands).
    * **Potential Impacts:** Clears stored credentials and tickets and changes authentication settings when privileges are available, while sensitive system files often remain protected.
65. **`WINDOWS KERNEL APC & IRQ POISONER.txt`**: Enumerates processes via `EnumProcesses`, opens them, and attempts to create remote threads or allocate executable memory and fill it with `0xCC`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `APCPoison` and waits), `GetModuleHandleA`, `GetProcAddress`, `NtQueueApcThread`, `NtCreateThreadEx` (defined/called `ntdll` functions), `EnumProcesses` (gets `PIDs`), `OpenProcess` (opens process), `CreateRemoteThread` (remote thread), `VirtualAllocEx`, `CloseHandle`, `Sleep`.
    * **Potential Impacts:** Crashes or terminates opened user-mode processes, with coding errors preventing direct compilation, and the code does not handle kernel `APC` or `IRQ`.
66. **`WINDOWS KERNEL DRIVER SIGNATURE - WHQL DESTROYER.txt`**: Modifies `CI\Policy` keys, attempts to delete `CodeIntegrity`, `catroot`, and `spp` files, modifies `bcdedit`, creates 500 fake `.cat` files, and invokes `signtool` and `certutil`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `DriverSignatureKiller` and waits), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifies `CI\Policy`), `snprintf`, `memset`, `fopen`, `fwrite`, `fclose` (creates fake `.cat` files), `system` (`del`, `bcdedit`, `signtool`, `certutil` commands).
    * **Potential Impacts:** Weakens code integrity policies and boot settings when privileges are available and file protection is absent.
67. **`WINDOWS KERNEL MODULE - DRIVER ENUMERATION DESTROYER.txt`**: Queries loaded modules via `NtQuerySystemInformation` (class 11) and attempts to overwrite and delete driver files in `System32\drivers`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `KernelModuleKiller` and waits), `GetModuleHandleA`, `GetProcAddress`, `NtQuerySystemInformation` (queries modules), `snprintf`, `strrchr` (formats driver path), `CreateFileA`, `VirtualAlloc`, `memset`, `WriteFile`, `VirtualFree`, `CloseHandle`, `DeleteFileA` (overwriting and deleting), `system` (deletes `*.sys`).
    * **Potential Impacts:** Very severe damage to system boot and stability when privileges are available and file locks are bypassed.
68. **`WINDOWS KERNEL OBJECT & HANDLE POISONER.txt`**: Queries handles via `NtQuerySystemInformation` (class 16), calls `NtDuplicateObject` with `DUPLICATE_CLOSE_SOURCE`, and allocates temporary memory.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `KernelObjectPoison` and waits), `GetModuleHandleA`, `GetProcAddress`, `NtQuerySystemInformation` (queries handles), `NtDuplicateObject` (duplicates/closes handles), `VirtualAlloc`, `memset`, `VirtualFree`, `CloseHandle`, `Sleep`.
    * **Potential Impacts:** Affects current process stability and may close or corrupt handles inside the process itself, without directly touching kernel objects of other processes.
69. **`WINDOWS MFT - NTFS MASTER FILE TABLE DESTROYER.txt`**: Attempts to lock and dismount volume `C:`, write to its beginning, write to `$MFT`, `$MFTMirr`, `$LogFile`, and `$Volume`, and run `chkdsk`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject` (runs `MFTDestroyer` and waits), `CreateFileA`, `DeviceIoControl`, `VirtualAlloc`, `memset`, `SetFilePointer`, `WriteFile`, `VirtualFree`, `CloseHandle` (accessing and writing to the volume and NTFS files), `system` (`chkdsk`).
    * **Potential Impacts:** Severe damage to file system and data if writing succeeds, with a syntax error in `memset(mft,'M','F','T',1048576);` preventing direct compilation, and active NTFS files are usually locked.
70. **`WINDOWS MULTIMEDIA CLASS SCHEDULER & TIMER DESTROYER.txt`**: Sets timer resolution via `timeBeginPeriod` and `timeSetEvent`, creates a waitable timer, runs a high-priority thread calling `QueryPerformanceCounter` with memory allocation then terminates it, and calls `NtQueryTimerResolution`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `timeBeginPeriod`, `timeEndPeriod`, `timeSetEvent`, `CreateWaitableTimer`, `SetWaitableTimer`, `CancelWaitableTimer`, `timeGetTime`, `QueryPerformanceCounter`, `VirtualAlloc`, `SetThreadPriority`, `TerminateThread`, `NtQueryTimerResolution`, `Sleep`.
    * **Potential Impacts:** Moderate impact on process timing and memory during execution, with coding errors preventing direct compilation.

### Eighth Group (Files 71 – 80)
71. **`WINDOWS NETWORK PROFILE & WIFI CREDENTIAL -DESTROYER.txt`**: Attempts to delete network, Wi-Fi, connection profiles, and credentials, adds `FakeProfile` in the registry, and runs `netsh wlan`, `cmdkey`, and `keymgr.dll`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (deletes files and runs commands), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (adds `FakeProfile`).
    * **Potential Impacts:** Moderate to high impact on wireless network profiles and saved credentials when privileges are available.
72. **`WINDOWS NETWORK PROFILE & WIFI CREDENTIAL DESTROYER.txt`**: Starts by deleting `Wlansvc`, `Network\Connections`, and `Credentials` files via `system`, then the provided excerpt cuts off.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `system` (network and credential file deletion commands).
    * **Potential Impacts:** Potential moderate impact on network profiles and credentials if completed and run with appropriate privileges, but the file is truncated and incomplete.
73. **`WINDOWS NETWORK SHARE - FILE SHARING DESTROYER.txt`**: Deletes network shares, stops/disables `Server`, `LanmanServer`, and `Browser`, modifies the registry, `Lsa`, and firewall, and runs `wmic share delete`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`net share`, `net stop`, `sc config`, `reg add`, `netsh`, `wmic`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifies `LanmanServer\Parameters`).
    * **Potential Impacts:** High impact on file sharing and SMB network access when administrative privileges are available.
74. **`WINDOWS OFFICE - DOCUMENT PROCESSING DESTROYER.txt`**: Terminates Office processes, attempts to delete their files, templates, and `AppData` files, modifies file open and macro policies, creates 500 `corrupt_*.docx` files, and clears `InstallPath`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`taskkill`, `del`, `reg add`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifies Office policies), `snprintf`, `memset`, `fopen`, `fwrite`, `fclose` (creates fake `.docx` files).
    * **Potential Impacts:** Moderate to high impact on Office applications and settings when privileges are available, with a `del` switch ordering error.
75. **`WINDOWS PREFETCH - SUPERFETCH DESTROYER.txt`**: Stops/disables `SysMain`, deletes `Prefetch`, `SuperFetch`, and related components, disables them in the registry, modifies `fsutil`, and creates 5000 `FAKE_*.pf` files.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`net`, `sc`, `del`, `reg add`, `fsutil`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (disables Prefetch/Superfetch options), `snprintf`, `memset`, `fopen`, `fwrite`, `fclose` (creates fake `.pf` files).
    * **Potential Impacts:** Moderate impact on prefetch caching and initial startup performance of some applications.
76. **`WINDOWS PREVENT-SUSPEND-RESUME DESTROYER.txt`**: Enters a loop calling `SetThreadExecutionState` then `SetSuspendState`, `ExitWindowsEx`, and `InitiateSystemShutdownA` after enabling `SeShutdownPrivilege`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `SetThreadExecutionState`, `SetSuspendState`, `ExitWindowsEx`, `OpenProcessToken`, `LookupPrivilegeValueA`, `AdjustTokenPrivileges`, `InitiateSystemShutdownA`, `CloseHandle`, `Sleep`.
    * **Potential Impacts:** High impact on session stability and repeated system reboots/shutdowns when privileges are available.
77. **`WINDOWS PRINTER & SPOOLER COMPLETE DESTROYER.txt`**: Stops/disables `Spooler`, attempts to delete `spool` contents and print files, creates 500 fake printers in the registry and 1000 1 MB `.spl` files, and attempts to delete the `spool` folder.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`net`, `sc`, `del`, `rd`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (adds fake printers in registry), `snprintf`, `memset`, `VirtualAlloc`, `VirtualFree`, `fopen`, `fwrite`, `fclose` (creates fake `.spl` files).
    * **Potential Impacts:** High impact on printing service and disk space when privileges are available, with a quote error preventing direct compilation.
78. **`WINDOWS READYBOOST & CACHE MANAGER DESTROYER.txt`**: Stops/disables `EMDMgmt`, deletes `ReadyBoot` and attempts to delete storage and file system drivers, writes to `rdyboost.sys`, modifies `fsutil`, and deletes the `USN` journal.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`net`, `sc`, `del`, `fsutil`), `CreateFileA`, `memset`, `WriteFile`, `CloseHandle` (writing to `rdyboost.sys`).
    * **Potential Impacts:** Very high impact on system boot and disk access if deletion/writing touches core file system drivers, though they are usually protected while running.
79. **`WINDOWS REGISTRY BACKUP & RESTORE DESTROYER.txt`**: Attempts to delete backup and log files from `System32\config`, overwrite registry hives (`SAM`, `SECURITY`, `SOFTWARE`, `SYSTEM`), save backups, and run `reg delete HKLM /va /f`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`del`, `reg save`, `reg delete`), `CreateFileA`, `VirtualAlloc`, `memset`, `WriteFile`, `VirtualFree`, `CloseHandle` (attempting to overwrite registry hives).
    * **Potential Impacts:** Very destructive impact on the registry and system boot when privileges are available, while active hives usually remain protected and locked during execution.
80. **`WINDOWS REGISTRY HIJACK & REDIRECTION POISONER.txt`**: Adds 1000 `CLSID` entries and redirects `IFEO` for accessibility tools and fake files toward `cmd.exe` or `ntoskrnl.exe`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `snprintf`, `rand`, `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (creating and modifying `CLSID` and `IFEO` keys).
    * **Potential Impacts:** Moderate to high impact on redirection and persistence paths in the registry when privileges are available.

### Ninth Group (Files 81 – 90)
81. **`WINDOWS REMOTE MANAGEMENT & WINRM DESTROYER.txt`**: Stops/disables `WinRM`, attempts to delete remote management files and libraries, and modifies `WinRM` policies and firewall rules.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`net`, `sc`, `del`, `winrm`, `netsh`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifying `WinRM` policies).
    * **Potential Impacts:** Moderate to high impact on disabling remote management with administrative privileges.
82. **`WINDOWS RESTORE POINT & BACKUP DESTROYER.txt`**: Attempts to delete shadow copies, backups, restore points, and related system folders, disables system restore, deletes the `USN` journal, and writes to the start of `C:`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`vssadmin`, `diskshadow`, `wbadmin`, `del`, `reg add`, `fsutil`, `bcdedit`, `reagentc`), `CreateFileA`, `memset`, `SetFilePointer`, `WriteFile`, `CloseHandle` (writing to the start of `C:`).
    * **Potential Impacts:** High impact on removing recovery and backup mechanisms when privileges are available.
83. **`WINDOWS SEARCH INDEX POISONER.txt`**: Stops/disables `WSearch` and `WMPNetworkSvc`, deletes or replaces index and log files, modifies the registry and data path, and creates fake files.
    * **Functions and Commands and What Each Does:** `WinMain`, `GetModuleHandleA`, `GetProcAddress`, `pNCTE` (`NtCreateThreadEx`), `WaitForSingleObject`, `system` (`net`, `sc`, `rd`, `md`), `DeleteFileA`, `CreateFileA`, `VirtualAlloc`, `memset`, `WriteFile`, `VirtualFree`, `CloseHandle`, `snprintf`, `fopen`, `fwrite`, `fclose`, `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey`.
    * **Potential Impacts:** Moderate impact on search service and disk space.
84. **`WINDOWS SECURE BOOT - TPM CONFIGURATION DESTROYER.txt`**: Attempts to delete `TPM` and `SecureBoot` files/drivers, disables the `TPM` service, modifies `bcdedit`, sends an `IOCTL` to `\\.\TPM`, and runs `wmic` and `manage-bde`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`del`, `bcdedit`, `wmic`, `manage-bde`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (disabling `TPM` service), `CreateFileA`, `memset`, `DeviceIoControl`, `CloseHandle` (sending `0x10000000` to `\\.\TPM`).
    * **Potential Impacts:** High impact on boot settings and `TPM`-related protections when privileges are available.
85. **`WINDOWS SERVICE CONTROL MANAGER POISONER.txt`**: Creates 1000 fake services, attempts to stop/disable system services, modifies service group ordering, and queries services to stop them.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `snprintf`, `system` (`sc create`, `sc failure`, `net stop`, `sc config`, `sc query`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (adding key and service group).
    * **Potential Impacts:** High impact on service stability and management when administrative privileges are available.
86. **`WINDOWS SMB & NBT PROTOCOL DESTROYER.txt`**: Stops/disables `SMB` services and drivers and modifies SMB protocol values and `LanmanServer`, `LanmanWorkstation`, and firewall settings.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`net`, `sc`, `del`, `dism`, `reg add`, `netsh`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifying SMB values in registry).
    * **Potential Impacts:** High impact on file sharing and SMB connectivity when privileges are available.
87. **`WINDOWS SMSS - CSRSS PROCESS DESTROYER.txt`**: Enumerates processes and targets sensitive system processes (`csrss.exe`, `smss.exe`, `lsass.exe`, `services.exe`, `wininit.exe`, `winlogon.exe`) to attempt terminating them or injecting a thread into them.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `GetModuleHandleA`, `GetProcAddress`, `NtQueryInformationProcess`, `CreateToolhelp32Snapshot`, `Process32First`, `Process32Next`, `strstr`, `OpenProcess`, `CreateRemoteThread`, `TerminateProcess`, `CloseHandle`.
    * **Potential Impacts:** Very high impact on system stability if access to targeted processes succeeds, though they are usually protected without elevated privileges.
88. **`WINDOWS SRP & SOFTWARE RESTRICTION POLICIES DESTROYER.txt`**: Modifies software restriction policies (`Safer\CodeIdentifiers`), adds paths and rules in the registry, and updates policies via `gpupdate`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `snprintf`, `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifying `Safer\CodeIdentifiers`), `system` (`reg add`, `gpupdate`).
    * **Potential Impacts:** Moderate to high impact on software restriction policies when privileges are available.
89. **`WINDOWS SYMBOL LINK & JUNCTION POINT DESTROYER.txt`**: Executes broad deletion commands on `C:`, attempts to access files in shadow copies or object namespaces, creates symbolic links, and deletes Desktop and Start Menu shortcuts.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`del`, `rd`), `GetDriveTypeA`, `snprintf`, `CreateFileA`, `memset`, `WriteFile`, `CloseHandle`, `DeleteFileA`, `CreateSymbolicLinkA`.
    * **Potential Impacts:** High impact on files, shortcuts, and links when privileges are available, with non-standard path syntaxes preventing some operations.
90. **`WINDOWS SYSTEM RESTORE & RECOVERY ENVIRONMENT DESTROYER.txt`**: Disables the recovery environment (`reagentc`), attempts to delete recovery files, shadow copies, and related system folders, modifies `SystemRestore` and `bcdedit`, and runs `diskpart`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`reagentc`, `del`, `bcdedit`, `vssadmin`, `diskpart`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifying `SystemRestore`).
    * **Potential Impacts:** High impact on removing recovery options and shadow copies when privileges are available.

### Tenth Group (Files 91 – 100)
91. **`WINDOWS SYSVOL - GROUP POLICY POISONER.txt`**: Attempts to delete group policy files and `SYSVOL`, creates fake `.pol` files and `.ps1` scripts, modifies the registry, runs `gpupdate` and `secedit`, and recreates the `GroupPolicy` folder.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`del`, `gpupdate`, `secedit`, `rd`, `md`), `snprintf`, `memset`, `fopen`, `fwrite`, `fprintf`, `fclose` (creating fake files), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifying Group Policy settings).
    * **Potential Impacts:** High impact on local group settings and policies when privileges are available.
92. **`WINDOWS TERMINAL SERVICES & SESSION MANAGER DESTROYER.txt`**: Stops/disables `TermService`, `SessionEnv`, and `UmRdpService`, attempts to delete terminal services and remote desktop libraries, modifies the registry, and runs `wmic`, `query session`, and `logoff`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`net`, `sc`, `del`, `reg add`, `wmic`, `query`, `logoff`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifying `RDP-Tcp`).
    * **Potential Impacts:** High impact on terminal sessions and session management when privileges are available.
93. **`WINDOWS THREAD POOL - WORKER FACTORY DESTROYER.txt`**: Attempts to create and close `WorkerFactory` objects via `NtCreateWorkerFactory`, then runs and terminates a large number of high-priority threads in a loop.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `GetModuleHandleA`, `GetProcAddress`, `NtCreateWorkerFactory`, `NtShutdownWorkerFactory`, `GetSystemInfo`, `VirtualAlloc`, `VirtualFree`, `SetThreadPriority`, `ResumeThread`, `TerminateThread`, `CloseHandle`, `Sleep`.
    * **Potential Impacts:** Moderate to high impact on thread scheduling and process resource consumption during execution, with errors preventing direct compilation.
94. **`WINDOWS TOTAL SYSTEM ANNIHILATION (MEGA COMBINED).txt`**: Runs 16 threads via `NtCreateThreadEx` executing loops of process termination and broad deletion commands and writing to `PhysicalDrive0` or the start of the first four physical disks.
    * **Functions and Commands and What Each Does:** `WinMain`, `GetModuleHandleA`, `GetProcAddress`, `pNCTE` (`NtCreateThreadEx`), `WaitForSingleObject`, `system` (`taskkill`, `del`, `rd`), `CreateFileA`, `DeviceIoControl`, `VirtualAlloc`, `memset`, `SetFilePointer`, `WriteFile`, `VirtualFree`, `CloseHandle`, `snprintf`, `Sleep`.
    * **Potential Impacts:** Extreme destructive impact on system, data, and disks when administrative privileges are available and protection is absent.
95. **`WINDOWS TRUSTED STORE & SIGNATURE VERIFICATION DESTROYER.txt`**: Attempts to delete certificate store, catalog, and verification cache files, clears `Root` and `CA` stores, adds fake data to `TrustedPublisher`, and calls `WinVerifyTrust` and `certutil`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`del`, `certutil`), `CertOpenStore`, `CertEnumCertificatesInStore`, `CertDeleteCertificateFromStore`, `CertAddSerializedElementToStore`, `CertCloseStore`, `WinVerifyTrust`, `memset`.
    * **Potential Impacts:** High impact on certificate stores and signature verification when privileges are available.
96. **`WINDOWS UI  SHELL - EXPLORER DESTROYER.txt`**: Terminates UI and shell processes (`explorer.exe`, `dwm.exe`, `sihost.exe`, `ShellExperienceHost.exe`, `SearchUI.exe`, `RuntimeBroker.exe`), attempts to delete their files and libraries, and modifies the registry and `Winlogon`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`taskkill`, `del`, `reg add`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifying Explorer policies).
    * **Potential Impacts:** High impact on user interface and system shell when privileges are available.
97. **`WINDOWS UPDATE POISONER.txt`**: Modifies `WindowsUpdate` policies and keys in the registry (including pointing `WUServer` to `127.0.0.1:8530`), stops/disables update services, attempts to delete `SoftwareDistribution`, and adds update domains to `hosts`.
    * **Functions and Commands and What Each Does:** `WinMain`, `GetModuleHandleA`, `GetProcAddress`, `pNCTE` (`NtCreateThreadEx`), `WaitForSingleObject`, `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey`, `snprintf`, `system` (`net`, `sc`, `reg delete`, `RD`, `echo`), `DeleteFileA`.
    * **Potential Impacts:** High impact on disabling or intercepting Windows updates when privileges are available.
98. **`WINDOWS VSS & SHADOW COPY COMPLETE DESTROYER.txt`**: Stops/disables `VSS` and `swprv`, attempts to delete shadow copy files and `volsnap.sys`, deletes shadow copies and storage space, modifies `VSS\Parameters`, and runs `diskshadow` and `fsutil`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`net`, `sc`, `del`, `vssadmin`, `diskshadow`, `fsutil`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifying `VSS\Parameters`).
    * **Potential Impacts:** High impact on removing shadow copies and associated backup mechanisms when privileges are available.
99. **`WINDOWS WSL-LINUX SUBSYSTEM DESTROYER.txt`**: Stops `WSL`, attempts to unregister distributions, deletes `WSL` and `lxss` files/folders/drivers, modifies the `Lxss` registry key, disables WSL and VirtualMachinePlatform features via `dism`, and modifies `wslkernel`.
    * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`wsl`, `del`, `dism`, `bcdedit`), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifying `Lxss`).
    * **Potential Impacts:** High impact on the `WSL` environment and installed Linux distributions when privileges are available.
100. **`WMI REPOSITORY DESTROYER.txt`**: Stops/disables `Winmgmt`, deletes WMI repository and `wbem` files, creates large files for `OBJECTS.DATA` and `INDEX.BTR`, modifies `WBEM\CIMOM` in the registry, and invokes `winmgmt` and `mofcomp`.
     * **Functions and Commands and What Each Does:** `WinMain`, `CreateThread`, `GetCurrentThread`, `WaitForSingleObject`, `system` (`net`, `sc`, `del`, `winmgmt`, `mofcomp`), `CreateFileA`, `VirtualAlloc`, `memset`, `WriteFile`, `VirtualFree`, `CloseHandle` (creating and filling large files), `RegCreateKeyExA`, `RegSetValueExA`, `RegCloseKey` (modifying `WBEM\CIMOM`).
     * **Potential Impacts:** High impact on WMI service, repository, and disk space when privileges are available and protection is absent.

---

## Research and Defensive Notice
This document is intended for technical, security, and defensive analysis to understand impact mechanisms and build detection within isolated test environments only.
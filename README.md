# Windows 11 NVMe Sleep-Resume BSOD Case Study (`0x1E` / `0x154` + `volmgr 161`)

A complete, evidence-based root-cause investigation and remediation guide for recurring Windows 11 Blue Screens of Death (BSODs) occurring shortly after **S3 Sleep resume**, where crash dump creation also fails (`volmgr` Event ID `161`, `BugCheckProgress: 0x00040049`).

Published as a general technical reference so others hitting `STATUS_IN_PAGE_ERROR` (`0xC0000006`) or `UNEXPECTED_STORE_EXCEPTION` (`0x154`) on OEM NVMe SSDs (especially SK hynix `PC611`) have a concrete, command-by-command methodology.

---

## Table of Contents

1. [System Profile](#1-system-profile)
2. [Initial Symptoms & Misleading Clues](#2-initial-symptoms--misleading-clues)
3. [Concrete Evidence & Timeline Reconstruction](#3-concrete-evidence--timeline-reconstruction)
4. [The Multi-Incident Pattern](#4-the-multi-incident-pattern)
5. [Root-Cause Analysis](#5-root-cause-analysis)
6. [Why Crash Dumps Failed (and How to Read What Survived)](#6-why-crash-dumps-failed-and-how-to-read-what-survived)
7. [Diagnostic Playbook (Commands Used)](#7-diagnostic-playbook-commands-used)
8. [Remediation & Trade-offs](#8-remediation--trade-offs)
9. [Post-Fix Verification](#9-post-fix-verification)
10. [Key Takeaways](#10-key-takeaways)

---

## 1. System Profile

| Component | Observed Configuration |
|---|---|
| **Machine** | Lenovo ThinkPad T480s (Machine Type `20L8`) |
| **BIOS / UEFI** | `N22ET85W` (v1.62) |
| **OS** | Windows 11 Pro (`10.0.26200.9457`) |
| **Memory** | 24 GB RAM |
| **Boot Storage** | `PC611 NVMe SK hynix 512GB` (Firmware `11000111`) |
| **OS Partition (`C:`)** | `242.29 GB` total (`~78 GB` free) |
| **NVMe Controller** | `PCI\VEN_1C5C&DEV_1639` using Microsoft inbox `stornvme.sys` (`10.0.26100.9278`) |
| **Sleep State** | `Standby (S3)` (Modern Standby S0ix not supported by firmware; Hybrid Sleep unavailable due to Hyper-V/VBS) |
| **Virtualization Security** | VBS Enabled, VSM Required, HVCI Active, Hyper-V Hypervisor running |
| **BitLocker** | Off (`Fully Decrypted`, `Protection Off`) |

---

## 2. Initial Symptoms & Misleading Clues

When triaging an unexpected crash, **several surface-level Windows logs can mislead you** if taken at face value:

1. **`EventLog` Event ID `6008` timestamp can lag behind the actual crash:**
   - Event `6008` reported: *"The previous system shutdown at 5:52:17 PM was unexpected."*
   - In reality, `17:52:17` was when the system **woke from sleep** (`EventLog` heartbeat/uptime log `6013`). Scanning operational logs (`Microsoft-Windows-Store/Operational`, `AppXDeploymentServer`, `C:\Windows\Logs\SIH`) proved the OS stayed alive for **~51 seconds** until `17:53:08` before crashing.
2. **Stale `WER` `LiveKernelEvent` `117` (`WATCHDOG` GPU TDR) entries:**
   - Windows Error Reporting touched a `Kernel_117` report queue entry on the post-crash boot (`18:01:14`), which at first glance looked like a graphics driver timeout.
   - Checking the folder `CreationTime` and `Report.wer` showed it referenced `WATCHDOG-<YYYYMMDD>-<HHMM>.dmp` from **11 days earlier**, merely re-processed by WER after reboot.
3. **`C:\Windows\Minidump` empty (`0` files) and no `C:\Windows\MEMORY.DMP`:**
   - Absence of a `.dmp` file does **not** mean it was a pure power loss or hardware cut. Windows may have hit a kernel BugCheck and failed to write the dump because the storage target dropped offline.

---

## 3. Concrete Evidence & Timeline Reconstruction

### Latest Crash Timeline

| Time (Local) | Source / Event | What Happened |
|---|---|---|
| `01:50:11` | `Kernel-Power` `42` | Entered Standby (`S3`) sleep after ~21 days of uptime (`1,814,646` s). |
| `17:52:17 – 17:52:18` | `Power-Troubleshooter` `1`, `Kernel-Power` `105` | Woke from S3 sleep (`Power source change`). |
| `17:52:18 – 17:53:08` | `SIH`, `AppReadiness`, `Store/Operational` | Normal background Windows/Store activity ran for ~51 seconds. |
| **After `17:53:08`** | **Kernel BugCheck** | Hit `0x1E` (`STATUS_IN_PAGE_ERROR`); `volmgr` failed to write dump (`0x00040049`); summary stashed in UEFI NVRAM. |
| `17:57:51 – 17:57:58` | `Kernel-General` `12`, `Kernel-Power` `41`, `volmgr` `161` | Cold boot recovery (`BootId 168` → `169`); `Kernel-Boot 20` flagged unclean shutdown. |

### `Kernel-Power` Event ID `41` XML Payload

```xml
<Data Name='BugcheckCode'>30</Data>
<Data Name='BugcheckParameter1'>0xffffffffc0000006</Data>
<Data Name='BugcheckParameter2'>0x0</Data>
<Data Name='BugcheckParameter3'>0x0</Data>
<Data Name='BugcheckParameter4'>0x0</Data>
<Data Name='SleepInProgress'>0</Data>
<Data Name='PowerButtonTimestamp'>0</Data>
<Data Name='BugcheckInfoFromEFI'>true</Data>
```

* **`BugcheckCode = 30` (`0x0000001E`)**: `KMODE_EXCEPTION_NOT_HANDLED`
* **`BugcheckParameter1 = 0xFFFFFFFFC0000006`**: `STATUS_IN_PAGE_ERROR` — a fatal I/O failure when Windows tried to page in code or data from the boot drive / `C:\pagefile.sys`.

---

## 4. The Multi-Incident Pattern

Querying all `Kernel-Power` Event `41` and `volmgr` Event `161` records across the entire `System` log revealed that **100% of the real BSODs on this machine share the exact same storage-I/O + sleep-resume + dump-failure signature**:

| Boot Time | BugCheck Code | Parameter 1 | Pre-Crash Context | `volmgr 161` |
|---|---|---|---|---|
| Incident #1 (Jul) | `30` (`0x1E` `KMODE_EXCEPTION_NOT_HANDLED`) | `0xffffffffc0000006` (`STATUS_IN_PAGE_ERROR`) | S3 resume ~57 min prior | `0x00040049` |
| Incident #2 (Aug) | `340` (`0x154` `UNEXPECTED_STORE_EXCEPTION`) | Kernel store pointer | S3 resume ~6 min prior | `0x00040049` |
| Incident #3 (Aug) | `340` (`0x154` `UNEXPECTED_STORE_EXCEPTION`) | Kernel store pointer | Entered sleep on Low Battery | `0x00040049` |
| Incident #4 (Dec) | `30` (`0x1E` `KMODE_EXCEPTION_NOT_HANDLED`) | `0xffffffffc0000006` (`STATUS_IN_PAGE_ERROR`) | S3 resume ~51s prior | `0x00040049` |

*(A separate `BugcheckCode = 0`, `SleepInProgress = 4` entry in September was a sleep/hibernate transition power cut rather than a kernel BugCheck.)*

---

## 5. Root-Cause Analysis

### What Was Ruled Out
* **NAND Flash Wear / Bad Sectors:**
  - `Get-PhysicalDisk | Get-StorageReliabilityCounter` reported **`Wear: 0`**, current temperature `39°C` (peak historical `83°C`), peak latencies `ReadLatencyMax: 379 ms` / `WriteLatencyMax: 234 ms` / `FlushLatencyMax: 286 ms`, and no uncorrected error counters.
  - `chkdsk C: /scan` found **`0 KB in bad sectors`** and zero NTFS errors.
* **OS Image / System File Corruption:**
  - `DISM /Online /Cleanup-Image /RestoreHealth` completed cleanly (`100.0%`).
  - `sfc /scannow` reported zero integrity violations (`CBS.log`: `Repairing 0 components`).
* **CPU / Hardware Machine Checks:**
  - `Microsoft-Windows-WHEA-Logger` and `Kernel-WHEA/Operational` logged **0 errors**.
* **PCIe ASPM (`SUB_PCIEXPRESS`):**
  - `Link State Power Management` was already `Off` (`0x00000000`) on both AC and DC.
* **Outdated Lenovo System Drivers / BIOS:**
  - BIOS `N22ET85W (1.62)`, Lenovo Power Management (`1.69.168.0`), Intelligent Thermal Solution (`2.2.111.0`), and Chipset drivers were all current in Lenovo Vantage.

### What Was Actually Causing It

1. **Hidden Windows NVMe Autonomous Power State Transitions (APST) Were Aggressive:**
   Inspecting `powercfg /qh SCHEME_CURRENT SUB_DISK` revealed hidden NVMe power-management defaults even with PCIe ASPM disabled:
   * **`Primary NVMe Idle Timeout` (`d639518a-e56d-4345-8af2-b9f32fb26109`)**: `200 ms` on AC (`0xc8`) / **`100 ms` on battery (`0x64`)**.
   * **`Primary NVMe Power State Transition Latency Tolerance` (`fc95af4d-40e7-4b6d-835a-56d131dbc80e`)**: `15 ms` on AC (`0x0f`) / **`50 ms` on battery (`0x32`)** — permitting `stornvme` to put the drive into deep low-power states after 100 ms of idle.
   * **`NVMe NOPPME` (`fc7372b6-ab2d-43ee-8797-15e9841f2cca`)**: `Off` on battery / `On` on AC.

2. **OEM Firmware Mismatch on the `PC611 NVMe SK hynix 512GB` (`11000111`):**
   - Inspecting Lenovo's NVMe Firmware Update Utility (`fwnva70`) logs (`fwchksd.log` and `profile_fwnva70.pro`) showed why Lenovo Vantage reported *"No drives need firmware update"*:
   - Lenovo's `profile_fwnva70.pro` only matches Lenovo-OEM SK hynix model strings (`SKHynix_...` for BC501/PC601/BC711/PC711).
   - `PC611 NVMe SK hynix 512GB` with firmware `11000111` is a non-Lenovo OEM SKU (commonly shipped in Dell/HP systems). SK hynix does not publish a retail firmware updater for OEM `PC611` drives, and cross-flashing another vendor's package onto a ThinkPad is unsafe.

3. **Fast Startup (`HiberbootEnabled = 1`) + Multi-Week Sleep Uptimes:**
   - Fast Startup preserves kernel/driver session state across shutdowns, compounding S3/APST state drift over ~21-day uptimes.

**Mechanism:** After resuming from S3 sleep or transitioning out of deep NVMe APST idle states, the `PC611` controller (`11000111`) temporarily stops responding to `stornvme.sys` on the PCIe bus. Windows hits an in-page I/O failure (`STATUS_IN_PAGE_ERROR` / `UNEXPECTED_STORE_EXCEPTION`), triggers a BugCheck, and cannot reach the NVMe drive to write the memory dump (`0x00040049`).

---

## 6. Why Crash Dumps Failed (and How to Read What Survived)

### 1. `volmgr` Event `161` (`BugCheckProgress: 0x00040049`)
Because the NVMe drive became unreachable during the crash, `volmgr` failed to write `MEMORY.DMP` or a minidump. Instead, Windows preserved a 48-byte crash summary in UEFI NVRAM (`BugcheckInfoFromEFI = true`), copied on the next boot to:

```text
HKLM\SYSTEM\CurrentControlSet\Control\CrashControl\LastCrashdump -> Info
```

Decoding the 48-byte little-endian `Info` buffer from this incident confirmed:
* `0x00040049` (`73, 0, 4, 0`) → `BugCheckProgress`
* `0x0000001E` (`30, 0, 0, 0`) → `BugcheckCode` (`30`)
* `168` (`168, 0, 0, 0`) → Pre-crash `BootId`
* `0xFFFFFFFFC0000006` (`6, 0, 0, 192, 255, 255, 255, 255`) → `BugcheckParameter1` (`STATUS_IN_PAGE_ERROR`)
* `169` (`169, 0, 0, 0`) → Post-crash `BootId`

### 2. `Microsoft-Windows-Kernel-Dump/Operational` Event `10` (`Crash dump disabled.`)
On every boot, `smss.exe` logged Event ID `10` (`Crash dump disabled.`) 12 seconds after startup, even when:
* `CrashDumpEnabled` was `3` (Small dump) or `7` (Automatic dump)
* `Win32_OSRecoveryConfiguration` showed `WriteDebugInfo: True`
* `C:\pagefile.sys` was expanded to `16384` MB (`16 GB`)
* `bcdedit /enum {current}` had no dump-disabling flags
* BitLocker was `Protection Off`
* Neither `System` (`volmgr` Event IDs `45`, `46`, `49`) nor `Microsoft-Windows-Kernel-Dump/Operational` (Events `4–9`) logged any dump-stack initialization failures.

Checking the ETW provider schema (`wevtutil gp Microsoft-Windows-Kernel-Dump /ge /gm:true`) shows there is **no** `"Crash dump enabled"` event in this provider—only policy/error events and Event `10` (`CrashDumpDisabled`). Meanwhile, `volmgr` Event `161` (`0x00040049`) proves crash dump writing *was* attempted during actual BugChecks.

---

## 7. Diagnostic Playbook (Commands Used)

### Inspect BugCheck Details & Crash History (PowerShell)
```powershell
# Inspect Kernel-Power Event 41 BugCheck codes and EFI flags
Get-WinEvent -FilterHashtable @{LogName='System'; Id=41} | ForEach-Object {
    $x = [xml]$_.ToXml()
    [PSCustomObject]@{
        Time        = $_.TimeCreated
        Code        = $x.Event.EventData.Data[0].'#text'
        P1          = $x.Event.EventData.Data[1].'#text'
        SleepInProg = $x.Event.EventData.Data[5].'#text'
        FromEFI     = $x.Event.EventData.Data[12].'#text'
    }
} | Format-Table -AutoSize

# Check volmgr dump failure events and storage errors
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='volmgr','disk','stornvme','Microsoft-Windows-WHEA-Logger'} -MaxEvents 20 -EA SilentlyContinue |
    Select-Object TimeCreated, Id, LevelDisplayName, ProviderName, Message | Format-List

# Read UEFI NVRAM crash record mirrored in registry
(Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl\LastCrashdump').Info
```

### Find True Last Activity Across All Event Logs
```powershell
$start = (Get-Date).AddHours(-2) # adjust window around crash
$end   = Get-Date
Get-WinEvent -ListLog * -EA SilentlyContinue |
    Where-Object { $_.RecordCount -gt 0 -and $_.LastWriteTime -ge $start } |
    ForEach-Object {
        try {
            Get-WinEvent -FilterHashtable @{LogName=$_.LogName; StartTime=$start; EndTime=$end} -EA Stop |
                Select-Object TimeCreated, LogName, Id, LevelDisplayName
        } catch {}
    } | Sort-Object TimeCreated -Descending | Select-Object -First 40
```

### Inspect Hidden NVMe Power Settings & Storage Health
```powershell
# Show all hidden SUB_DISK power settings (including NVMe Idle Timeout & Latency Tolerance)
powercfg /qh SCHEME_CURRENT SUB_DISK

# Check SSD model, firmware revision, and reliability counters (Admin PowerShell for SMART counters)
Get-CimInstance Win32_DiskDrive | Select-Object Model, FirmwareRevision, Status
Get-PhysicalDisk | Get-StorageReliabilityCounter | Format-List

# Check dump & recovery configuration
Get-CimInstance Win32_OSRecoveryConfiguration | Format-List *
Get-CimInstance Win32_PageFileUsage | Select-Object Name, AllocatedBaseSize, CurrentUsage, PeakUsage
```

### Check Integrity (Admin CMD)
```bat
manage-bde -status C:
chkdsk C: /scan
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
bcdedit /enum {current}
```

---

## 8. Remediation & Trade-offs

Run in an **Administrator Command Prompt**:

### 1. Disable Aggressive NVMe APST Transitions
Sets `Primary NVMe Idle Timeout` and `Primary NVMe Power State Transition Latency Tolerance` to `0` on both AC and DC power:

```bat
powercfg /setacvalueindex SCHEME_CURRENT SUB_DISK d639518a-e56d-4345-8af2-b9f32fb26109 0
powercfg /setdcvalueindex SCHEME_CURRENT SUB_DISK d639518a-e56d-4345-8af2-b9f32fb26109 0
powercfg /setacvalueindex SCHEME_CURRENT SUB_DISK fc95af4d-40e7-4b6d-835a-56d131dbc80e 0
powercfg /setdcvalueindex SCHEME_CURRENT SUB_DISK fc95af4d-40e7-4b6d-835a-56d131dbc80e 0
powercfg /setactive SCHEME_CURRENT
```

* **Trade-off:** Prevents the NVMe SSD from entering deep autonomous idle states, which may slightly increase idle battery power draw.
* **To revert to defaults:** Set AC/DC back to `200`/`100` (`d639518a...`) and `15`/`50` (`fc95af4d...`) and re-run `powercfg /setactive SCHEME_CURRENT`.

### 2. Disable Fast Startup
Ensures a clean kernel + NVMe controller initialization on shutdown instead of hibernating the kernel session:

```bat
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Power" /v HiberbootEnabled /t REG_DWORD /d 0 /f
```

### 3. Ensure Automatic Memory Dump & Adequate Pagefile Size
```bat
reg add "HKLM\SYSTEM\CurrentControlSet\Control\CrashControl" /v CrashDumpEnabled /t REG_DWORD /d 7 /f
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management" /v PagingFiles /t REG_MULTI_SZ /d "C:\pagefile.sys 16384 24576" /f
```

* **To revert pagefile to Windows-managed:**
  ```bat
  reg add "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management" /v PagingFiles /t REG_MULTI_SZ /d "?:\pagefile.sys" /f
  ```

### 4. Perform a Full **Restart**
A full Windows **Restart** (not Sleep or Fast-Startup Shut down) is required to apply `HiberbootEnabled`, `CrashDumpEnabled`, and `PagingFiles`.

---

## 9. Post-Fix Verification

After restarting, the following state was verified:

* `powercfg /qh SCHEME_CURRENT SUB_DISK` confirmed `Primary NVMe Idle Timeout` = `0x00000000` (AC & DC) and `Primary NVMe Power State Transition Latency Tolerance` = `0x00000000` (AC & DC).
* `HiberbootEnabled` = `0`.
* `CrashDumpEnabled` / `DebugInfoType` = `7` (`Automatic memory dump`).
* `C:\pagefile.sys` `AllocatedBaseSize` = `16384` MB (`16 GB`).
* Zero `Kernel-Power 41`, `volmgr 161`, `volmgr 45/46/49`, or storage errors on boot.

---

## 10. Key Takeaways

1. **Always check `Kernel-Power 41` XML (`BugcheckCode` + `BugcheckParameter1`)** — even when `Minidump` is empty, UEFI NVRAM often preserves the stop code (`BugcheckInfoFromEFI: true`).
2. **Don't trust `EventLog 6008`'s timestamp blindly** — cross-check operational logs (`Store`, `SIH`, `AppX`) to find the real crash window.
3. **`0x1E` + `0xC0000006` (`STATUS_IN_PAGE_ERROR`), `0x154` (`UNEXPECTED_STORE_EXCEPTION`), and `volmgr 161` (`0x00040049`) together almost always implicate storage link/controller dropouts**, not corrupted OS files.
4. **Disabling PCIe ASPM in the GUI does not disable NVMe APST** — Windows hides `Primary NVMe Idle Timeout` and `Latency Tolerance` under `SUB_DISK` (`powercfg /qh`).
5. **OEM SSD firmware updaters only recognize matching OEM model strings** — check vendor logs (e.g., Lenovo's `fwchksd.log` and `.pro` tables) before assuming a "no updates available" message means the drive is on patched firmware.

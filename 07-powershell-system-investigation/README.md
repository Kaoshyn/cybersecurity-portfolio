# Mission 07 — PowerShell System Investigation

**Project:** Cybersecurity Learning Lab  
**Mission:** 07 — PowerShell System Investigation  
**Date:** December 9, 2026  
**Platform:** macOS 27.2.1 (ARM64) / PowerShell 7.7.0  
**Status:** Completed

---

## 1. Objective

The objective of this mission was to learn how to use PowerShell for system investigation on macOS, inspect processes and memory consumption, identify network connections, and perform a basic security review of a running application.

The exercise also highlighted differences between PowerShell on macOS and Windows, particularly the availability of platform-specific cmdlets.

---

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Host | MacBook Air M1 (2020) |
| Operating system | macOS 27.2.1 |
| Architecture | ARM64 |
| Shell | PowerShell 7.7.0 |
| PowerShell edition | Core |
| Platform | Unix |
| Native tools | `sw_vers`, `uname`, `lsof` |

PowerShell was installed using Homebrew:

```bash
brew install powershell
```

The PowerShell environment was verified with:

```powershell
$PSVersionTable
```

The output confirmed PowerShell 7.7.0, Core edition, running on macOS.

---

## 3. Methodology & Results

### 3.1 Step 1 — System and Shell Reconnaissance

Basic commands were used to identify the current user, working directory and filesystem contents.

**Commands executed:**

```powershell
whoami
Get-Location
Get-ChildItem
Get-ChildItem -Directory
Get-ChildItem -File
```

**Findings:**

- `whoami` identified the current user as `Djubai`.
- `Get-Location` displayed the current working directory.
- `Get-ChildItem` listed the contents of that directory.
- `Get-ChildItem -Directory` displayed directories only.
- `Get-ChildItem -File` displayed files only.

The `Select-Object` cmdlet was also used to select properties such as `Name`.

This exercise demonstrated the difference between filtering objects and selecting which properties to display.

### 3.2 Step 2 — Process Investigation

Running processes were enumerated and examined using PowerShell.

**Commands executed:**

```powershell
Get-Process
```

```powershell
Get-Process | Sort-Object CPU -Descending | Select-Object -First 10
```

```powershell
Get-Process -Name corespotlightd | Select-Object ProcessName, Id, Path
```

```powershell
Get-Process | Where-Object {$_.ProcessName -like "*spotlight*"}
```

**Findings:**

- `Get-Process` listed active processes.
- `Sort-Object CPU -Descending` ranked processes by cumulative CPU time.
- `Select-Object -First 10` displayed the first ten results.
- `Where-Object` filtered processes according to their properties.

The process `corespotlightd` was examined. Its executable path was located within Apple's system frameworks, consistent with a macOS Spotlight-related service.

**Important distinction:** The `CPU` value displayed by `Get-Process` represents accumulated processor time, not instantaneous CPU utilization.

### 3.3 Step 3 — Memory Consumption Analysis

Processes were ranked according to their physical memory working set.

**Command executed:**

```powershell
Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 10 ProcessName, Id, WorkingSet64
```

**Findings:**

The process consuming the most memory in the observed results was:

| Field | Observed value |
|---|---|
| Process | `Codex` |
| WorkingSet64 | `598736896` bytes |
| Memory equivalent | Approximately 571 MiB |

`WorkingSet64` represents the physical memory currently used by a process, expressed in bytes.

This metric is useful for identifying processes with comparatively high memory consumption.

### 3.4 Step 4 — Network Connection Investigation

Because some Windows-specific PowerShell networking cmdlets are unavailable on macOS, the native macOS utility `lsof` was used.

**Commands executed:**

```bash
lsof -i -n -P
```

```bash
lsof -iTCP -sTCP:ESTABLISHED -n -P
```

The following connection was examined:

| Field | Observed value |
|---|---|
| Process | Codex |
| User | `Djubai` |
| Local TCP port | `60231` |
| Remote IPv6 address | `2a06:98c1:3101::6812:202f` |
| Remote TCP port | `443` |
| Connection state | Established |

The connection was associated with the Codex process integrated into the ChatGPT application.

Port 443 is conventionally used for HTTPS/TLS communications. However, the port number alone does not prove that a connection is encrypted or trustworthy.

### 3.5 Step 5 — Platform Compatibility Investigation

Two Windows-oriented PowerShell commands were tested:

```powershell
Get-ComputerInfo
```

```powershell
Get-Command Get-NetTCPConnection -ErrorAction SilentlyContinue
```

**Results:**

- `Get-ComputerInfo` was not available in the current macOS PowerShell environment.
- `Get-NetTCPConnection` was not available in the current environment.
- Native macOS commands such as `sw_vers`, `uname -m` and `lsof` provided alternative system and network information.

This demonstrated that PowerShell Core is cross-platform, but not every cmdlet is implemented or supported identically across operating systems.

---

## 4. Security Observations

- **Process visibility:** Enumerating processes and examining their executable paths helps establish which applications and services are running.

- **Resource monitoring:** Ranking processes by `WorkingSet64` helps identify applications consuming significant physical memory.

- **Network visibility:** `lsof` provides useful information about active network connections, including process identifiers, local ports and remote endpoints.

- **Platform awareness:** Windows-specific PowerShell cmdlets cannot automatically be assumed to work on macOS.

- **Contextual investigation:** The observed Codex process and its executable location were consistent with the ChatGPT application.

- **Cautious assessment:** No suspicious indicator was identified in the limited process and network observations collected during this exercise. This does not constitute proof that the system is free of malware.

---

## 5. Conclusion

Mission 07 developed practical skills in PowerShell-based system investigation on macOS.

The exercise covered:

- Installing and verifying PowerShell 7.7.0.
- Identifying the current user and working environment.
- Enumerating and filtering processes.
- Analysing cumulative CPU time and physical memory consumption.
- Investigating established TCP connections.
- Identifying platform-specific cmdlet limitations.
- Combining PowerShell with native macOS diagnostic utilities.

This mission introduced a practical approach to endpoint investigation and basic system monitoring.

---

## 6. Next Steps

**Mission 08 — Endpoint Security & Process Monitoring**

Potential activities:

1. Establishing a baseline of normal processes and services.
2. Reviewing executable paths and process ownership.
3. Investigating listening network ports.
4. Identifying unusual process or network behaviour.
5. Documenting findings using a basic incident-investigation methodology.

---

## 7. Evidence & Reproducibility

The investigation used PowerShell 7.7.0 and native macOS diagnostic utilities.

Key commands included:

```powershell
Get-Process
```

```powershell
Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 10 ProcessName, Id, WorkingSet64
```

```bash
lsof -iTCP -sTCP:ESTABLISHED -n -P
```

The observed Codex process had an established TCP connection to a remote IPv6 endpoint on port 443.

*Disclaimer: This project was conducted on the user's personal macOS system for educational purposes. The observations represent a limited investigation snapshot and do not constitute a complete security audit.*

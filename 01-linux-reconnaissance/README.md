# Mission 01 — Linux Server Reconnaissance & System Enumeration

**Project:** Cybersecurity Learning Lab  
**Mission:** 01 — Initial Linux Reconnaissance  
**Date:** December 2, 2026  
**Platform:** Ubuntu Server  
**Status:** Completed

---

## 1. Objective

The objective of this mission was to perform an initial reconnaissance and system enumeration of a Linux server.

The purpose was to identify the system's main characteristics, understand its configuration, inspect its users and network interfaces, and identify active services.

This exercise represents an initial step in a cybersecurity audit methodology.

The investigation was conducted in a controlled virtual laboratory environment.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Host machine | MacBook Air M1 (2020) |
| Virtualization | UTM / QEMU |
| Guest operating system | Ubuntu Server 26.04.1 LTS |
| Architecture | ARM64 |
| Allocated RAM | Approximately 1.5 GB |
| Hostname | ubuntulab |
| Linux user | labadmin |
| Kernel version | 7.0.0-44-generic |
| Network interface | enp0s1 |
| IP address | 192.168.64.3 |

The virtual machine was configured with limited resources to reproduce a lightweight Linux server environment.

## 3. Methodology

The reconnaissance process was divided into six stages.

### 3.1 Operating System Identification

**Commands executed:**

```bash
cat /etc/os-release
hostnamectl
uname -r
```

**Purpose:**

- Identify the Linux distribution and version.
- Retrieve the hostname.
- Identify the running kernel version.

**Findings:**

The system runs Ubuntu Server 26.04.1 LTS.

The hostname is `ubuntulab`.

The running kernel version is `7.0.0-44-generic`.

### 3.2 Memory and Storage Analysis

**Commands executed:**

```bash
free -h
lsblk
df -hT
```

**Purpose:**

- Inspect available and used memory.
- Identify storage devices and partitions.
- Examine filesystem types and disk usage.

**Findings:**

The virtual machine has approximately 1.5 GB of allocated RAM.

The detailed storage device, filesystem and disk usage results should be documented from the original terminal output.

### 3.3 User and Privilege Enumeration

**Commands executed:**

```bash
whoami
id
```

**Purpose:**

- Identify the currently authenticated user.
- Inspect the user's UID, GID and group memberships.
- Establish the current security context.

**Findings:**

The active user is `labadmin`.

The UID, GID and complete group membership information should be recorded from the `id` command output.

### 3.4 Network Interface Enumeration

**Command executed:**

```bash
ip -br addr
```

**Purpose:**

- Identify network interfaces.
- Retrieve assigned IP addresses.
- Determine the operational status of network interfaces.

**Findings:**

The identified network interface is `enp0s1`.

The assigned IPv4 address is `192.168.64.3`.

### 3.5 Listening Ports and Network Services

**Command executed:**

```bash
ss -tuln
```

**Purpose:**

- Identify listening TCP sockets.
- Identify listening UDP sockets.
- Inspect the ports exposed by the system.

**Findings:**

The command was executed to enumerate listening network sockets.

The individual listening ports and their associated addresses must be documented from the original output.

### 3.6 Active System Services

**Command executed:**

```bash
systemctl --type=service --state=running
```

**Purpose:**

- Identify currently running system services.
- Establish an overview of active background processes.
- Prepare for subsequent service security analysis.

**Findings:**

The command was executed to retrieve the list of active services.

A detailed service inventory will be included in a subsequent analysis.

## 4. Security Observations

This initial reconnaissance exercise established several important elements for future security assessments.

The following areas require further investigation:

| Area | Next investigation |
|---|---|
| User accounts | Review unnecessary or privileged accounts |
| Group memberships | Identify excessive privileges |
| Network exposure | Examine listening ports |
| Active services | Identify unnecessary services |
| Storage | Review filesystem configuration |
| System configuration | Identify potential misconfigurations |

**Important:** No vulnerability or security compromise was established during this initial reconnaissance mission.

The purpose of this stage was information gathering, not exploitation or penetration testing.

## 5. Conclusion

Mission 01 successfully established an initial technical inventory of the Ubuntu Server environment.

The exercise provided practical experience with essential Linux administration and reconnaissance commands.

The following skills were practised:

- Linux system identification.
- Kernel and operating system enumeration.
- Memory and storage inspection.
- User and group identification.
- Network interface discovery.
- Listening socket enumeration.
- Active service identification.
- Basic security assessment methodology.

This initial inventory provides the technical foundation for the next stage of the cybersecurity learning path.

## 6. Next Steps

**Mission 02 — Linux Security Analysis & Hardening**

The next mission will focus on examining the server's security configuration.

Planned activities include:

1. Analysing user accounts and privileges.
2. Reviewing file and directory permissions.
3. Investigating running services.
4. Examining SSH configuration.
5. Identifying potential security weaknesses.
6. Applying basic Linux hardening measures.

---

## 7. Evidence & Screenshots

The following terminal screenshots should be added to document the investigation:

| Screenshot | Description |
|---|---|
| 01 | Operating system and kernel identification |
| 02 | Memory and storage inspection |
| 03 | User identity and group memberships |
| 04 | Network interface configuration |
| 05 | Listening ports |
| 06 | Running system services |

**Repository:** `cybersecurity-portfolio`

**Directory:** `01-linux-reconnaissance/screenshots/`

---

*Disclaimer: This project was conducted exclusively in a controlled personal virtual laboratory for educational purposes.*

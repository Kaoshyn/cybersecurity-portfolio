# Mission 02 — SSH Brute-Force Log Analysis & Linux Permissions Hardening

**Project:** Cybersecurity Learning Lab  
**Mission:** 02 — Log Investigation & File System Hardening  
**Date:** December 3, 2026  
**Platform:** Ubuntu Server (`ubuntulab`)  
**Status:** Completed

---

## 1. Objective

The objective of this mission was to practice two core defensive Linux security skills in a controlled lab environment (`~/lab-cyber`):

1. **Incident Analysis (SSH Logs):** Investigate a simulated `auth.log` file to detect a brute-force attack, separate malicious traffic from legitimate logins, and identify targeted system accounts.
2. **System Hardening (POSIX Permissions):** Audit misconfigured file and directory permissions and apply the principle of least privilege using `chmod`.

---

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Hostname | `ubuntulab` |
| Linux user | `labadmin` |
| Lab directory | `~/lab-cyber` |
| Exercise 1 target | `~/lab-cyber/ex1_ssh_logs/auth.log` |
| Exercise 2 target | `~/lab-cyber/ex2_permissions/` |

---

## 3. Methodology & Findings

### 3.1 Part 1 — SSH Log Analysis (Brute-Force Detection)

**Commands executed:**

```bash
cd ~/lab-cyber/ex1_ssh_logs
grep "Failed password" auth.log
grep "203.0.113.42" auth.log
grep "203.0.113.42" auth.log | grep "Failed password" | grep -v "invalid user"
grep "Accepted" auth.log | grep "203.0.113.42"
```

**Purpose:**

- Isolate failed SSH authentication events.
- Identify the source IP behind the rapid burst of login attempts.
- Distinguish non-existent usernames (`invalid user`) from valid local accounts targeted by the attacker.
- Verify whether the attacker successfully opened an SSH session (`Accepted`).

**Findings:**

- **Attacker IP:** `203.0.113.42`
- **Attack pattern:** `15` failed password attempts within 15 seconds (`08:40:01` to `08:40:15`), followed by a `[preauth]` disconnect at `08:40:16`.
- **Invalid usernames probed (8):** `guest`, `admin`, `test`, `postgres`, `ubuntu`, `deploy`, `oracle`, `backup`.
- **Valid system accounts targeted (2):** `root` (4 attempts) and `labadmin` (3 attempts).
- **Successful logins by attacker:** `0` (all `Accepted` entries in `auth.log` belonged to legitimate source IPs `192.0.2.10`, `192.0.2.15`, and `198.51.100.8`).

---

### 3.2 Part 2 — Linux Permissions Audit & Hardening

**Commands executed:**

```bash
cd ~/lab-cyber/ex2_permissions
ls -la
ls -la coffre

chmod 600 id_rsa_backup
chmod 600 secrets.env
chmod 700 backup.sh
chmod 644 public_notes.txt
chmod 700 coffre
chmod 600 coffre/confidentiel.txt

ls -la
ls -la coffre
```

**Remediation Summary (Before vs. After):**

| Target | Initial Permissions | Security Risk | Hardened Permissions | Rationale |
|---|---|---|---|---|
| `id_rsa_backup` | `644` (`-rw-r--r--`) | Private SSH key readable by all local users | `600` (`-rw-------`) | Owner read/write only |
| `secrets.env` | `666` (`-rw-rw-rw-`) | Credentials & API token readable and modifiable by anyone | `600` (`-rw-------`) | Owner read/write only |
| `backup.sh` | `777` (`-rwxrwxrwx`) | World-writable script (privilege escalation / tampering risk) | `700` (`-rwx------`) | Owner read/write/execute only |
| `public_notes.txt` | `777` (`-rwxrwxrwx`) | Unnecessary write and execute bits for all users | `644` (`-rw-r--r--`) | World-readable, owner-writable, non-executable |
| `coffre/` | `777` (`drwxrwxrwx`) | Private directory exposed to all local users | `700` (`drwx------`) | Owner access & traversal only |
| `coffre/confidentiel.txt` | `644` (`-rw-r--r--`) | Sensitive text readable by group/others | `600` (`-rw-------`) | Owner read/write only, no execute bit |

---

## 4. Security Observations

- **Brute-Force Detection:** Rapid sequential `Failed password` entries from a single IP, especially mixing `invalid user` probes and valid accounts (`root`, `labadmin`), indicate automated credential stuffing or dictionary attacks.
- **Least Privilege:** World-writable (`777` / `666`) files and overly permissive private keys (`644`) expose credentials and allow local command injection. Removing unnecessary `r`, `w`, and `x` bits significantly reduces the local attack surface.
- **Key Takeaway on Octal `chmod`:** Permissions for each role (`u`, `g`, `o`) are summed into a single digit (`r=4`, `w=2`, `x=1`), rather than placed side by side.

---

## 5. Conclusion

Mission 02 built practical hands-on experience in both incident triage and defensive hardening on Ubuntu Server:

- Filtering and correlating SSH authentication logs using `grep`, `grep -v`, and command pipelines (`|`).
- Distinguishing malicious brute-force bursts from isolated legitimate typos.
- Auditing file system permissions with `ls -la`.
- Enforcing least-privilege POSIX permissions with `chmod` (`600`, `644`, `700`).

---

## 6. Next Steps

**Mission 03 — SSH Daemon Hardening & Firewall Configuration**

Planned activities:
1. Auditing `/etc/ssh/sshd_config` (disabling `PermitRootLogin`, enforcing key-based authentication).
2. Reviewing listening services and configuring host firewall rules (`ufw`).
3. Exploring automated brute-force mitigation (`fail2ban`).

---

## 7. Evidence & Screenshots

| Screenshot | Description |
|---|---|
| `01-ssh-bruteforce-grep.png` | Filtering `203.0.113.42` and `Failed password` events in `auth.log` |
| `02-ssh-report-summary.png` | Completed incident report (`rapport.txt`) |
| `03-permissions-before.png` | Initial `ls -la` output showing misconfigured permissions |
| `04-permissions-after.png` | Hardened `ls -la` output after applying `chmod` |

**Repository:** `cybersecurity-portfolio`  
**Directory:** `02-ssh-log-analysis-and-permissions/screenshots/`

---

*Disclaimer: This project was conducted exclusively in a controlled personal virtual laboratory using simulated logs and dummy secrets for educational purposes.*

# Mission 05 — Security Log Monitoring & Time Synchronization Validation

**Project:** Cybersecurity Learning Lab  
**Mission:** 05 — Security Log Monitoring & Time Synchronization Validation  
**Date:** December 7, 2026  
**Platform:** Ubuntu Server 26.04.1 LTS (`ubuntulab`)  
**Status:** Completed

---

## 1. Objective

The objective of this mission was to review security-relevant system and SSH logs, establish an SSH authentication baseline, identify a timekeeping issue that could compromise log correlation, and validate reliable NTP synchronization with Chrony.

---

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Guest OS | Ubuntu Server 26.04.1 LTS (ARM64) |
| Hostname | `ubuntulab` |
| Linux user | `labadmin` |
| Log sources | `journald`, `/var/log/auth.log` |
| Time service | `chrony` |
| Time zone | UTC |

---

## 3. Methodology & Findings

### 3.1 Step 1 — SSH Authentication Log Baseline

SSH service logs and `auth.log` entries were reviewed to distinguish expected administration activity from suspicious authentication events.

**Commands executed:**

```bash
sudo journalctl -u ssh --since "24 hours ago" --no-pager
sudo grep -E "Failed password|Accepted|Invalid user" /var/log/auth.log | tail -n 30
sudo journalctl -u ssh --no-pager | grep -c "Accepted password"
sudo journalctl -u ssh --no-pager | grep -c "Accepted publickey"
sudo journalctl -u ssh --no-pager | grep -c "Failed publickey"
sudo journalctl -u ssh --no-pager | grep -c "Failed password"
sudo journalctl -u ssh --no-pager | grep -c "Invalid user"
```

**Baseline Results:**

| Event | Count | Assessment |
|---|---:|---|
| Historical `Accepted password` events | 8 | Expected administrative logins recorded before the SSH hardening completed |
| `Accepted publickey` events | 2 | Successful Ed25519 key-based logins after Mission 04 |
| `Failed publickey` events | 0 | No rejected public-key authentication attempts observed |
| `Failed password` events | 0 | No password brute-force activity observed |
| `Invalid user` events | 0 | No probes for non-existent accounts observed |

The review also showed a small number of `Connection closed ... [preauth]` events from the local UTM host. These connections were closed before authentication and were not accompanied by failed-password or invalid-user indicators.

---

### 3.2 Step 2 — Timestamp Integrity Check

Accurate timestamps are required to correlate events across logs during an investigation. A comparison of the system clock and the hardware clock revealed a discrepancy:

```bash
date -Is
timedatectl status
```

The system clock was several days behind the RTC. NTP was enabled but not yet synchronized, making the existing log chronology unreliable for incident correlation.

**Corrective action:**

```bash
sudo hwclock --hctosys
```

This safely aligned the system time with the VM hardware clock before Chrony resumed normal NTP synchronization.

---

### 3.3 Step 3 — Chrony Validation

The active time service was identified before further troubleshooting:

```bash
timedatectl show -p CanNTP -p NTP -p NTPSynchronized --all
systemctl list-units --type=service --all | grep -Ei 'chrony|ntp|timesync'
sudo chronyc tracking
sudo chronyc sources -v
```

**Findings:**

| Check | Result |
|---|---|
| NTP capability | Enabled (`CanNTP=yes`, `NTP=yes`) |
| Time service | `chrony.service` active and running |
| Selected source | Canonical NTP source, marked `^*` by Chrony |
| Source reachability | `377` for the listed sources |
| Last measured offset | Less than 1 millisecond |
| Leap status | `Normal` |

Chrony initially logged a forward time jump and briefly had no selectable source after the RTC correction. It then selected NTP sources and completed synchronization.

**Final validation:**

```bash
timedatectl status
```

```text
System clock synchronized: yes
NTP service: active
```

---

### 3.4 Step 4 — Post-Correction Log Review

System warnings and new SSH events were reviewed after synchronization:

```bash
sudo journalctl -k -p warning..alert --since "2026-12-07 11:24:00" --no-pager
sudo journalctl -u chrony --since "2026-12-07 11:24:00" --no-pager
sudo journalctl -u ssh --since "today" --no-pager | grep -E "Accepted|Failed|Invalid user|Connection closed"
```

**Result:**

- No new kernel warnings or alerts were recorded after the correction.
- Chrony recovery messages matched the expected time adjustment and source selection sequence.
- No new SSH authentication events were observed during the final review.

---

## 4. Security Observations

- **Timestamp integrity is a security requirement:** Incorrect system time can break event correlation, complicate incident timelines, and weaken evidence quality.
- **Validate before remediating:** The active NTP implementation was identified as Chrony before attempting service-level troubleshooting.
- **Authentication baselining:** Counting successful and failed authentication events makes unusual activity easier to spot later.
- **Contextual analysis matters:** Historical password logins predated the enforced key-based SSH configuration, while the later `Accepted publickey` entries validated the hardened access path.
- **Alert triage:** Historical Chrony and graphics-driver messages were separated from current security-relevant alerts; no post-correction kernel warning remained.

---

## 5. Conclusion

Mission 05 built practical monitoring and investigation skills for a Linux server:

- Reviewing system, SSH and authentication logs.
- Establishing an SSH authentication baseline.
- Detecting and correcting a system clock discrepancy.
- Identifying Chrony as the active NTP service.
- Validating NTP sources, synchronization status and post-correction log health.

---

## 6. Next Steps

**Mission 06 — Network Traffic Analysis & Detection**

Planned activities:
1. Capturing and filtering traffic with `tcpdump` and Wireshark.
2. Analysing DNS, HTTP and TLS traffic in the lab.
3. Detecting a controlled network scan and documenting the findings.

---

## 7. Evidence & Screenshots

| Screenshot | Description |
|---|---|
| `01-ssh-authentication-baseline.png` | SSH service and `auth.log` review showing historical password logins and later Ed25519 key-based logins |
| `02-clock-correction-and-ssh-counts.png` | System time corrected from the RTC and SSH event counts recorded |
| `03-chrony-tracking-and-sources.png` | Chrony tracking data and reachable NTP sources |
| `04-time-synchronization-validated.png` | Final `timedatectl` confirmation: system clock synchronized and NTP active |
| `05-post-correction-log-review.png` | No new kernel warning; Chrony recovery sequence after the clock correction |

**Repository:** `cybersecurity-portfolio`  
**Directory:** `05-security-log-monitoring-and-time-synchronization/screenshots/`

---

*Disclaimer: This project was conducted exclusively in a controlled personal virtual laboratory for educational purposes.*

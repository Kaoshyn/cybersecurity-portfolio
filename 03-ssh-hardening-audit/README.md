# Mission 03 — SSH Daemon Configuration Audit & Hardening

**Project:** Cybersecurity Learning Lab  
**Mission:** 03 — SSH Service Security Audit & Hardening  
**Date:** December 3, 2026  
**Platform:** Ubuntu Server 26.04.1 LTS (`ubuntulab`)  
**Status:** Completed

---

## 1. Objective

The objective of this mission was to audit a simulated OpenSSH daemon configuration (`sshd_config`) in a safe sandbox (`~/lab-cyber/ex3_ssh_hardening`), identify insecure directives, apply industry-standard hardening settings, and validate the resulting configuration syntax before deployment.

---

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Guest OS | Ubuntu 26.04.1 LTS (ARM64) |
| Kernel | `7.0.0-44-generic` |
| Hostname | `ubuntulab` |
| Linux user | `labadmin` |
| Lab directory | `~/lab-cyber/ex3_ssh_hardening` |
| Target files | `sshd_config`, `sshd_config.orig`, `audit.txt` |

---

## 3. Methodology & Findings

### 3.1 Step 1 — Configuration Audit

**Commands executed:**

```bash
cd ~/lab-cyber/ex3_ssh_hardening
cat sshd_config
nano audit.txt
cat audit.txt
```

**Identified Weaknesses:**

| # | Directive | Initial Value | Security Risk |
|---|---|---|---|
| 1 | `PermitRootLogin` | `yes` | Allows direct remote login as `root` |
| 2 | `PasswordAuthentication` | `yes` | Exposes SSH to password brute-force attacks |
| 3 | `PermitEmptyPasswords` | `yes` | Allows login with blank passwords |
| 4 | `MaxAuthTries` | `10` | Excessive authentication attempts allowed per connection |
| 5 | `X11Forwarding` | `yes` | Unnecessary GUI forwarding increases attack surface on a headless server |

---

### 3.2 Step 2 — Hardening & Diff Verification

**Commands executed:**

```bash
nano sshd_config
diff -u sshd_config.orig sshd_config
```

**Applied Hardening Changes:**

```diff
-PermitRootLogin yes
+PermitRootLogin no
 PubkeyAuthentication yes
-PasswordAuthentication yes
-PermitEmptyPasswords yes
-MaxAuthTries 10
+PasswordAuthentication no
+PermitEmptyPasswords no
+MaxAuthTries 3
 LoginGraceTime 120
...
-X11Forwarding yes
+X11Forwarding no
```

---

### 3.3 Step 3 — Syntax Validation

Before reloading an SSH service in production, configuration syntax must always be verified to prevent administrative lockouts.

**Command executed:**

```bash
/usr/sbin/sshd -t -f sshd_config -h lab_host_key && echo "Syntaxe OK"
```

**Result:**

```text
Syntaxe OK
```

---

## 4. Security Observations

- **Defense in Depth:** Disabling `PermitRootLogin` and `PasswordAuthentication` directly mitigates the brute-force patterns observed in Mission 02 (`auth.log` analysis), enforcing key-based authentication (`PubkeyAuthentication yes`) instead.
- **Attack Surface Reduction:** Lowering `MaxAuthTries` to `3` and disabling `X11Forwarding` limits credential-guessing bandwidth and removes unused features on a server environment.
- **Safe Change Management:** Keeping a baseline backup (`sshd_config.orig`), verifying edits with `diff -u`, and running `sshd -t` before restarting `sshd` prevents configuration typos from causing remote lockouts.

---

## 5. Conclusion

Mission 03 reinforced defensive SSH administration and safe configuration management practices:

- Auditing OpenSSH directives against security best practices.
- Hardening `sshd_config` (`PermitRootLogin`, `PasswordAuthentication`, `PermitEmptyPasswords`, `MaxAuthTries`, `X11Forwarding`).
- Comparing baseline vs. hardened files with `diff -u`.
- Validating SSH daemon configuration syntax with `sshd -t`.

---

## 6. Next Steps

**Mission 04 — SSH Key-Based Authentication & Host Firewall Hardening**

Planned activities:
1. Generating an Ed25519 SSH key pair and configuring passwordless key authentication.
2. Auditing local user accounts and `sudo` privileges.
3. Configuring and verifying host firewall rules (`ufw`).

---

## 7. Evidence & Screenshots

| Screenshot | Description |
|---|---|
| `01-ssh-audit-findings.png` | Documented audit findings in `audit.txt` |
| `02-sshd-config-diff.png` | `diff -u` output showing before/after hardening changes |
| `03-sshd-syntax-check.png` | Successful `sshd -t` syntax verification (`Syntaxe OK`) |

**Repository:** `cybersecurity-portfolio`  
**Directory:** `03-ssh-hardening-audit/screenshots/`

---

*Disclaimer: This project was conducted exclusively in a controlled personal virtual laboratory using a sandboxed configuration file for educational purposes.*

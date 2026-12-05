# Mission 04 — SSH Key-Based Authentication & UFW Firewall Hardening

**Project:** Cybersecurity Learning Lab  
**Mission:** 04 — SSH Key-Based Authentication & Host Firewall Hardening  
**Date:** December 5, 2026  
**Platform:** Ubuntu Server 26.04.1 LTS (`ubuntulab`)  
**Status:** Completed

---

## 1. Objective

The objective of this mission was to secure live remote access to the Ubuntu lab server with an Ed25519 SSH key, disable password and root SSH logins, validate the effective SSH daemon configuration, and restrict inbound network access with UFW while preserving OpenSSH connectivity.

---

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Guest OS | Ubuntu Server 26.04.1 LTS (ARM64) |
| Hostname | `ubuntulab` |
| Linux user | `labadmin` |
| Client | macOS Terminal |
| SSH authentication | Ed25519 key pair (`id_ed25519_ubuntulab`) |
| Firewall | UFW with the `OpenSSH` application profile |

---

## 3. Methodology & Validation

### 3.1 Step 1 — Key-Based SSH Authentication

An Ed25519 SSH key was used to authenticate the `labadmin` account from macOS. The private key remains on the client and is protected with a passphrase.

### 3.2 Step 2 — SSH Daemon Hardening

The effective SSH daemon settings were checked after hardening:

```bash
sudo sshd -T | grep permitrootlogin
sudo sshd -T | grep passwordauthentication
sudo systemctl restart ssh
```

**Validated Settings:**

| Directive | Effective value | Security impact |
|---|---|---|
| `PasswordAuthentication` | `no` | Removes password-based SSH login and its brute-force exposure |
| `PermitRootLogin` | `no` | Prevents direct SSH login as `root` |

### 3.3 Step 3 — Remote Connection Test from macOS

After restarting SSH, a new connection was successfully established from macOS using the Ed25519 key:

```bash
ssh -i ~/.ssh/id_ed25519_ubuntulab labadmin@192.168.64.3
```

The successful login confirmed that key-based access remained functional after password authentication and direct root access were disabled.

---

## 4. UFW Firewall Configuration

Before enabling the firewall, the available application profile was checked and OpenSSH was explicitly allowed to avoid locking out the active SSH session.

**Commands executed:**

```bash
sudo ufw status verbose
sudo ufw app list
sudo ufw allow OpenSSH
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

**Validated Firewall State:**

| Setting | Result |
|---|---|
| UFW status | Active |
| Default inbound policy | `deny` |
| Default outbound policy | `allow` |
| OpenSSH / IPv4 | `22/tcp ALLOW IN Anywhere` |
| OpenSSH / IPv6 | `22/tcp ALLOW IN Anywhere (v6)` |

---

## 5. Security Observations

- **Key-only remote access:** Disabling `PasswordAuthentication` reduces exposure to password guessing and credential-stuffing attacks observed during the SSH log-analysis exercise in Mission 02.
- **Root-account protection:** `PermitRootLogin no` requires administrators to authenticate with a standard account before using privileged commands.
- **Lockout prevention:** The OpenSSH UFW profile was allowed before UFW was enabled, and a second connection from macOS confirmed that remote administration remained available.
- **Network exposure reduction:** UFW denies unsolicited inbound traffic by default while retaining the necessary SSH rule on both IPv4 and IPv6.

---

## 6. Conclusion

Mission 04 completed a practical, defense-in-depth hardening workflow for the Ubuntu lab server:

- Using an Ed25519 SSH key for remote authentication.
- Disabling SSH password authentication and direct root login.
- Checking the effective `sshd` configuration and testing a new macOS key-based connection.
- Activating UFW with deny-incoming and allow-outgoing policies.
- Allowing OpenSSH safely on IPv4 and IPv6.

---

## 7. Evidence & Screenshots

| Screenshot | Description |
|---|---|
| `01-ufw-preflight.png` | UFW initially inactive; the available `OpenSSH` application profile is listed before activation |
| `02-ufw-active-rules.png` | Active UFW status with deny-incoming, allow-outgoing, and OpenSSH rules for IPv4 and IPv6 |

**Repository:** `cybersecurity-portfolio`  
**Directory:** `04-ssh-key-authentication-and-ufw-hardening/screenshots/`

---

*Disclaimer: This project was conducted exclusively in a controlled personal virtual laboratory for educational purposes.*

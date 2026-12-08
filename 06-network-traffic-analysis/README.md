# Mission 06 — Network Traffic Analysis & Detection

**Project:** Cybersecurity Learning Lab  
**Mission:** 06 — Network Traffic Analysis & Detection  
**Date:** December 8, 2026  
**Platform:** Ubuntu Server 26.04.1 LTS (`ubuntulab`, ARM64) + macOS Terminal / Wireshark  
**Status:** Completed

---

## 1. Objective

The objective of this mission was to capture network traffic from the Ubuntu lab server, transfer the packet capture to macOS, and inspect it in Wireshark. The analysis focused on TCP connection establishment, TCP analysis flags, DNS record types, and the limits of interpreting isolated packet-level indicators.

---

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Host | MacBook Air M1 (2020), macOS |
| Virtualization | UTM |
| Guest OS | Ubuntu Server 26.04.1 LTS (ARM64 / aarch64) |
| Hostname | `ubuntulab` |
| Linux user | `labadmin` |
| Capture interface | `enp0s1` |
| Remote access | SSH from macOS |
| Capture tool | `tcpdump` |
| Analysis tool | Wireshark on macOS |
| Capture file | `mission06-capture.pcap` |

---

## 3. Methodology & Results

### 3.1 Step 1 — Live Traffic Inspection with tcpdump

The network interface was monitored from the Ubuntu VM with numeric address and port output enabled:

```bash
sudo tcpdump -i enp0s1 -nn
```

The observed traffic included HTTPS communication from the VM and NTP traffic. One observed HTTPS flow was from `192.168.64.3:51156` to `172.217.112.4:443`. An NTP packet was also observed from `91.189.91.113:123` to `192.168.64.3:35337`.

### 3.2 Step 2 — Bounded Packet Capture

A capture was saved to a PCAP file, with tcpdump configured to stop after 30 packets:

```bash
sudo tcpdump -i enp0s1 -nn -c 30 -w mission06-capture.pcap
```

**Capture result:**

| Metric | Observed result |
|---|---:|
| Packets captured | 30 |
| Packets received by filter | 33 |
| Packets dropped by kernel | 0 |
| PCAP file size | 5,382 bytes |

The distinction between the 30 packets written by the bounded capture and the 33 packets reported as received by the filter is retained as shown by the command output.

### 3.3 Step 3 — Transfer to macOS

The capture file was copied from the Ubuntu VM to the Mac's Downloads directory over SSH:

```bash
scp -i ~/.ssh/id_ed25519_ubuntulab labadmin@192.168.64.3:~/mission06-capture.pcap ~/Downloads/
```

The transferred file was reported as 5,382 bytes.

### 3.4 Step 4 — Wireshark Protocol and TCP Analysis

The PCAP was opened in Wireshark. The following display filters were used during the inspection:

| Display filter | Purpose |
|---|---|
| `ntp` | Isolate NTP traffic |
| `tcp` | Display TCP traffic |
| `icmpv6` | Display ICMPv6 traffic |
| `tcp.flags.syn == 1` | Find TCP packets with SYN set |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Isolate initial SYN packets |
| `tcp.flags.syn == 1 && tcp.flags.ack == 1` | Isolate SYN-ACK packets |
| `tcp.analysis.duplicate_ack` | Find packets marked as duplicate acknowledgements |
| `tcp.analysis.retransmission` | Find packets marked as TCP retransmissions |

**TCP three-way handshake observed:**

| Frame | Direction | TCP flags / observation |
|---:|---|---|
| 27 | `192.168.64.3 → 172.217.116.4` | SYN |
| 28 | `172.217.116.4 → 192.168.64.3` | SYN-ACK |
| 29 | `192.168.64.3 → 172.217.116.4` | ACK; source port `38740`, destination port `443`, Seq `1`, Ack `1` |

These three frames show the expected SYN, SYN-ACK, ACK sequence for the observed TCP connection.

**Additional TLS observation:**

Frame 31 contained a TLS 1.3 ClientHello with the Server Name Indication (SNI) `daily-cloudcode-pa.googleapis.com`. TLS Application Data was also observed; the application payload was encrypted in the capture.

### 3.5 Step 5 — TCP Analysis Flags

Wireshark marked two packets of interest:

| Frame | Wireshark observation | Packet details |
|---:|---|---|
| 63 | `TCP Dup ACK 63#1` | Duplicate acknowledgement indication |
| 64 | `TCP Out-Of-Order` | Source port `443` to destination port `38740`; sequence `14076`; acknowledgment `2228`; segment length `1400` |

**Cautious interpretation:**

- A Duplicate ACK can occur when a receiver is still waiting for data in sequence, or when segments arrive in an unexpected order. It can be associated with packet loss, reordering, or network delay.
- The Out-Of-Order label indicates that Wireshark's sequence analysis saw this segment outside the expected sequence at the point it was captured.
- These two observations are useful troubleshooting indicators, but they do not, by themselves, establish the cause. They are not proof of malicious activity or of a network attack.

The retransmission display filter `tcp.analysis.retransmission` returned no packets in this capture. This means no packets were marked as retransmissions by that filter in the inspected file; it does not prove that retransmissions never occurred elsewhere or outside this capture window.

### 3.6 Step 6 — DNS A and AAAA Observations

DNS traffic was reviewed to distinguish IPv4 address records from IPv6 address records.

| Observed DNS question / name | Record type | Observed answer |
|---|---|---|
| `example.net` | A | `104.20.21.8`, `172.66.175.59` |
| `oauth2.googleapis.com` | AAAA | `2a00:1450:400c:c04::5f` |
| `oauth2.googleapis.com` | A | `142.251.168.95` |
| `daily-cloudcode-pa.googleapis.com` | AAAA and A | 8 IPv6 addresses and 8 IPv4 addresses were observed for the respective record types |

**DNS record interpretation:**

- **A** returns IPv4 address records.
- **AAAA** returns IPv6 address records.

For example, the question `AAAA? oauth2.googleapis.com` requests an IPv6 address record. The A and AAAA record types therefore answer different address-family questions for a DNS name.

---

## 4. Security Observations

- **Packet capture and evidence handling:** Capturing to a PCAP file made it possible to preserve traffic for offline analysis in Wireshark rather than relying only on terminal output.
- **TCP connection analysis:** The SYN, SYN-ACK, ACK sequence provided a concrete example of TCP connection establishment.
- **Interpretation requires context:** Duplicate ACK and Out-Of-Order labels can indicate transport-level delivery or sequencing conditions, but isolated observations do not establish an attack or its cause.
- **Negative filter results have a limited scope:** The retransmission filter returned no matching packets in this file. This is a statement about the inspected capture, not a guarantee about all network activity.
- **DNS address families:** Distinguishing A from AAAA records is essential when identifying whether a DNS response supplies IPv4 or IPv6 addresses.
- **Encrypted application traffic:** The TLS 1.3 ClientHello exposed the SNI hostname, while subsequent TLS Application Data remained encrypted in the capture.

---

## 5. Conclusion

Mission 06 completed a practical network traffic analysis workflow:

- Inspecting live traffic on the Ubuntu VM with `tcpdump`.
- Capturing a bounded packet sample and saving it as a PCAP file.
- Transferring the capture securely to macOS over SSH.
- Identifying a TCP three-way handshake in Wireshark.
- Reviewing Duplicate ACK and Out-Of-Order analysis labels without overstating their significance.
- Checking the retransmission filter and recording that it returned no matching packets.
- Distinguishing DNS A (IPv4) and AAAA (IPv6) observations.
- Recognising the difference between visible TLS handshake metadata and encrypted application data.

---

## 6. Evidence & Reproducibility

The recorded command sequence for reproducing the capture and transfer is:

```bash
# On the Ubuntu VM
sudo tcpdump -i enp0s1 -nn
sudo tcpdump -i enp0s1 -nn -c 30 -w mission06-capture.pcap

# From macOS Terminal
scp -i ~/.ssh/id_ed25519_ubuntulab labadmin@192.168.64.3:~/mission06-capture.pcap ~/Downloads/
```

The Wireshark analysis was performed on the transferred `mission06-capture.pcap` file. No additional packet counts, scan activity, or security incidents are asserted beyond the observations recorded above.

**Repository:** `cybersecurity-portfolio`  
**Directory:** `06-network-traffic-analysis/`

---

*Disclaimer: This project was conducted exclusively in a controlled personal virtual laboratory for educational purposes.*

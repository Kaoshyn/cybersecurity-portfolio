# Mission 06 — Network Traffic Analysis & Detection

**Project:** Cybersecurity Learning Lab  
**Mission:** 06 — Network Traffic Analysis & Detection  
**Platform:** Ubuntu Server 26.04.1 LTS (`ubuntulab`, ARM64) + macOS Terminal / Wireshark  
**Status:** Completed

---

## 1. Objective

Capture network traffic from the Ubuntu lab server with `tcpdump`, transfer PCAP evidence to macOS, and analyse TCP and DNS traffic in Wireshark. The exercise focused on TCP connection establishment, Wireshark TCP analysis indicators, and IPv4/IPv6 DNS records.

---

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Host | MacBook Air M1 (2020), macOS |
| Virtualization | UTM |
| Guest OS | Ubuntu Server 26.04.1 LTS (ARM64 / aarch64) |
| Hostname | `ubuntulab` |
| Linux user | `labadmin` |
| Network interface used for capture | `enp0s1` |
| Capture / analysis tools | `tcpdump`, Wireshark |
| Remote access | SSH from macOS |

---

## 3. Methodology & Results

### 3.1 Step 1 — Capture DNS Traffic with tcpdump

DNS traffic was captured on the Ubuntu VM using the DNS port filter and a bounded packet capture:

```bash
sudo tcpdump -i enp0s1 -nn -c 20 port 53
```

The observed DNS client was `192.168.64.3` and the resolver was `192.168.64.1`.

### 3.2 Step 2 — Save and Transfer the PCAP

A separate PCAP, `mission06-handshake.pcap`, was opened in Wireshark for TCP handshake analysis. The file was transferred from the Ubuntu VM to macOS using the established SSH/SCP workflow.

The available conversation evidence establishes the capture filename and the use of the SSH/SCP transfer workflow. Packet totals and file-size values are intentionally not included here.

### 3.3 Step 3 — TCP Three-Way Handshake in Wireshark

The capture `mission06-handshake.pcap` contained 73 packets in total, with 2 packets displayed under the active view/filter at the time of the reported count.

The TCP three-way handshake was identified in frames 27–29:

| Frame | Direction | TCP flags / observation |
|---:|---|---|
| 27 | `192.168.64.3:38740 → 172.217.116.4:443` | SYN |
| 28 | `172.217.116.4:443 → 192.168.64.3:38740` | SYN-ACK |
| 29 | `192.168.64.3:38740 → 172.217.116.4:443` | ACK |

This is the expected SYN, SYN-ACK, ACK sequence used to establish a TCP connection.

### 3.4 Step 4 — TCP Duplicate ACK and Out-Of-Order

The TCP analysis review identified the following adjacent frames:

| Frame | Direction / details | Wireshark observation |
|---:|---|---|
| 62 | ACK, `192.168.64.3:38740 → 172.217.116.4:443`; Seq `2228`, Ack `9876`, length `0` | ACK |
| 63 | ACK, same direction; Seq `2228`, Ack `14076`, length `0` | `TCP Dup ACK` |
| 64 | `172.217.116.4:443 → 192.168.64.3:38740`; Seq `14076`, Ack `2228`, length `1400` | `TCP Out-Of-Order` |

**Cautious interpretation:**

- A Duplicate ACK is an acknowledgement repeating an acknowledgement number already seen. It can be associated with a receiver waiting for missing data, segment reordering, or packet loss.
- Wireshark's Out-Of-Order label indicates that the segment appeared outside the sequence order expected by its TCP analysis at that point in the capture.
- These indicators warrant contextual review, but do not independently establish the cause or demonstrate malicious activity.

The display filter `tcp.analysis.retransmission` returned no packets in the inspected capture. This is limited to the packets available in this PCAP and does not prove that retransmissions did not occur outside the capture or in other traffic.

### 3.5 Step 5 — DNS A and AAAA Observations

DNS queries and answers were examined for the client `192.168.64.3` and resolver `192.168.64.1`.

| DNS name | Record type | Observed answer |
|---|---|---|
| `example.net` | A | `104.20.21.8`, `172.66.175.59` |
| `oauth2.googleapis.com` | AAAA | `2a00:1450:400c:c04::5f` |
| `oauth2.googleapis.com` | A | `142.251.168.95` |
| `daily-cloudcode-pa.googleapis.com` | A | `172.217.119.4`, `172.217.118.4`, `172.217.116.4`, `172.217.114.4`, `172.217.117.4`, `172.217.113.4`, `172.217.112.4`, `172.217.115.4` |\n| `daily-cloudcode-pa.googleapis.com` | AAAA | `2001:4860:4840:400::`, `2001:4860:4843:400::`, `2001:4860:4842:400::`, `2001:4860:4847:400::`, `2001:4860:4846:400::`, `2001:4860:4841:400::`, `2001:4860:4845:400::`, `2001:4860:4844:400::` |

**DNS record interpretation:**

- **A** records map a DNS name to an IPv4 address.
- **AAAA** records map a DNS name to an IPv6 address.

The exercise demonstrated that the same DNS name can be queried for either address family, and that A and AAAA responses contain different address formats.

---

## 4. Security & Analysis Notes

- **TCP establishment:** Frames 27–29 provided evidence of a complete TCP three-way handshake for the observed connection.
- **Transport troubleshooting:** The Duplicate ACK and Out-Of-Order indicators are useful signals when investigating delivery and sequence behaviour. They are not, on their own, evidence of an attack.
- **Scope of negative results:** The retransmission filter produced no matching packets in the inspected capture. This statement applies only to that file and its capture window.
- **DNS visibility:** A and AAAA records expose IPv4 and IPv6 address mappings respectively. Recording both types helps avoid overlooking IPv6-related name resolution.

---

## 5. Conclusion

Mission 06 practised a basic packet-analysis workflow and developed the ability to:

- Capture selected network traffic from the Ubuntu VM with `tcpdump`.
- Open a PCAP in Wireshark for offline inspection.
- Identify the TCP SYN, SYN-ACK, ACK handshake.
- Recognise Duplicate ACK and Out-Of-Order analysis indicators while avoiding unsupported conclusions.
- Apply the retransmission display filter and document its no-match result within the scope of the capture.
- Distinguish DNS A (IPv4) and AAAA (IPv6) records and record observed answers.

---

## 6. Evidence & Reproducibility

The DNS capture command recorded during the exercise was:

```bash
sudo tcpdump -i enp0s1 -nn -c 20 port 53
```

The TCP analysis was performed in Wireshark using `mission06-handshake.pcap`. The capture was transferred from the Ubuntu VM to macOS through the SSH/SCP workflow.

No security incident, network attack, or root cause for the TCP analysis indicators is asserted by this exercise.

---

*Disclaimer: This project was conducted exclusively in a controlled personal virtual laboratory for educational purposes.*

# Network Forensics: C2 Beaconing & Cleartext Exfiltration Analysis

**Tools & Technologies:** `Wireshark` `Packet Analysis (PCAP)` `DNS & TCP Inspection` `FTP Protocol Analysis` `SHA-256 Hashing` `Digital Forensics`

## Overview
Analyzed a 1,220-packet network capture (`capture.pcap`) recorded from a compromised Windows 10 workstation (`LAKESH-LT73`, `10.123.151.98`). Using `Wireshark`, I verified the file's hash to ensure evidence integrity, traced an unrecognized DNS query to a scheduled Command-and-Control (C2) beacon, recovered cleartext FTP login credentials, and calculated the size of a database archive pushed out to an external server.

## Environment & Scope
* **Case ID:** `RH-2026-5160-LASS`
* **Affected Host:** `LAKESH-LT73` (`10.123.151.98`, Windows 10 Pro)
* **Evidence File:** `capture.pcap` (`861.5 KB`, `1,220` packets)
* **SHA-256 Hash:** `35c0638fc61e1f37fb51661c768f58a063d824d450a7152f449d099ae7eae946`

![Evidence Hash Verification](images/01-evidence-hash-verification.png)

---

## Forensic Investigation Steps

### 1. Evidence Integrity & Anomalous DNS Discovery
* Ran `sha256sum` on `capture.pcap` before opening the file to verify that the evidence matched its original hash.
* Applied a `dns` display filter in `Wireshark` and spotted an unusual lookup for `metrics-telemetry5.top` at the beginning of the capture, which resolved to external IP `103.244.61.214`.

![DNS Lookup for Malicious C2 Domain](images/02-dns-c2-lookup.png)

### 2. Command-and-Control (C2) Beacon Pattern Analysis
* Filtered the capture using `ip.addr == 103.244.61.214` to isolate all traffic between `10.123.151.98` and the external server.
* Found **6 separate TCP SYN check-ins** heading to destination port `8443` (Packets `3`, `14`, `25`, `36`, `47`, and `58`).
* Subtracted consecutive connection timestamps (`207.45s - 147.47s`), confirming the host was beaconing out on an automated **60-second schedule**.

![C2 Beaconing Intervals on Port 8443](images/03-c2-beacon-intervals.png)

### 3. Cleartext Credential Recovery & Passive FTP Port Decoding
* Filtered for `ftp` control traffic (`tcp.port == 21`) to inspect an outbound session to `203.146.45.73`.
* Pulled cleartext credentials straight from the control stream (`USER ftpuser` and `PASS Monkey44@`), followed by a `STOR customer_export.zip` upload command.
* Decoded the server's `227 Entering Passive Mode (203,146,45,73,225,214)` reply using `(225 * 256) + 214`, confirming the passive data transfer ran over **TCP port `57814`**.

![FTP Control Stream and Cleartext Credentials](images/04-ftp-cleartext-credentials.png)

![Passive FTP Port Byte Calculation](images/05-ftp-passive-port-calculation.png)

### 4. Data Exfiltration Quantification
* Isolated `tcp.stream eq 7` (`ftp-data` on port `57814`) and opened the reassembled TCP stream in `Wireshark`.
* Verified that `LAKESH-LT73` transferred **812,032 bytes (`793 kB`)** of `customer_export.zip` in the clear to `203.146.45.73` across 544 client packets.

![Reassembled FTP Data Exfiltration Stream](images/06-ftp-exfiltration-stream.png)

---

## Indicators of Compromise (IOCs) & Findings Summary
* **C2 Domain:** `metrics-telemetry5.top`
* **C2 Server IP / Port:** `103.244.61.214:8443` (6 check-ins at ~60-second intervals)
* **Exfiltration Server IP / Ports:** `203.146.45.73` (Control: `TCP/21`, Passive Data: `TCP/57814`)
* **Compromised / Used Credentials:** `ftpuser` : `Monkey44@` (Cleartext FTP)
* **Exfiltrated File:** `customer_export.zip` (`812,032 bytes` / `793 kB`)

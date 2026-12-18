# Network Traffic Analysis & Cleartext Shell Detection

**Tools & Technologies:** `Wireshark 4.0.10` `Nmap` `Netcat` `Kali Linux` `Ubuntu`

## Overview
For this lab, I captured and analyzed live network traffic in Wireshark on a Kali Linux VM to inspect protocol behavior across the OSI model. I started with baseline UDP service discovery and HTTP packet inspection, then moved into reconstructing full TCP streams. Finally, I simulated a cleartext Netcat bind shell over port 777 to see how unauthorized command-and-control traffic shows up on the wire.

## Environment & Scope
* **Network Segment / Platform:** Internal Virtual Lab LAN (`192.168.10.0/24`)
* **Target Systems:**
  * `kali` (`192.168.10.25`) — Analyst workstation running Wireshark and Netcat listener
  * `ubuntu19` (`192.168.10.31`) — Client host generating web traffic and connecting to the listener
  * `Internal Server` (`192.168.10.10`) — Local DNS/infrastructure server scanned during discovery

![01 - Environment Overview](images/01-environment-overview.png)

---

## Investigation Steps

### 1. UDP Service Discovery & Baseline Capture (`192.168.10.10` / `192.168.10.25`)
* Started a live packet capture on the `eth0` interface while browsing `neverssl.com` to generate unencrypted web traffic.
* Ran a fast UDP scan (`sudo nmap -sU 192.168.10.10 -F`) against the local server, confirming active services on `53/udp` (DNS), `88/udp` (Kerberos), `123/udp` (NTP), and `137/udp` (NetBIOS-NS).

![02 - UDP Scan and Wireshark Capture](images/02-udp-scan-capture.png)

### 2. Display Filtering & Hex/ASCII Payload Inspection (`192.168.10.25`)
* **Finding / Objective:** Isolate unencrypted HTTP traffic and extended TCP headers from background subnet noise to inspect raw application payloads.
* **Action Taken:**
  * Applied targeted display filters including `http and ip.src == 192.168.10.25`, `tcp.hdr_len > 35 or ntp`, and `tcp.flags.push == 1 and tcp.port == 80`.
  * Inspected the raw bytes pane for Packet `146639` (`34.223.124.45`), confirming how hexadecimal values map directly to readable ASCII text (`Host: neverssl.com` and `User-Agent` headers).

![03 - HTTP Hex and ASCII Inspection](images/03-http-hex-inspection.png)

### 3. TCP Stream Reconstruction & Netcat Shell Capture (`192.168.10.25` / `192.168.10.31`)
* **Finding / Objective:** Reassemble fragmented web sessions and capture unauthorized cleartext shell traffic over a non-standard port.
* **Action Taken:**
  * Filtered for `tcp contains "info.cern.ch"` (`188.184.67.127`) and used **Follow > TCP Stream** (`tcp.stream eq 25`) to reconstruct the full Apache HTTP response and HTML source.

![04 - TCP Stream Reconstruction](images/04-tcp-stream-reconstruction.png)

  * Started a persistent Netcat listener (`nc -l -k -p 777 -e /bin/bash`), set a Wireshark capture filter for `port 777`, and executed `hostname` and `whoami` from `192.168.10.31`.

![05 - Cleartext Netcat Shell Capture](images/05-cleartext-netcat-capture.png)

---

## Verification & Outcome
* Confirmed cleartext command execution by filtering the port 777 capture with `tcp contains "kali"` and `tcp contains "labuser"`, which immediately exposed the plaintext shell outputs inside TCP `[PSH, ACK]` packets.
* Validated the defensive need to replace unencrypted protocols (HTTP, raw Netcat sockets) with HTTPS and SSH, while blocking inbound connections on non-standard ports via host firewall rules.

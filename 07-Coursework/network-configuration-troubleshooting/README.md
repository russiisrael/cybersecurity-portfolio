# Enterprise Network Configuration & Connectivity Troubleshooting

**Tools & Technologies:** `Linux Networking (iproute2)` `Windows Server` `TCP/IP & Subnetting` `Active Directory DNS` `ICMP Diagnostics`

## Overview
Diagnosed and resolved multi-host network misconfigurations across four Linux and Windows systems (`Fileshare`, `AD-Server`, `Prod-Joomla`, and `Workstation-Desk`) in a segmented enterprise environment. By comparing live interface settings against the baseline network topology, I corrected wrong-subnet IP assignments, `/32` subnet masks, and missing default gateways to restore inter-VLAN routing and Active Directory domain authentication.

## Environment & Scope
* **Internal Subnets:**
  * Screened Subnet: `172.16.10.0/24` (Gateway: `172.16.10.250`)
  * Userspace Subnet: `172.16.20.0/24` (Gateway: `172.16.20.250`)
  * Production Subnet: `172.16.30.0/24` (Gateway: `172.16.30.250`)
* **Target Systems:** `Fileshare` (`172.16.30.100`), `AD-Server` (`172.16.30.55`), `Prod-Joomla` (`172.16.10.100`), and `Workstation-Desk` (`172.16.20.60`)

![Network Topology](images/01-network-topology.png)

---

## Troubleshooting & Remediation Steps

### 1. Production File Server Interface & Routing (`Fileshare` — Linux)
* **Issue:** Checking `ip addr` on interface `ens160` showed the host was assigned `172.16.10.100/24` (belonging to the Screened Subnet) and had no default gateway configured, isolating it from the Production network.
* **Fix:**
  * Removed the conflicting IP (`sudo ip addr del 172.16.10.100/24 dev ens160`) and assigned the proper Production IP (`sudo ip addr add 172.16.30.100/24 dev ens160`).
  * Added the Production default gateway (`sudo ip route add default via 172.16.30.250 dev ens160`) and verified outbound connectivity by pinging `172.16.30.250` and the ISP gateway (`172.31.2.1`).

![Fileshare IP and Route Configuration](images/02-fileshare-ip-route-fix.png)

### 2. Domain Controller IPv4 & Subnet Mask Repair (`AD-Server` — Windows Server)
* **Issue:** Running `ipconfig` revealed `Ethernet0` was misconfigured with an out-of-subnet IP (`172.16.10.66`) and a single-host `/32` subnet mask (`255.255.255.255`), preventing other hosts from reaching DNS or Active Directory services.
* **Fix:**
  * Opened `ncpa.cpl` and updated `Ethernet0` IPv4 properties to `172.16.30.55` with a `/24` subnet mask (`255.255.255.0`), keeping `172.16.30.250` as the default gateway.
  * Verified local subnet communication by pinging `172.16.30.250` and `Fileshare` (`172.16.30.100`).

![AD-Server IPv4 Properties Fix](images/03-ad-server-ipv4-fix.png)

### 3. Screened Subnet Default Gateway Restoration (`Prod-Joomla` — Linux)
* **Issue:** While `ens32` held the correct IP (`172.16.10.100/24`), `ip route show` confirmed the default gateway route was completely missing, blocking cross-subnet traffic.
* **Fix:**
  * Added the Screened Subnet gateway (`sudo ip route add default via 172.16.10.250 dev ens32`) and confirmed inter-VLAN routing with a successful ping to `Fileshare` (`172.16.30.100`).

![Prod-Joomla Default Route Fix](images/04-prod-joomla-gateway-fix.png)

### 4. Client Workstation Connectivity & Domain Login (`Workstation-Desk` — Windows)
* **Issue:** Domain login (`PRETTYSAFE\playerone`) failed with a `"domain isn't available"` error. Signing in locally (`.\playerone`) and checking `ipconfig` showed `Ethernet0` had a wrong-subnet IP (`172.16.10.5`) and a `/32` mask (`255.255.255.255`), blocking traffic to the Domain Controller.
* **Fix:**
  * Updated `Ethernet0` IPv4 settings to `172.16.20.60` with mask `255.255.255.0`, gateway `172.16.20.250`, and preferred DNS pointing to `AD-Server` (`172.16.30.55`).
  * Verified connectivity to both `172.16.20.250` and `172.16.30.55`, then confirmed `PRETTYSAFE\playerone` domain authentication worked normally.

![Workstation Domain Unavailable Error](images/05-workstation-domain-error.png)

![Workstation IPv4 Configuration Fix](images/06-workstation-ipv4-fix.png)

---

## Verification & Outcome
* Restored full Layer 3 routing across all three internal subnets (`172.16.10.0/24`, `172.16.20.0/24`, and `172.16.30.0/24`) and confirmed Active Directory domain authentication on `Workstation-Desk`.

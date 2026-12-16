# Active Directory Group Policy & Network Service Remediation

**Tools & Technologies:** `Windows Server 2012 R2` `Active Directory` `Group Policy (GPMC)` `Group Policy Preferences` `netsh` `PowerShell / CMD` `TCP/IP`

## Overview
Investigated and resolved a domain-wide network outage across a Windows Server environment (`daswebs.com`) caused by a misconfigured Group Policy Object (`W2K12GPO`) and an isolated database host. Traced the failure to Group Policy Preferences that actively stopped and disabled core Windows networking services (`Netman` and `netprofm`), remediated the GPO settings on the Domain Controller, and manually recovered the isolated `Database` server so it could reconnect and pull updated domain policies.

## Environment & Scope
* **Domain:** `daswebs.com`
* **Internal Subnets:**
  * Production Subnet: `172.16.10.0/24` (Gateway: `172.16.10.2`)
  * Development Subnet: `172.16.20.0/24` (Gateway: `172.16.20.2`)
  * Internal Subnet: `172.16.30.0/24` (Gateway: `172.16.30.2`)
* **Target Systems:**
  * `Domain-Controller` (`172.16.30.5`) — Windows Server 2012 R2 Domain Controller
  * `Database` (`172.16.20.4`) — Windows Server SQL host in the Development subnet

![Network Topology](images/01-network-topology.png)

---

## Investigation & Remediation Steps

### 1. Group Policy Audit & Root-Cause Analysis (`Domain-Controller`)
* Opened Group Policy Management (`gpmc.msc`) and inspected `W2K12GPO`, which was linked and enforced at the `daswebs.com` domain root.
* Audited `Computer Configuration > Policies > Windows Settings > Security Settings > System Services` and configured core dependencies (`DHCP Client`, `DNS Client`, `Network Connections`, `Network Location Awareness`, `Network List Service`, and `RPC`) to `Automatic` startup.
* Drilled into `Computer Configuration > Preferences > Control Panel Settings > Services` and identified the root cause: Group Policy Preferences were explicitly configured to `Stop Service` and `Disable` both `Netman` (Network Connections) and `netprofm` (Network List Service) across domain machines.

![GPMC W2K12GPO Scope](images/02-gpmc-w2k12gpo-scope.png)

![Disabled Services in Group Policy Preferences](images/03-gpo-preferences-disabled-services.png)

### 2. Group Policy Preferences Remediation (`Domain-Controller`)
* Updated both `Netman` and `netprofm` inside Group Policy Preferences to `Automatic` startup with the service action set to `Start service`.
* Forced an immediate policy refresh (`gpupdate /force`) and verified via `services.msc` that `Network Connections` and `Network List Service` were running locally on the Domain Controller.

![Netman Properties Set to Automatic](images/04-gpo-netman-automatic-fix.png)

### 3. Isolated Host Recovery & Subnet Correction (`Database`)
* **Symptom:** Checking `ipconfig /all` on `Database` revealed it was assigned an invalid out-of-subnet IP (`172.16.42.4`) and gateway (`172.16.43.2`) instead of `172.16.20.4` (`172.16.20.0/24`). Because it could not reach the Domain Controller, it had not received the fixed GPO, leaving `ncpa.cpl` completely blank (`"This folder is empty"`).
* **Fix:**
  * Opened `services.msc` locally on `Database`, switched `Network Connections` (`Netman`) from `Disabled` to `Automatic`, and started the service so `Ethernet0` reappeared.
  * Reconfigured the static IP and gateway via Command Prompt (`netsh interface ip set address name="Ethernet0" static 172.16.20.4 255.255.255.0 172.16.20.2`).
  * Ran `gpupdate /force` to pull the updated `W2K12GPO` policies from `Domain-Controller`.

![Empty Network Connections Folder on Database](images/05-database-empty-ncpa.png)

![Fixing Static IP via netsh and Forcing GPO Update](images/06-database-netsh-ip-fix.png)

---

## Verification & Outcome
* Verified cross-subnet Layer 3 connectivity from `Database` (`172.16.20.4`) to both `Domain-Controller` (`172.16.30.5`) and `Prod-Web` (`172.16.10.7`) via ICMP `ping`.
* Confirmed all domain hosts successfully applied the updated `W2K12GPO` baseline without disabling network management services.

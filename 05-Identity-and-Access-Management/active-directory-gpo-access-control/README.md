# Active Directory OU Segmentation & Group Policy Access Controls

**Tools & Technologies:** `Windows Server (AD DS)` `Group Policy Management (GPMC)` `RSOP / GPResult` `Microsoft Management Console (MMC)` `PowerShell`

## Overview
For this lab, I organized Active Directory objects and enforced both domain-wide and local Group Policy controls across a Windows domain (`hexelo.com`). I set up a dedicated Organizational Unit (`Win11Clients`) to keep workstation and user policies separate, configured a domain Account Lockout Policy to slow down brute-force login attempts, and locked down local Group Policy settings on `ADMIN1` so standard users cannot open Control Panel or Registry Editor.

## Environment & Scope
* **Network Segment / Platform:** Windows Server Domain (`hexelo.com`)
* **Target Systems:**
  * `DC01` (`https://hexelo.com`) — Primary Domain Controller managing AD DS, OUs, and domain GPOs
  * `ADMIN1` (`OU=Win11Clients,DC=hexelo,DC=com`) — Domain-joined Windows 11 workstation used for testing policies
  * **Test Accounts:** `Adam Barr` (`AdamB` - domain user), `Student2` (non-admin local user), `student` (local administrator)

![01 - Environment Overview](images/01-environment-overview.png)

---

## Security Controls

### 1. Creating the `Win11Clients` OU & Domain Lockout Policy (`DC01`)
* Created a new `Win11Clients` Organizational Unit in Active Directory Users and Computers with accidental deletion protection turned on, then moved `Adam Barr`, `Alice Carter`, and `ADMIN1` into the container.
* Linked a new GPO (`LabPolicy`) directly to `Win11Clients` in Group Policy Management, setting the domain **Account lockout threshold** to `3` invalid logon attempts (`10`-minute lockout duration) and pushing a User Configuration folder preference (`C:\BlueTest`).

![02 - Account Lockout Policy Configuration](images/02-account-lockout-policy.png)

### 2. Restricting Control Panel & Registry Access for Non-Admins (`ADMIN1`)
* **Finding / Objective:** Keep standard users on `ADMIN1` from changing system settings or editing the Windows Registry without locking out local administrators.
* **Action Taken:**
  * Opened `mmc.exe` and loaded the **Group Policy Object Editor** snap-in specifically for `Local Computer\Non-Administrators`.
  * Enabled **Prohibit access to Control Panel and PC settings** and **Prevent access to registry editing tools** (`regedit.exe`), then saved the console as `non-admin policy.msc`.

![03 - Non-Admin Local GPO Restrictions](images/03-non-admin-local-gpo.png)

### 3. Configuring Domain Logon/Logoff Scripts (`DC01` / `ADMIN1`)
* **Finding / Objective:** Automate user session messages through Group Policy logon/logoff scripts and fix path issues so client machines can run them over the network.
* **Action Taken:**
  * Built `scriptlogon.cmd` and `scriptlogoff.cmd` inside a shared `\\DC01\scripts` folder and attached them under **User Configuration > Policies > Windows Settings > Scripts (Logon/Logoff)** in `LabPolicy`.
  * Switched the script paths from local `C:\scripts\` references to UNC network paths (`\\DC01\scripts\`) and enabled **Display instructions in logon scripts as they run** so they executed properly at sign-in.

![04 - GPO Logon Script Configuration](images/04-gpo-logon-scripts.png)

---

## Verification & Outcome
* Ran `gpupdate /force`, `gpresult /r`, and `rsop` on `ADMIN1`, confirming `LabPolicy` applied to `AdamB` and enforced both the 3-attempt account lockout rule and the `C:\BlueTest` folder creation.

![05 - RSOP Policy Verification](images/05-rsop-policy-verification.png)

* Verified least-privilege enforcement by signing into `Student2` (standard user), where both **Registry Editor** and **Control Panel** were blocked by administrator restrictions, while signing into `student` (local `Administrators` group) still allowed full system access.

![06 - Non-Admin Restriction Verification](images/06-non-admin-restriction-verification.png)

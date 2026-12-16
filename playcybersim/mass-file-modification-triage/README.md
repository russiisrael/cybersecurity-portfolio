# CyberSim: Mass File Modification on File Server

## Incident Overview
* **Platform:** PlayCyberSim (SOC Analyst Level 1)
* **Case Classification:** Endpoint / Storage Triage
* **Target Environment:** Lakeside Medical Group
* **Monitored Host:** `LAK-FS-02` (Enterprise File Server)
* **Assigned Severity:** False Alarm / Benign Positive
* **Core Objective:** Investigate a Tier 1 escalation reporting a massive surge in file write operations to determine if the activity indicates active ransomware execution or authorized system behavior.

![Platform](https://shields.io)
![SIEM](https://shields.io)
![Logs](https://shields.io)
![OS](https://shields.io)
![Skill](https://shields.io)

## Phase 1: Detection & Triage

### 1. Initial Escalation Analysis
A Tier 1 analyst escalated an alert highlighting thousands of rapid file modifications occurring on the file server `LAK-FS-02` within a highly condensed timeframe. The initial operational concern was a high-velocity ransomware variant manipulating a massive amount of files.

### 2. Telemetry and Evidence Gathering
To investigate the root cause, host-level telemetry streams (Sysmon logs and Window Security events) were queried via the SIEM platform.

**Sysmon Log: Initial Volume Write**

* **Log Source:** Host Sysmon Event Logs
* **Timestamp:** 2026-11-08 19:45:04
* **Monitored Asset:** 'LAK-FS-02'
* **Observed Indicator:**
  * `Image Path:` `C:\Program Files\VaultKeep\vkagent.exe`
  * `Target File Destination:` `E:\Backup\nightly\fs-full-0001.vkb`

**KQL Triage Query Executed:**
  ```kql
  search "LAK-FS-02"
  ```

### 3. Chronological Evidence & Forensic Artifacts
By running the broad asset lookup, the following telemetry events were aggregated and analyzed:

*   **Artifact 1: Active Maintenance Window (AuditLogs)**
    *   *Timestamp:* 2026-11-08 19:06:44
    *   *Host Identity:* `itsm` (IT Service Management Platform)
    *   *Details:* `Change=CHG-3107 Window=19:00-22:00`
    *   *Significance:* Validates an active, approved maintenance window on the network during the exact time the alerts started firing.
*   **Artifact 2: Service Account Authentication (WinSecurity Log)**
    *   *Timestamp:* 2026-11-08 19:41:44
    *   *Host Identity:* `LAK-FS-02` (File Server)
    *   *Details:* `TargetUserName=svc_backup LogonType=5` (Service Logon)
    *   *Significance:* Confirms a service account initiated the session via a non-interactive service logon, ruling out a rogue interactive user session.
*   **Artifact 3:  Process Initialization (Sysmon Log)**
    *   *Timestamp:* 2026-11-08 19:41:54
    *   *Host Identity:* `LAK-FS-02` (File Server)
    *   *Details:* `Image=C:\Program Files\VaultKeep\vkagent.exe`
    *   *Significance:* Pinpoints the binary starting the heavy write activity. Executable paths match standard installation paths for the enterprise backup engine.
*   **Artifact 4: Subsequent Volume Write (Sysmon Log)**
    *   *Timestamp:* 2026-11-08 20:03:24
    *   *Host Identity:* `LAK-FS-02` (File Server)
    *   *Details:* `TargetFilename=E:\Backup\nightly\fs-full-0002.vkb`
    *   *Significance:* Confirms sequential file creation (`fs-full-0001.vkb` then `fs-full-0002.vkb`) isolated to the backup partition. No existing user data was renamed or modified in place.

 ---

## Phase 2: Root Cause & Analysis

### 1. Findings and Takeaways
* **Ticketing Context:** Checking the `itsm` change management log for active maintenance windows (`CHG-3107`) at the start of triage rules out malicious intent immediately.
* **Process Lineage:** Checked the execution chain for `vkagent.exe`. No signs of process hollowing, masquerading, or weird command-line arguments. Spawning looked completely normal.
* **Storage Footprint:** The activity lacked the chaotic signature of ransomware. No user shares were touched; data writes were entirely sequential backup fragments (`.vkb`) localized to the `E:\Backup\` partition.

### 2. Analytical Conclusion
* **Disposition:** Benign Positive / False Alarm.
* **Summary:** High-volume disk I/O was confirmed as a legitimate, scheduled backup job running under the authorized `svc_backup` service account context. No active network or host compromise was detected. No MITRE ATT&CK mappings apply.

---

## Phase 3: Mitigation & Tuning Recommendations

### 1. Action Taken
Confirmed no user accounts were impacted or compromised. Closed out the alert in the queue as a false alarm / benign positive. Bypassed host isolation protocols to avoid breaking the active backup schedule or causing server downtime.

### 2. Proposed SIEM Tuning
Bulk write operations from backup software frequently trip ransomware rules. To cut down on future false alarms and alert fatigue, I recommend adding an exclusion clause to the Mass File Modification rule threshold with these exact parameters:
* **Target Process:** `C:\Program Files\VaultKeep\vkagent.exe`
* **Service Account:** `svc_backup`
* **Scope:** Host `LAK-FS-02` during the scheduled 19:00-22:00 change window (`CHG-3107`).

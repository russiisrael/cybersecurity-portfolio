# CyberSim: Mass File Modification on File Server

## Incident Overview
* **Platform:** PlayCyberSim (SOC Analyst Level 1)
* **Case Classification:** Endpoint / Storage Triage
* **Target Environment:** Lakeside Medical Group
* **Monitored Host:** `LAK-FS-02` (Enterprise File Server)
* **Assigned Severity:** False Alarm / Benign Positive
* **Core Objective:** Investigate an automated Tier 1 escalation reporting a massive surge in file write operations to determine if the activity indicates active ransomware execution or authorized system behavior.

## Phase 1: Detection & Triage

### 1. Initial Escalation Analysis
A Tier 1 analyst escalated an alert highlighting thousands of rapid file modifications occurring on the file server `LAK-FS-02` within a highly condensed timeframe. The initial operational concern was a high-velocity ransomware variant manipulating a massive amount of files.

### 2. Telemetry and Evidence Gathering
To investigate the root cause, host-level telemetry streams (Sysmon logs and Window Security events) were queried via the SIEM platform.

* **Log Source:** Host Sysmon Event Logs
* **Timestamp:** 2026-11-08 19:45:04
* **Monitored Asset:** 'LAK-FS-02'
* **Observed Indicator:**
  * `Image Path:` `C:\Program Files\VaultKeep\vkagent.exe`
  * `Target File Destination:` `E:\Backup\nightly\fs-full-0001.vkb`

**KQL Triage Query Executed:***
  ```kql
  search "LAK-FS-02"
  ```

 ---

 ## Phase 2: Root Cause & Incident Scoping

 ### 1. Investigate Methodology
 

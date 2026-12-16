# Splunk Entra ID Sign-In Log Analysis: Legacy Authentication MFA Bypass

**Tools & Technologies:** `Splunk Enterprise` `SPL (Search Processing Language)` `Microsoft Entra ID (Azure AD)` `SignInLogs (JSON)` `Conditional Access` `PowerShell`

## Overview
Ingested and analyzed exported Microsoft Entra ID sign-in logs (`SignInLogs.json`) in **Splunk Enterprise** to investigate an anomalous foreign sign-in alert for a user account (`valeria.chavez@trilliumdynamics.net`) at Trillium Dynamics with Multi-Factor Authentication (MFA) enabled. After ingesting the raw JSON export and structuring the nested `value{}` records into a readable Splunk table using `spath`, `mvexpand`, and `table`, I reconstructed the user's normal US-based login baseline, identified a failed login followed by a successful sign-in from Brazil (`91.132.155.110`), and confirmed that the attacker bypassed MFA using a legacy client protocol (`Other clients`) against Exchange Online.

## Environment & Scope
* **Case ID:** `RH-2026-5569-LASS` | `Red Herrings`
* **SIEM Platform:** Splunk Enterprise (Local Ingestion & SPL Analysis)
* **Tenant / Target Account:** Trillium Dynamics (`valeria.chavez@trilliumdynamics.net`)
* **Evidence File:** `cloud/azure/SignInLogs.json` (`5.9 KB`, 12 sign-in records)
* **SHA-256 Hash:** `34bd9d5589d2933ba9000928603cde55618fd2e1bf15df7d547e34f33c5bd07c`

![Evidence Hash Verification](images/01-evidence-hash-verification.png)

---

## Splunk Investigation & Log Analysis Steps

### 1. Evidence Integrity & JSON Log Parsing in Splunk
* Verified the `SHA-256` hash of `SignInLogs.json` via PowerShell (`Get-FileHash`) before uploading the file into Splunk Enterprise.
* Because Entra ID exports bundle all sign-in events inside a single top-level `value[]` JSON array, Splunk initially indexed the file as one combined block rather than individual rows.
* Researched and built an SPL pipeline using `spath path=value{} output=signin` and `mvexpand signin` to split each sign-in record into its own event, followed by a second `spath input=signin` to extract nested JSON properties (`location.countryOrRegion`, `status.errorCode`, `riskLevelDuringSignIn`) and `table` to display the exact columns chronologically:

```spl
source="SignInLogs.json"
| spath path=value{} output=signin
| mvexpand signin
| spath input=signin
| table createdDateTime, userPrincipalName, ipAddress, location.countryOrRegion, clientAppUsed, appDisplayName, status.errorCode, riskLevelDuringSignIn
| sort createdDateTime
```

### 2. User Baseline Reconstruction
* Filtered the formatted table by `userPrincipalName` (`valeria.chavez@trilliumdynamics.net`) and established a normal baseline of **10 legitimate sign-ins** originating exclusively from the United States (`US`) via `Browser` and `Microsoft Teams` between `2025-06-02` and `2025-06-06` (`status.errorCode: 0`, `riskLevelDuringSignIn: none`).

![User Baseline Sign-In Activity](images/02-user-baseline-activity.png)

### 3. Foreign Brute-Force Attempt & Successful Compromise (`91.132.155.110`)
* **Initial Failed Attempt:** Isolated an anomalous login attempt from IP `91.132.155.110` (`BR` — Brazil) on `2025-06-04T10:04:49Z` targeting `Office 365 Exchange Online`. The login failed with Entra ID error code **`50126`** (invalid username or password) and was flagged as `medium` sign-in risk.
* **Successful Compromise:** Roughly 15 minutes later (`2025-06-04T10:19:29Z`), a second login attempt from the same Brazilian IP succeeded (`status.errorCode: 0`).

![Failed Foreign Sign-In Attempt Error 50126](images/03-failed-foreign-attempt-50126.png)

### 4. MFA Bypass Mechanism & Entra Risk Telemetry
* Inspected `clientAppUsed` in the Splunk results table and confirmed the successful foreign session authenticated via **`Other clients`**—representing legacy authentication protocols (such as IMAP, POP3, or SMTP) that rely on basic username/password credentials and cannot process modern interactive MFA prompts.
* Confirmed Microsoft Entra Identity Protection stamped the successful session with **`riskLevelDuringSignIn: high`**, while the user resumed normal `US` browser activity through `2025-06-06T21:37:46Z`.

![Legacy Client App MFA Bypass](images/04-legacy-auth-mfa-bypass.png)

![Entra High Risk Sign-In Assessment](images/05-entra-high-risk-assessment.png)

---

## Detection Query & Remediation Steps

### Splunk SPL Alert Rule
To automatically surface successful legacy authentication sign-ins across ingested Entra ID logs, the baseline parsing query can be narrowed into an alert rule filtering for successful logins (`status.errorCode=0`) using non-modern client applications:

```spl
source="SignInLogs.json"
| spath path=value{} output=signin
| mvexpand signin
| spath input=signin
| where 'status.errorCode'=0 AND clientAppUsed="Other clients"
| table createdDateTime, userPrincipalName, ipAddress, location.countryOrRegion, clientAppUsed, appDisplayName, status.errorCode, riskLevelDuringSignIn
| sort createdDateTime
```

### Recommended Containment & Hardening
* **Immediate Containment:** Revoke all active refresh tokens for `valeria.chavez@trilliumdynamics.net`, reset the account password, and audit Exchange Online mailbox rules/forwarding settings for unauthorized persistence.
* **Preventive Control:** Enforce a **Microsoft Entra Conditional Access policy** blocking legacy authentication (`Other clients` and `Exchange ActiveSync`) tenant-wide so attackers cannot circumvent MFA with compromised credentials.

## References
* [Microsoft Learn — Microsoft Entra Authentication and Authorization Error Codes (https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes)]
* [Microsoft Learn - Conditional Access: Conditions (https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-conditions)]

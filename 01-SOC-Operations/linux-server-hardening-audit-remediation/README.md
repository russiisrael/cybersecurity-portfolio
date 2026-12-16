# Linux Server Hardening & Audit Remediation

**Tools & Technologies:** `Linux` `Lynis` `PAM` `Fail2ban` `Process Accounting (acct)` `Apache` `mod_security` `mod_evasive` `mod_qos`

## Overview
After reviewing `Lynis` security audit logs (`audit.log`) on two Linux servers (`Fileshare` and `Prod-Joomla`), I worked through the flagged vulnerabilities to tighten system defenses. The remediation focused on four main areas: strengthening password policies, turning on process accounting for better log visibility, setting up automated brute-force blocking, and adding web application protections to the public-facing Apache server.

## Environment & Scope
* **Network Segment:** Internal LAN (`172.16.10.0/24` – `172.16.30.0/24`)
* **Target Systems:**
  * `Fileshare` (`172.16.30.100`) — Internal Linux file server
  * `Prod-Joomla` (`172.16.30.100`) — Production Linux web server running Joomla on Apache

![Network Topology](images/01-network-topology.png)

---

## Security Controls Implemented

### 1. Baseline Audit Assessment (`Fileshare`)
* Checked the `Lynis` output in `/home/playerone/audit.log` to identify the most critical gaps in authentication, system logging, and network exposure before making changes.

![Fileshare Lynis Audit Findings](images/02-fileshare-lynis-audit.png)

### 2. Password Policies & PAM Configuration (`Fileshare` & `Prod-Joomla`)
* **Audit Finding:** Both servers were running with default password aging and weak complexity rules, leaving user accounts open to credential guessing (`AUTH-9262`, `AUTH-9286`).
* **Remediation:**
  * Edited `/etc/login.defs` to set `PASS_MIN_DAYS` to `3` so users cannot immediately cycle back to old passwords, while keeping password expiration policies in place.
  * Installed `libpam-pwquality` and updated `/etc/pam.d/common-password` to require a minimum length of 10 characters (`minlen=10`).

![Password Aging Configuration in login.defs](images/03-login-defs-password-aging.png)

![PAM Password Complexity Configuration](images/04-pam-common-password.png)

### 3. System Logging & Process Accounting (`Fileshare`)
* **Audit Finding:** Process accounting was turned off, which meant user command history and resource activity weren't being logged for future audits or incident reviews (`ACCT-9622`).
* **Remediation:**
  * Installed the `acct` package and enabled process accounting with `sudo accton on` to begin tracking executed commands across the system.

![Process Accounting Installation and Activation](images/05-process-accounting-acct.png)

### 4. Automated Brute-Force Protection (`Fileshare` & `Prod-Joomla`)
* **Audit Finding:** Neither host had an active service monitoring logs for repeated failed logins (`DEB-0880`).
* **Remediation:**
  * Installed `fail2ban` and enabled the service (`sudo systemctl enable fail2ban --now`) to automatically block IP addresses after multiple failed authentication attempts.

![Fail2ban Installation and Service Activation](images/06-fail2ban-setup.png)

### 5. Apache Web Server & DoS Hardening (`Prod-Joomla`)
* **Audit Finding:** The Apache web server lacked extra defensive modules to handle HTTP floods, Slowloris-style connection exhaustion, and common web exploits (`HTTP-6640`, `HTTP-6641`, `HTTP-6643`).
* **Remediation:**
  * Installed `libapache2-mod-evasive` (to help block DoS and brute-force traffic), `libapache2-mod-qos` (to manage connection limits), and `libapache2-mod-security2` (to act as a Web Application Firewall).
  * Restarted Apache (`sudo systemctl restart apache2`) so the new security modules took effect immediately.

![Prod-Joomla Apache Audit Findings](images/07-joomla-lynis-apache-hardening.png)

---

## Verification & Outcome
* Checked `audit.log` on both `Fileshare` and `Prod-Joomla` afterward to verify that the targeted `Lynis` control IDs were resolved.
* Confirmed via `systemctl` that `fail2ban` and `apache2` were running properly without disrupting access to the web app or file shares.

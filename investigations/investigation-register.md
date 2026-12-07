# Investigation Register: Triton Health Services

> Investigations are documented using the [SOC Alert Triage and Investigation Methodology](../docs/02-alert-triage-and-investigation-methodology.md). Each entry records the affected asset, detection, telemetry, investigation, findings, response, outcome and relevant MITRE ATT&CK mapping.

## Summary

| ID | Investigation | Severity | Disposition | Assigned Analyst |
|---|---|---|---|---|
| I-02 | Successful logon following repeated failures | 🟠 High | True Positive | Tier 2 SOC Analyst |
| I-04 | RDP brute-force activity | 🟠 High | True Positive | Tier 1 SOC Analyst |
| I-05 | Mythic command-and-control activity | 🔴 Critical | True Positive | Tier 2 SOC Analyst |
| I-08 | EDR detection and automated response | 🟠 High | True Positive | Tier 2 SOC Analyst |
| I-09 | Network flow and packet analysis | 🟠 High | Inconclusive | Tier 2 SOC Analyst |
| I-10 | SIEM investigation of suspicious activity | 🟠 High| True Positive | Tier 2 SOC Analyst |
| I-12 | Firewall and network security monitoring | 🟡 Medium | Benign / No Intrusion | Tier 2 SOC Analyst |
| I-13 | Web proxy monitoring and investigation | 🟢 Low / Informational | Benign / Policy Block | Tier 2 SOC Analyst |
| I-17 | AI security monitoring and investigation | 🟡 Medium | True Positive (Simulated) | Tier 2 SOC Analyst |

## Investigation Details

### I-02 · Successful Logon Following Repeated Failures

| | |
|---|---|
| **Asset** | DC1 |
| **Detection** | Successful Administrator logons following repeated failures |
| **Telemetry** | Splunk Windows Security Events 4624, 4672 and 4634 |
| **Investigation** | Correlated three successful network logons from Kali using Logon IDs and timestamps. |
| **Findings** | Confirmed three NTLMv2 Administrator logons: 7 Nov (16:36:19), 10 Nov (10:12:29) and 10 Nov (22:57:17), each linked to privilege assignment and logoff events. |
| **Response** | Documented authentication evidence; no containment action confirmed. |
| **Outcome** | Confirmed three successful Administrator sessions from Kali; full compromise duration not established. |
| **MITRE ATT&CK Mapping** | T1078 – Valid Accounts. |

### I-04 · RDP Brute-Force Activity

| | |
|---|---|
| **Asset** | DC1 |
| **Detection** | Repeated failed network logons from Kali |
| **Telemetry** | Splunk Windows Security Event ID 4625 |
| **Investigation** | Analysed failed logons from Kali, identifying targeted accounts and activity timeframe. |
| **Findings** | Identified 62 failed logons: 60 targeting Administrator and 2 targeting root, between 7 Nov 2026, 16:35:38 to 10 Nov 2026, 22:57:15 |
| **Response** | Documented authentication evidence; no containment action confirmed. |
| **Outcome** | Confirmed repeated failed authentication attempts against DC1; successful access is documented separately in I-02. |
| **MITRE ATT&CK Mapping** | T1110 – Brute Force. |

### I-05 · Mythic Command-and-Control Activity

| | |
|---|---|
| **Asset** | DC1 (192.168.56.110), Mythic C2 (192.168.56.111) |
| **Detection** | Suspicious Apollo payload execution and outbound C2 communications |
| **Telemetry** | Splunk Sysmon Events 1 and 3; Windows Security Event ID 4688 |
| **Investigation** | Correlated Apollo process execution with outbound network connections to the known Mythic server. |
| **Findings** | Confirmed Apollo execution via PowerShell on 8 Nov 2026 at 21:18:38, followed by three TCP connections to Mythic over port 80 (21:18:40, 21:59:56 and 22:02:43). |
| **Response** | Documented C2 activity and simulated exfiltration evidence; no containment action confirmed. |
| **Outcome** | Confirmed Mythic C2 activity and simulated retrieval of a 167-byte `passwords.txt` artifact (10 Nov 2026, Task T-3). |
| **MITRE ATT&CK Mapping** | T1071.001 – Web Protocols; T1041 – Exfiltration Over C2 Channel. |

### I-08 · EDR detection and automated response

| | |
|---|---|
| **Asset** | DC1 |
| **Detection** | Credential-access activity |
| **Telemetry** | Endpoint process and detection events |
| **Investigation** | Validated the detection using process path, command-line and file-hash evidence. |
| **Findings** | Confirmed LaZagne execution on DC1. |
| **Response** | Forwarded alerts through Slack and email, obtained analyst approval and automated endpoint isolation following approval from LimaCharlie. |
| **Outcome** | Confirmed successful isolation (HTTP 200), verified `Isolation status: true`, validated network containment, and confirmed network connectivity restoration after rejoining DC1. |
| **MITRE ATT&CK Mapping** | T1003 – OS Credential Dumping. |
| **Source Project** | [EDR-SOAR Integration](https://github.com/Ohdele/EDR-SOAR-Integration) |

### I-09 · Network Flow and Packet Analysis

| | |
|---|---|
| **Asset** | DC1 |
| **Detection** | Suspected internal-to-internal port-scanning activity investigated through Wireshark |
| **Telemetry** | Wireshark PCAP, TCP/HTTP traffic and network conversations |
| **Investigation** | Analysed traffic captured on 11 Nov 2026, 01:00–09:47 WCAST (UTC+1), examining `RDP` activity, `TCP` connections, `HTTP` communications and network conversations. |
| **Findings** | Identified `249 RDP packets` from Kali to DC1 and 596 HTTP POST `/data` requests from DC1 to Mythic C2 at 10–12-second intervals. Confirmed `TCP handshakes` to Mythic on port 80 at 01:26:21, 02:02:19 and 03:09:27. `DC1–Mythic` exchanged approximately 6 MB; DC1–Splunk exchanged approximately 33 MB. Port scanning was not established. |
| **Response** | Recommended endpoint and authentication-log correlation and investigation of suspicious internal communications. |
| **Outcome** | Confirmed suspicious `RDP` and `HTTP` C2 network activity; successful RDP authentication and endpoint execution required separate SIEM validation. |
| **MITRE ATT&CK Mapping** | T1071.001 – Web Protocols; T1021.001 – Remote Desktop Protocol. |
| **Source Project** | [Network Flow Analysis](https://github.com/Ohdele/Network-Flow-Analysis) |

### I-10 · SIEM Investigation

| | |
|---|---|
| **Asset** | DC1 |
| **Detection** | RDP brute-force and Mythic Apollo C2 activity |
| **Telemetry** | Splunk Windows Security, Sysmon and System Events |
| **Investigation** | Correlated authentication, process execution and network events to reconstruct attack activity. |
| **Findings** | Confirmed 62 failed logons (7–10 Nov); three successful Administrator logons (7 Nov 16:36:19; 10 Nov 10:12:29 and 22:57:17); `Apollo execution` (8 Nov 21:18:38); discovery commands (`whoami` at 21:48:45 and `ipconfig` at 21:49:33); C2 connections to Mythic (8 Nov 21:18:40, 21:59:56 and 22:02:43); simulated exfiltration of `passwords.txt` (10 Nov 23:52:28; Mythic artifact: 167 bytes). |
| **Response** | Documented investigation evidence; no containment action confirmed. |
| **Outcome** | Confirmed successful Administrator access, Apollo execution, C2 activity and simulated file exfiltration; no suspicious persistence or lateral movement confirmed. |
| **MITRE ATT&CK Mapping** | T1110.001 – Password Guessing; T1078 – Valid Accounts; T1059.001 – PowerShell; T1071.001 – Web Protocols; T1041 – Exfiltration Over C2 Channel. |
| **Source Project** | [SIEM Investigation](https://github.com/Ohdele/SIEM-Investigation) |

### I-11 · Authentication Investigation

| | |
|---|---|
| **Asset** | DC1, WS01 and DeleDFIR.local |
| **Detection** | Weak password controls, exposed account credentials, Kerberos service-account exposure and unusual remote execution activity. |
| **Telemetry** | Active Directory account attributes and policies, Windows authentication events, SMB, Kerberos and endpoint security events. |
| **Investigation** | Examined password policy enforcement, traced credential exposure, assessed account privileges and reviewed authentication and remote execution activity. |
| **Findings** | Enumerated 56 users, 64 groups and 2 computers; confirmed exposed AD credentials, a crackable Kerberos service-account password and SYSTEM-level access on WS01. |
| **Response** | Reset the exposed user password, cleared the AD description and documented service-account security and least-privilege improvements. |
| **Outcome** | Verified removal of the exposed credential and demonstrated the security impact of domain credential weaknesses. |
| **MITRE ATT&CK Mapping** | `T1078.002` – Domain Accounts; `T1110.002` – Password Cracking; `T1552` – Unsecured Credentials; `T1558.003` – Kerberoasting; `T1021.002` – SMB/Windows Admin Shares. |
| **Source Project** | [Active Directory Homelab](https://github.com/Ohdele/Active-Directory-Homelab) |

### I-12 · Firewall and Network Security Monitoring

| | |
|---|---|
| **Asset** | pfSense, Kali, Metasploitable2 and SPLUNK-SRV. |
| **Detection** | Blocked traffic and network-scan activity. |
| **Telemetry** | Firewall filterlog, system logs, alert logs and EVE TLS events. |
| **Investigation** | Reviewed firewall activity, corrected ICMP logging, validated scan detection/blocking and checked authentication correlation. |
| **Findings** | 87 blocked inbound events were benign broadcasts; 22,710 rules loaded (9 failed); no intrusion identified. |
| **Response** | Applied filtering, threat blocking and centralized security logging. |
| **Outcome** | Verified firewall logging, detection/blocking and event ingestion |
| **MITRE ATT&CK Mapping** | `T1046` – Network Service Discovery |
| **Source Project** | [Firewall Monitoring Analysis](https://github.com/Ohdele/firewall-monitoring-analysis) |


### I-13 · Web Proxy Monitoring and Investigation

| | |
|---|---|
| **Asset** | SQUID-SRV, SPLUNK-SRV, Kali and WS01 |
| **Detection** | Denied HTTPS CONNECT request |
| **Telemetry** | Squid access logs forwarded to Splunk |
| **Investigation** | Analysed proxy requests, client activity, destination URLs, HTTP methods, response statuses and User-Agent data. |
| **Findings** | Confirmed a denied Kali HTTPS CONNECT request to `example.com:8443` (`TCP_DENIED/403`); verified Kali and WS01 proxy activity and User-Agent logging in Splunk. |
| **Response** | Documented the denied request and verified proxy access controls and centralized logging. |
| **Outcome** | Confirmed proxy log ingestion and search-time field extraction in Splunk. |
| **MITRE ATT&CK Mapping** | Not assigned; no malicious activity established. |
| **Source Project** | [Proxy Monitoring Investigation](https://github.com/Ohdele/Proxy-Monitoring-Investigation) |

### I-17 · AI Security Monitoring & Investigation

| **Asset** | Ubuntu Server, Gemini application and Splunk-SRV |
|---|---|
| **Detection** | Prompt injection, unauthorized access, policy violations and unusual tool activity |
| **Telemetry** | AI application audit logs forwarded to Splunk via rsyslog |
| **Investigation** | Reviewed detected events, access attempts, prompt decisions and tool execution sequences. |
| **Findings** | Confirmed blocked prompts, denied unauthorized access, flagged prompts that were processed, and test-generated anomalous tool results. |
| **Response** | Updated password-pattern policy from flagged to blocked; verified enforcement locally and in Splunk. |
| **Outcome** | Verified AI security policy enforcement, audit logging, telemetry forwarding and manual Splunk detection. |
| **MITRE ATLAS Mapping** | AML.T0051, AML.T0053 |
| **Source Project** | [AI Security Monitoring & Investigation](https://github.com/Ohdele/AI-Security-Monitoring-Investigation) |
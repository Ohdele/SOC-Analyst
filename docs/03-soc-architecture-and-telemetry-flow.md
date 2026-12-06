# 03 · SOC Architecture & Telemetry Flow

Understanding **where security events originate, how telemetry moves and where it is analysed** is the foundation of the SOC. Every investigation connects to a point in this architecture.

```mermaid
flowchart TD
    KALI["Kali Linux (Testing)"] --> LAB["SplunkSOC.local Lab<br/>(DC1/WS01, Metasploitable2, pfSense/Suricata, Squid, AI App)"]
    LAB --> SPLUNK["Splunk Enterprise (SIEM)"]
    LAB --> LIMA["LimaCharlie EDR"]
    SPLUNK --> AUTO["n8n + Enrichment<br/>(AbuseIPDB & Gemini)"]
    SPLUNK --> TINES["Tines SOAR"]
    LIMA --> TINES
    TINES --> RESP["Slack/Email Alerts &<br/>LimaCharlie Endpoint Isolation"]
    AD["Separate Lab: DeleDFIR.local AD<br/>(Excluded from SplunkSOC.local)"]
```

### Architecture Overview

This diagram depicts a hybrid SOC environment built around a local VirtualBox host, integrating virtual machines, Dockerized applications and external SaaS platforms.

Core components include Windows domain infrastructure, Windows & Kali endpoints, pfSense with Suricata, Squid Proxy, Splunk SIEM, Metasploitable2 and an AI Security application. Telemetry is centralised in Splunk, while LimaCharlie and Tines provide EDR–SOAR integration for detection and response.

A separate `DeleDFIR.local` Active Directory lab supports authentication, identity and credential-security investigations and is excluded from the primary `SplunkSOC.local` architecture.

---

### Telemetry Sources and Collection

| Source | Telemetry Collected | Destination |
|---|---|---|
| Windows endpoints (DC1 / WS01) | Authentication, security and Sysmon events | Splunk / LimaCharlie |
| pfSense and Suricata | Firewall traffic and intrusion detection events | Splunk |
| Squid Proxy | HTTP/HTTPS requests, access decisions and User-Agent data | Splunk |
| AI Security Application | Prompt-policy decisions, tool activity and application audit events | Splunk |
| Network Packet Captures | Protocols, network conversations, TCP/UDP connections, connection timelines and suspicious communications | Wireshark |
| Metasploitable2 | Controlled target activity during security testing | Network monitoring |

### Analysis, Enrichment and Response

| Component | Function |
|---|---|
| Splunk Enterprise | Centralised telemetry collection, correlation and investigation |
| n8n | Splunk alert automation and AI-assisted analysis |
| AbuseIPDB | IP indicator enrichment |
| Gemini | AI-assisted alert analysis and AI application functionality |
| LimaCharlie | Endpoint detection, telemetry and isolation |
| Tines | Analyst-approved response orchestration |
| Slack and Email | Alert and response notifications |

### Trust and Telemetry Boundaries

1. **Testing systems → Lab infrastructure:** Controlled traffic from Kali to network, endpoint and application targets.
2. **Lab systems → Splunk:** Security telemetry forwarded to centralised SIEM monitoring and investigation.
3. **Endpoints → Cloud EDR:** DC1 telemetry transmitted to LimaCharlie for detection and response.
4. **SOC platforms → External services:** Splunk and n8n exchange enrichment data with AbuseIPDB and Gemini; Tines delivers notifications through Slack and email.
5. **Supporting AD lab:** `DeleDFIR.local` is a separate environment used for identity and credential-security investigations, outside the primary `SplunkSOC.local` architecture.

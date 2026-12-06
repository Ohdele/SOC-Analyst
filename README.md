# 🛡️ SOC Analyst Operations: Triton Health Services

> **Portfolio project.** Triton Health Services is a fictional organization created for this project. All systems, users, security events and findings are illustrative.

## Overview

An end-to-end Security Operations Center (SOC) implementation for **Triton Health Services**, a Swiss healthcare SaaS company of 80 employees whose patient scheduling platform stores sensitive patient health data.

Under the Swiss Federal Act on Data Protection (FADP), organizations processing sensitive patient health data must maintain appropriate technical measures to safeguard confidentiality and integrity. This project delivers those operational controls end to end: it centralizes telemetry, investigates alerts across endpoints, networks, and AI usage, detects active intrusions, and executes analyst-approved containment and recovery.

**Why I built this:** SOC monitoring, alert triage, threat investigation and incident response appear repeatedly in SOC Analyst job descriptions I reviewed; I wanted to demonstrate these capabilities through hands-on implementation, not just describe them. See [how this project maps to real job requirements](docs/06-soc-job-requirements-map.md).

## Key Findings

| Severity | Count | Headline |
|---|---:|---|
| 🔴 Critical | 1 | Mythic command-and-control activity and confirmed credential exfiltration from DC1 |
| 🟠 High | 6 | Suspicious RDP connections, failed logon bursts, HTTP C2 beaconing, post-exploitation discovery, Kerberoasting exposure, LaZagne credential harvesting |
| 🟡 Medium | 5 | Unauthorized file modifications, suspicious account activity, denied proxy request and blocked NetBIOS broadcast traffic, and AI security policy violations |
| 🟢 Low | Not established | No low-severity findings formally documented |

**Top priority:** Contain active Mythic C2 and credential/file exfiltration on DC1 immediately, then harden privileged authentication and endpoint detection.

## Architecture

```mermaid
flowchart TD
    A[Windows Endpoints] --> B[Security Telemetry]
    C[Linux Servers] --> B
    D[Active Directory] --> B
    E[pfSense Firewall] --> B
    Q[Squid Proxy] --> B
    R[AI Security Monitoring] --> B
    B --> F[SIEM Platforms]
    B --> G[EDR Platform]
    F --> H[Alert Detection]
    G --> H
    H --> I[Investigation and Triage]
    I --> J[Threat Intelligence Enrichment]
    J --> K[SOAR Orchestration]
    K --> L[Analyst Approval]
    L --> M[Incident Response]
    M --> N[Containment and Verification]
    N --> O[Recovery]
    I --> P[Investigation Documentation]
    M --> P
```

## Project Structure

| File | What it shows |
|---|---|
| [01 SOC Environment and Scope](docs/01-soc-environment-and-scope.md) | Organization context, lab environment, systems and monitoring scope |
| [02 Alert Triage and Investigation Methodology](docs/02-alert-triage-and-investigation-methodology.md) | How alerts are reviewed, prioritized, investigated and documented |
| [03 SOC Architecture and Telemetry Flow](docs/03-soc-architecture-and-telemetry-flow.md) | Monitoring architecture, log sources and telemetry flow |
| [04 Incident Response and Remediation](docs/04-incident-response-and-remediation.md) | Investigation, containment, remediation and verification activities |
| [05 SOC Executive Summary](docs/05-soc-executive-summary.md) | Key findings, operational outcomes and areas requiring attention |
| [06 SOC Job Requirements Map](docs/06-soc-job-requirements-map.md) | How project evidence maps to real SOC Analyst job requirements |
| [Investigation Register](investigations/investigation-register.md) | Documented investigations, findings, evidence and response actions |

## Frameworks and Methodologies

- **MITRE ATT&CK:** Mapping observed adversary behaviour to tactics and techniques.
- **Incident Response:** Investigation, containment, remediation and recovery activities.
- **Security Monitoring:** Centralized collection and analysis of Windows and Linux security telemetry.
- **Endpoint Detection and Response:** Monitoring endpoint activity, detecting credential-access behaviour and validating containment actions.
- **Threat Intelligence:** Enrichment and assessment of indicators of compromise.
- **Detection Engineering:** Developing, testing and refining detection rules.
- **Security Orchestration and Automation:** Coordinating alert notifications, analyst approval and automated endpoint isolation.
- **Network Security Monitoring:** Firewall traffic filtering, packet analysis and proxy log investigation of web requests, client activity and HTTP activity.

## What I Learned

- **SIEM investigation requires effective event correlation.** Centralising and correlating security telemetry helps identify suspicious patterns and establish incident timelines.
- **EDR investigation requires endpoint-level analysis.** Endpoint telemetry helps identify malicious processes, suspicious behaviour and support containment.
- **Network and packet analysis reveal communication patterns.** Network flows and packet captures help identify suspicious connections and investigate traffic.
- **Firewall and proxy monitoring provide layered network visibility.** Firewall rules enforce traffic controls, while proxy logs provide visibility into web requests and destinations.
- **Authentication and host data provide investigative context.** Logon events, privilege assignments and system activity help establish how suspicious activity affects an environment.
- **Documentation supports operational decisions.** Recording investigation findings, evidence and response actions makes incidents easier to review and communicate.

## What I'd Improve

- Expand detection coverage for additional attack techniques and suspicious behaviours.
- Integrate additional telemetry sources and improve event correlation.
- Develop further automated response workflows with appropriate analyst approval.
- Improve investigation documentation and evidence-handling procedures.
- Expand monitoring health checks, reporting and shift-handover documentation.

## Tools

Splunk · EDR · SOAR · Sysmon · pfSense · Suricata · Active Directory · PowerShell · MITRE ATT&CK · Wireshark · SPL · Linux · Python · Squid Proxy
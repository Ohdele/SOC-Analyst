# 02 · Alert Triage & Investigation Methodology

This methodology defines a consistent process for reviewing security alerts, investigating suspicious activity, determining appropriate response actions, and documenting verified outcomes across the SOC environment, guided by **MITRE ATT&CK** and **MITRE ATLAS**.

## Process

1. **Review & Own Alerts:** Review incoming SIEM/EDR alerts, acknowledge notifications received via email or Slack, and take ownership.
2. **Validate Detections:** Determine whether reported activity is suspicious, malicious or benign.
3. **Establish Scope:** Identify affected systems, accounts, AI agent activity, network activity and relevant indicators.
4. **Collect & Correlate Evidence:** Examine available telemetry, AI application audit logs, and supporting evidence to reconstruct events and establish what happened.
5. **Assess & Respond:** Evaluate severity and impact, then select appropriate actions such as monitoring, containment, remediation, recovery or escalation.
6. **Verify & Document:** Confirm response outcomes and classify findings as true positive, false positive or inconclusive; escalate where further investigation is required. Record evidence and decisions in the Investigation Register.

## Alert Classification

| Classification | Description | Expected Action |
|---|---|---|
| Informational | Activity requiring awareness but no immediate investigation | Record or monitor |
| Low | Suspicious activity with limited indicators of impact | Review and document |
| Medium | Credible suspicious activity requiring further investigation | Investigate and escalate where necessary |
| High | Strong indicators of compromise or significant security impact | Prioritise investigation and containment |
| Critical | Confirmed or suspected severe incident affecting critical systems or data | Immediate escalation and response |

## Investigation Evidence

| Evidence Source | Investigation Purpose |
|---|---|
| Windows Security Events and Linux Authentication Logs | User authentication, account activity and access attempts |
| Sysmon and EDR Telemetry | Process execution, endpoint activity and detection evidence |
| Firewall and IDS Logs | Network traffic, filtering decisions and intrusion detections |
| Web Proxy Logs | HTTP/HTTPS requests, access decisions and User-Agent activity |
| Wireshark / PCAP | Packet-level analysis, protocols and suspicious communications |
| Threat Intelligence | Indicator enrichment and threat assessment |
| SOAR and Automation Records | Alert enrichment, workflow execution and response actions |
| Response Verification | Endpoint isolation and network connectivity checks |
| AI Application Audit Logs | Prompt-policy decisions, tool activity and agent behaviour |

## Limitations

Investigation conclusions depend on available telemetry, detection coverage and supporting evidence. Classifications and response decisions must be based on verified findings rather than assumptions.
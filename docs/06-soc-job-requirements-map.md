# 06 · SOC Job Requirements Map

This project was built by reverse-engineering entry-level SOC Analyst job descriptions; this page maps recurring job requirements to the evidence demonstrated in this repository.

| Job requirement | Where it's demonstrated |
|---|---|
| "Understand system architecture, telemetry & data flows" | [SOC Architecture & Telemetry Flow](03-soc-architecture-and-telemetry-flow.md) with network segmentation and security boundaries |
| "Triage alerts and investigate suspicious activity" | [Alert Triage & Investigation Methodology](02-alert-triage-and-investigation-methodology.md) and [Investigation Register](../investigations/investigation-register.md) |
| “Correlate security events and identify indicators of compromise” | Investigate escalated alerts using [SIEM](../investigations/investigation-register.md#i-10--siem-investigation), [EDR](../investigations/investigation-register.md#i-08--edr-detection-and-automated-response), [Network Flow & Packet](../investigations/investigation-register.md#i-09--network-flow-and-packet-analysis), [Firewall](../investigations/investigation-register.md#i-12--firewall-and-network-security-monitoring), [Authentication](../investigations/investigation-register.md#i-11--authentication-investigation), [Proxy](../investigations/investigation-register.md#i-13--web-proxy-monitoring-and-investigation) and host data |
| "Perform incident containment and remediation" | [Incident Response & Remediation](04-incident-response-and-remediation.md) and [EDR](../investigations/investigation-register.md#i-08--edr-detection-and-automated-response) |
| "Document incidents and preserve investigation evidence" | [Investigation Register](../investigations/investigation-register.md) and [Screenshots](../Screenshots/) |
| "Automate security operations and response workflows" | [EDR](../investigations/investigation-register.md#i-08--edr-detection-and-automated-response) and Splunk, n8n and Tines implementation evidence |
| "Communicate security findings and operational impact to stakeholders" | [SOC Executive Summary](05-soc-executive-summary.md), written for leadership |
| "Monitor and investigate AI security threats and policy violations" | [AI Security Monitoring & Investigation](../investigations/investigation-register.md#i-17--ai-security-monitoring-investigation) |
| "Understand healthcare security requirements and regulatory context" | [SOC Environment & Scope](01-soc-environment-and-scope.md) |
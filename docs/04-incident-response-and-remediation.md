# 04 · Incident Response & Remediation

Documents containment, remediation, recovery and validation actions performed during SOC investigations.

## Containment

| Activity | Tool / Control | Verification |
|---|---|---|
| Endpoint isolation | Tines / LimaCharlie | Isolation status and HTTP 200 response |
| Malicious traffic blocking | pfSense / Suricata | Firewall and IDS logs |
| Unauthorised web requests | Squid Proxy | Denied request logs (403) |

## Remediation and Recovery

| Activity | Verification |
|---|---|
| Endpoint recovery after isolation | Connectivity checks and endpoint rejoin |
| AI application policy remediation | Updated policy and verified Splunk audit event |
| Firewall and IDS enforcement | Verified blocking events |

## Response Validation

- Confirm analyst approval for endpoint isolation.
- Verify containment and recovery outcomes.
- Retain supporting logs and investigation evidence.
- Document final disposition and outstanding risks.

## Tracking

Record response actions and supporting evidence in the [Investigation Register](../investigations/investigation-register.md).

Only document actions actually performed and verified.
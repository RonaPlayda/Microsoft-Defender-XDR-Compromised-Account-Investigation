# Microsoft Defender XDR – Compromised Account Investigation

## Project Overview

This project documents a hands-on cybersecurity investigation
conducted through the MYDFIR Forge SOC training environment.

The investigation involved a multi-host compromise affecting
privileged administrator accounts, a Windows workstation and
a domain controller.

## Investigation Objectives

- Investigate suspicious administrator authentication.
- Identify potential lateral movement.
- Analyze malicious service creation.
- Investigate RemoteExec and Mimikatz detections.
- Validate automated remediation and containment.
- Determine the scope and potential impact of the compromise.

## Tools and Technologies

- Microsoft Defender XDR
- Microsoft Defender for Endpoint
- Advanced Hunting
- Kusto Query Language (KQL)
- AbuseIPDB
- VirusTotal
- MITRE ATT&CK

## Key Findings

- 47 correlated security alerts.
- Two affected endpoints.
- Two privileged administrator identities.
- Successful RDP authentication to both endpoints
  within 40 seconds from the same external IP.
- Two external IP addresses with 100% AbuseIPDB
  confidence scores.
- Suspicious remote service installation.
- RemoteExec and Mimikatz detections.
- Automated malware remediation.

## Investigation Methodology

The investigation correlated endpoint, authentication,
registry, file and antivirus telemetry using the following
Advanced Hunting tables:

- DeviceLogonEvents
- DeviceProcessEvents
- DeviceFileEvents
- DeviceRegistryEvents
- DeviceEvents

## Incident Classification

| Category | Assessment |
|----------|------------|
| Classification | True Positive |
| Original Severity | High |
| Recommended Priority | Critical |
| Containment | Partially confirmed |
| Disposition | Tier 2 escalation recommended |

## Investigation Limitations

Successful credential theft, direct lateral movement
and complete containment could not be independently
confirmed from the available telemetry.

## Skills Demonstrated

- Security alert triage
- Incident investigation
- Threat hunting
- KQL development
- Authentication analysis
- Endpoint security analysis
- Threat intelligence enrichment
- Evidence correlation
- Incident documentation
- Escalation decision-making

## Investigation Report

[View Full Investigation Report](ID%201354%20Hands-on%20keyboard%20attack%20was%20launched%20from%20a%20compromised%20account%20%28attack%20disruption%29.pdf)

## Disclaimer

This investigation was conducted in an authorized MYDFIR
Forge cybersecurity training environment. All findings
are shared for educational and professional portfolio
purposes.

## Author

**Rona Playda**

CompTIA Security+ Certified | SOC Analyst | Blue Team

[LinkedIn](https://www.linkedin.com/in/rona-playda-705b5927b/)

[GitHub](https://github.com/RonaPlayda)

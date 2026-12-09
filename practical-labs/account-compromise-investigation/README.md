SOC Capstone 1 – Account Compromise Investigation

Objective

Investigate simulated brute-force and password-spraying activity using Splunk Search Processing Language (SPL).

Environment

- SIEM Platform: Splunk Cloud
- Application: Search & Reporting
- Dataset: day5_account_compromise.csv
- Data Type: Synthetic Windows Authentication Events

Investigation Tasks

1. Extract failed authentication events.
2. Identify failed login attempts by username and source IP.
3. Identify source IPs targeting multiple accounts.
4. Correlate failed and successful authentication events.
5. Identify accounts requiring further investigation.

Key Findings

- Total authentication events: 14
- Failed login events: 11
- Successful login events: 3
- Source IP 203.0.113.50 targeted four accounts.
- Admin and guest accounts recorded repeated failures followed by successful logins.

Tools and Skills

- Splunk Cloud
- SPL
- Windows Event IDs 4624 and 4625
- Authentication log analysis
- Brute-force and password-spraying pattern identification
- Incident documentation

MITRE ATT&CK

- T1110 – Brute Force
- T1110.003 – Password Spraying (potential mapping)

Disclaimer

This is a simulated SOC investigation using synthetic authentication data. No real account compromise was confirmed.

Project Files

- "investigation_queries.spl" – Tested SPL queries.
- "findings.md" – Investigation observations.
- "investigation_report.md" – Final incident report.
- "evidence/" – Query result screenshots.

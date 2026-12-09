SOC Incident Report – Phishing Email Investigation

Incident Details

- Incident ID: SOC-2026-006
- Incident Type: Suspected Phishing Email
- Severity: Medium – Preliminary Assessment
- Investigation Platform: Manual Email Analysis
- Dataset: Synthetic Training Email
- Status: Suspicious – Further Validation Required

1. Executive Summary

A suspicious email impersonating PayPal was investigated. The email used urgent account-suspension language and requested the recipient to verify their account through a suspicious URL.

Multiple phishing indicators were identified, including a lookalike sender domain, mismatched Reply-To address, and failed email authentication checks.

2. Evidence Collected

Indicator| Observed Value
From| security-alert@paypa1-example.test
Reply-To| support@unknown-mail.test
Return-Path| bounce@unknown-mail.test
Source IP| 198.51.100.45
URL| http://paypa1-login.example.test/verify
SPF| Fail
DKIM| Fail
DMARC| Fail

3. Investigation Findings

1. The sender domain uses "paypa1" instead of "paypal", indicating possible brand impersonation.
2. The Reply-To domain differs from the sender domain.
3. The email threatens account suspension within 24 hours.
4. The recipient is encouraged to click a suspicious verification link.
5. SPF, DKIM, and DMARC checks all failed in the sample header.

4. Risk Assessment

The email contains multiple indicators consistent with phishing.

Classification: Suspected Phishing

Confidence: Moderate, based on the synthetic evidence available.

A real malicious campaign or successful account compromise has not been established.

5. Recommended SOC Response

1. Quarantine the suspicious email.
2. Validate the sender, domain, IP, and URL using approved security tools.
3. Block confirmed malicious indicators through appropriate security controls.
4. Check whether the recipient clicked the URL or submitted credentials.
5. If interaction occurred, investigate the endpoint and account activity.
6. Document findings and escalate according to the incident response process.

6. MITRE ATT&CK Mapping

- T1566 – Phishing

This is a preliminary technique mapping based on the simulated email scenario.

7. Limitations

- The email and header are fictional training samples.
- No live malicious infrastructure was investigated.
- No actual email gateway, endpoint, or mailbox logs were accessed.
- No real-world compromise was confirmed.

8. Conclusion

The investigated email demonstrates multiple phishing indicators. The recommended response is to quarantine the email, validate its indicators, and investigate potential recipient interaction before confirming malicious activity.

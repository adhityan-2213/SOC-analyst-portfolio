Phishing Email Analysis and IOC Investigation

Objective

Investigate a simulated suspicious email, identify phishing indicators, extract Indicators of Compromise (IOCs), and recommend appropriate SOC response actions.

Environment

- Email sample: Synthetic training email
- Analysis: Manual email and header inspection
- Investigation type: Phishing triage and IOC extraction

Key Findings

- Sender domain: "paypa1-example.test"
- Reply-To domain: "unknown-mail.test"
- Source IP: "198.51.100.45"
- Suspicious URL: "http://paypa1-login.example.test/verify"
- SPF: Fail
- DKIM: Fail
- DMARC: Fail

Phishing Indicators

1. Lookalike spelling impersonating PayPal.
2. Mismatch between sender and Reply-To domains.
3. Urgent account suspension threat.
4. Suspicious verification URL.
5. Email authentication checks failed.

SOC Response Recommendation

- Quarantine the suspicious email.
- Investigate and validate the extracted IOCs.
- Recommend blocking confirmed malicious indicators.
- Investigate the endpoint if the recipient clicked the link.

Assessment

The email contains multiple phishing indicators. It is classified as suspicious, but malicious activity is not confirmed.

Disclaimer

This investigation uses fictional training data and does not represent a real-world phishing incident.

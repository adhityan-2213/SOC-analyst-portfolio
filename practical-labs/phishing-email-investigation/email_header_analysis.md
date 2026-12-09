Email Header Analysis

1. Sender Information

- From: "security-alert@paypa1-example.test"
- Reply-To: "support@unknown-mail.test"
- Return-Path: "bounce@unknown-mail.test"

Finding: The Reply-To and Return-Path domains differ from the sender domain. This is a suspicious indicator requiring further investigation.

2. Received Information

- Received host: "mail.unknown-mail.test"
- Source IP: "198.51.100.45"

Finding: The header identifies an unfamiliar sending host and a documentation-range IP address.

3. Email Authentication

Authentication| Result
SPF| Fail
DKIM| Fail
DMARC| Fail

Finding: All three email authentication checks failed in this simulated sample.

4. Assessment

The sender-domain mismatch, unfamiliar reply address, and failed authentication checks increase suspicion of phishing.

5. Limitation

This is a manually prepared fictional email-header sample. It is not a raw email header captured from a real mail server. Therefore, the findings are for training purposes only.

SOC Incident Report – Phishing-to-Network Investigation

Incident Details

- Incident ID: SOC-2026-008
- Incident Type: Suspected Phishing
- Investigation Tool: Wireshark
- Network Dataset: google.pcapng
- Status: IOC Correlation – No Match

1. Executive Summary

A simulated phishing email investigated during Day 6 was compared against network traffic from an offline PCAP file.

The objective was to identify whether the network capture contained DNS queries associated with the phishing indicators.

2. Phishing Indicators

- Sender domain: paypa1-example.test
- Reply-To domain: unknown-mail.test
- Suspicious hostname: paypa1-login.example.test
- Sample IP: 198.51.100.45

3. Investigation Results

Indicator| Result
paypa1 domain| No DNS match
unknown-mail.test| No DNS match
paypa1-login.example.test| Not tested
Source IP correlation| Not established

4. Assessment

The available PCAP did not show matching DNS queries for the first two investigated domains.

There is insufficient evidence to establish that the recipient accessed the phishing URL or that an endpoint was compromised.

5. Recommended SOC Actions

1. Preserve the original email and headers.
2. Review DNS resolver logs for the recipient's device.
3. Review browser history and proxy logs.
4. Check endpoint telemetry for suspicious connections.
5. Investigate any credential submission or account activity.
6. Escalate if additional evidence confirms malicious activity.

6. MITRE ATT&CK Mapping

- T1566 – Phishing

This is a preliminary mapping based on the simulated phishing email, not confirmation of a successful attack.

7. Limitations

- The email indicators are fictional training data.
- The PCAP is an unrelated training capture.
- No direct phishing-to-network correlation was established.
- No actual compromise was confirmed.

8. Conclusion

The investigation demonstrated IOC extraction and DNS correlation using Wireshark. The no-match results were documented accurately, and further endpoint and network telemetry was recommended.

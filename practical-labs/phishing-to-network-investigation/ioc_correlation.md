IOC Correlation Analysis

1. Objective

Compare phishing-related indicators from Day 6 against DNS traffic in the available Day 7 PCAP.

2. IOC Correlation Results

Indicator| Wireshark Filter| Result
paypa1 domain| "dns.qry.name contains "paypa1""| No match
Reply-To domain| "dns.qry.name contains "unknown-mail.test""| No match
Login hostname| "dns.qry.name contains "paypa1-login.example.test""| Not yet tested

3. Interpretation

No matching DNS queries were observed for the first two indicators in the available PCAP.

The absence of matching DNS traffic does not establish that the recipient did not click the phishing link.

4. Investigation Limitations

- The PCAP is an unrelated training capture.
- The phishing indicators are fictional.
- No direct relationship between the email and network traffic was established.
- Browser, proxy and endpoint telemetry were not available.

5. Conclusion

IOC correlation was performed using Wireshark display filters. The observed results were documented without assuming a successful compromise or inventing matching traffic.

Day 8 – Phishing-to-Network Investigation

Objective

Correlate phishing email Indicators of Compromise (IOCs) with network traffic using Wireshark.

Tools

- Wireshark 4.6.10
- Offline PCAP: google.pcapng
- Synthetic phishing email indicators from Day 6

Phishing Indicators

- Sender domain: paypa1-example.test
- Reply-To domain: unknown-mail.test
- Suspicious URL hostname: paypa1-login.example.test
- Sample source IP: 198.51.100.45

Network Investigation

DNS display filters were used to search for phishing-related hostnames in the available PCAP.

Findings

- No DNS query matching paypa1 was observed.
- No DNS query matching unknown-mail.test was observed.
- No direct correlation between the phishing indicators and the available PCAP was established.

Assessment

The available PCAP did not provide evidence of communication with the phishing-related domains.

This does not prove that the recipient never clicked the link. Additional endpoint, browser, proxy and DNS logs would be required.

Limitations

- The phishing email indicators are synthetic.
- The PCAP is an unrelated training capture.
- No actual phishing-to-network connection was confirmed.
- No real compromise was established.

Conclusion

The investigation demonstrated IOC-based DNS correlation and documented a no-match result accurately.

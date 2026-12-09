Day 7 – PCAP, DNS/HTTP and Linux Log Investigation

Objective

Practise offline network traffic analysis using Wireshark and investigate Linux SSH authentication and sudo log entries.

Tools

- Wireshark 4.6.10
- Windows Notepad
- Synthetic Linux authentication log

Network Investigation

- Loaded and inspected "google.pcapng".
- Analysed DNS queries and responses.
- Identified DNS A record information.
- Inspected HTTP GET traffic and response codes.
- Examined TCP SYN, SYN-ACK and ACK packets.

Key Observations

- Total PCAP packets: 33,755
- Observed DNS hostname: "clients2.google.com"
- Observed resolved IPv4: "142.250.77.142"
- HTTP responses included "200 OK" and "206 Partial Content".
- No malicious network activity was confirmed.

Linux Authentication Investigation

- Analysed a synthetic Linux authentication log.
- Identified six failed SSH attempts.
- Identified two source IPs with repeated failures.
- Observed a successful SSH login for "user01".
- Reviewed a recorded sudo command: "/usr/bin/apt update".

Project Files

- "pcap_findings.md" – Network investigation findings
- "filters.txt" – Wireshark display filters
- "linux_auth_review.md" – Linux authentication analysis

Limitations

- PCAP analysis was performed offline.
- Linux logs were synthetic training data, not collected from a real Linux server.
- No confirmed malicious activity or account compromise was established.

Skills Practised

- Wireshark packet analysis
- DNS query and response inspection
- HTTP metadata analysis
- TCP connection analysis
- Linux SSH authentication log review
- Sudo activity investigation

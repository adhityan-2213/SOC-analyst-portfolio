Wireshark PCAP Investigation

1. Lab Details

- Tool: Wireshark 4.6.10
- Dataset: google.pcapng
- Analysis type: Offline PCAP analysis
- Total packets: 33,755

2. DNS Investigation

Filters Used

dns
dns.flags.response == 0
dns.flags.response == 1 && dns.a

Observations

- DNS queries and responses were inspected.
- Observed hostnames included:
  - www.msftconnecttest.com
  - officeclient.microsoft.com
  - officedn.microsoft.com
  - clients2.google.com
  - www.google.com
  - tsst.360totalsecurity.com

DNS Response Detail

- Domain: clients2.google.com
- Record type: A
- Resolved IPv4: 142.250.77.142
- Response time: 39.505 milliseconds
- DNS response: No error

3. HTTP Investigation

Filter Used

http

Observations

- HTTP GET requests were identified.
- Destination port 80 was observed.
- HTTP response codes included:
  - 200 OK
  - 206 Partial Content

One observed destination IP was 172.198.95.192.

4. TCP Connection Investigation

Filters Used

tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.flags.syn == 1 && tcp.flags.ack == 1
tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.len == 0

These filters were used to inspect TCP connection initiation and response packets.

5. Preliminary Assessment

DNS, HTTP and TCP traffic were successfully inspected using Wireshark display filters.

The observed domains and HTTP responses alone do not establish malicious activity. Further context and endpoint correlation would be required to identify suspicious connections.

6. Limitations

- This was an offline PCAP analysis.
- No malware execution was performed.
- No malicious activity was confirmed.
- Findings are limited to the packets available in the supplied capture.

Splunk SPL – Authentication Log Investigation

Objective

Investigate failed and successful authentication events using Splunk Search Processing Language (SPL).

Tool Used

- Splunk Cloud
- SPL
- Authentication CSV dataset

Queries Performed

- Count events by source type
- Identify failed login attempts
- Count failed logins by username and source IP
- Identify accounts with 3 or more failures and at least one success

Findings

- admin – 3 failed attempts from 192.168.1.50
- testuser – 3 failed attempts from 192.168.1.60
- Both accounts also had successful login events from the respective IPs.

Conclusion

The observed patterns require further investigation. They may indicate brute-force activity or possible account compromise. The available logs alone do not confirm a compromise.

Environment

Training lab using a sample authentication dataset.

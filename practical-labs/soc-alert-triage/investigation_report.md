Windows Authentication Log Investigation

1. Project Overview

This project investigates synthetic Windows authentication logs to identify suspicious login activities and assess potential account compromise.

The investigation focuses on repeated failed login attempts followed by a successful login.

2. Objective

- Identify repeated failed authentication attempts.
- Detect successful logins following multiple failures.
- Examine suspicious source IP addresses.
- Build an authentication event timeline.
- Document investigation findings and recommendations.

3. Tools Used

- Windows Security Event Log concepts
- CSV log dataset
- GitHub
- Manual log analysis
- Event timeline analysis

4. Dataset Information

Dataset: sample_auth_logs.csv

Total Events: 6

- Event ID 4625 - Failed Logon: 4 events
- Event ID 4624 - Successful Logon: 2 events
- Total Events: 6

5. Investigation Findings

Admin Account

- Username: admin
- Failed login attempts: 3
- Successful login attempts: 1
- Observed source IP: 192.168.1.50

Other Accounts

- user01: 1 successful login
- guest: 1 failed login

Source IP Analysis

- Normal admin IP baseline: 192.168.1.20
- Observed admin login IP: 192.168.1.50

Note: The normal IP is an assumed baseline supplied in the training scenario, not established by the original CSV dataset.

6. Event Timeline

- 09:00:10 – Admin – Failed – Event ID 4625
- 09:00:25 – Admin – Failed – Event ID 4625
- 09:00:41 – Admin – Failed – Event ID 4625
- 09:01:05 – Admin – Success – Event ID 4624
- 09:05:12 – user01 – Success – Event ID 4624
- 09:08:30 – guest – Failed – Event ID 4625

7. Security Analysis

The investigation identified three consecutive failed login attempts against the admin account.

A successful login occurred 24 seconds after the third failed attempt.

All four admin authentication events originated from 192.168.1.50.

This activity is suspicious and requires further investigation.

However, the available evidence does not independently confirm brute-force success or account compromise.

8. Further Investigation Required

The following evidence should be collected:

1. DHCP lease history to identify the device assigned to the suspicious IP.
2. MAC address to identify the network device.
3. Device ownership to verify whether the system is authorized.
4. VPN and firewall logs to examine network access.
5. MFA records to verify additional authentication.
6. Windows endpoint logs to examine post-login activity.

9. Preliminary Severity Assessment

Classification: Suspicious Authentication Activity

Investigation Status: Further Investigation Required

Severity: Pending additional evidence.

10. Recommended Actions

- Verify the device associated with the suspicious IP.
- Confirm whether the admin login was authorized.
- Review authentication and endpoint activity.
- Escalate according to SOC procedures if unauthorized access indicators are identified.

11. Conclusion

The investigation identified repeated failed authentication attempts followed by a successful admin login from an unusual source IP.

The activity requires additional investigation before confirming account compromise.

The findings and recommendations have been documented for SOC investigation and escalation purposes.

12. Dataset Limitations

This exercise uses a synthetic training dataset.

The findings represent a simulated investigation and do not constitute evidence of a real-world security incident.

13. Evidence

- sample_auth_logs.csv
- Investigation timeline
- GitHub investigation documentation
- Supporting screenshots (to be added)

Windows Authentication Log Investigation

1. Project Overview

Investigated synthetic Windows authentication logs to identify suspicious login activity and assess potential account compromise.

2. Tools Used

- Windows Security Event Log concepts
- CSV log dataset
- GitHub
- Manual timeline analysis

3. Investigation Findings

Event| Count
Failed Logins (4625)| 3
Successful Logins (4624)| 1

- Account: admin
- Normal Source IP: 192.168.1.20
- Observed Source IP: 192.168.1.50
- Successful login followed repeated failures.

4. Timeline

- 09:00:10 – Failed login
- 09:00:25 – Failed login
- 09:00:41 – Failed login
- 09:01:05 – Successful login

5. Security Assessment

The authentication sequence and unusual source IP require further investigation.

The available synthetic evidence does not independently confirm account compromise or brute-force success.

6. Further Investigation Required

- Verify device ownership.
- Examine DHCP lease history and MAC address.
- Review VPN and firewall logs.
- Verify MFA authentication.
- Examine post-login endpoint activity.

7. Preliminary Conclusion

Suspicious authentication activity identified. Incident requires further investigation before confirming compromise.

8. Dataset Limitation

This investigation uses a synthetic training dataset and does not represent a production SOC incident.

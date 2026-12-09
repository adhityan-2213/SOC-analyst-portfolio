SOC Investigation Report – Authentication Log Analysis

1. Investigation Overview

Investigation Type: Authentication Log Analysis
Platform: Azure Data Explorer
Query Language: KQL
Data Type: Synthetic Windows Authentication Events
Total Events Analysed: 10

2. Investigation Objective

Identify repeated failed login attempts and determine whether successful logins occurred after multiple failures from the same username and source IP.

3. Data Analysis

Metric| Result
Total authentication events| 10
Failed login events (4625)| 7
Successful login events (4624)| 3
Accounts flagged for further investigation| 2

4. Suspicious Activity Identified

Account 1 – admin

- Source IP: 192.168.1.50
- Failed login attempts: 3
- Successful login attempts: 1
- Observation: Successful login occurred after repeated failures from the same IP.

Account 2 – testuser

- Source IP: 192.168.1.60
- Failed login attempts: 3
- Successful login attempts: 1
- Observation: Successful login occurred after repeated failures from the same IP.

5. KQL Techniques Used

- "where" – Filtered failed login events.
- "project" – Selected relevant fields.
- "summarize" – Grouped events.
- "count()" – Counted failed login events.
- "countif()" – Counted failed and successful events separately.
- "order by" – Sorted records.

6. Analyst Assessment

The observed pattern is suspicious because both accounts recorded multiple failed authentication attempts followed by a successful login from the same source IP.

Assessment: Requires further investigation.

Potential concern: Brute-force activity or possible account compromise.

Confidence: Moderate for identifying the suspicious pattern; insufficient evidence to confirm compromise.

7. Recommended Next Actions

1. Verify whether the source IPs are authorised for the affected accounts.
2. Review the users' recent authentication history.
3. Check for unusual activity after successful login.
4. Review MFA status and authentication policies.
5. Escalate to the appropriate SOC analyst if suspicious activity is confirmed.

8. Conclusion

Successfully performed a simulated authentication log investigation using KQL. Identified two accounts with repeated failed logins followed by successful authentication.

No actual account compromise was confirmed because the investigation used synthetic practice data.

9. Limitations

- Synthetic dataset only.
- No real Windows endpoint logs were collected.
- No Microsoft Sentinel alerts or incidents were investigated.
- Findings represent a learning exercise, not a production SOC incident.

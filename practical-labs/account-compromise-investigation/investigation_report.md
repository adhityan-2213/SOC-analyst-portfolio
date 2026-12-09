SOC Incident Investigation Report – Account Compromise

1. Incident Overview

- Incident ID: SOC-2026-001
- Investigation Type: Suspected Account Compromise
- Tool: Splunk Cloud
- Query Language: SPL
- Dataset: Synthetic Windows Authentication Events
- Total Events: 14

2. Investigation Objective

Investigate repeated failed authentication attempts, identify source IPs targeting multiple accounts, and correlate failed logins with successful authentication events.

3. Investigation Findings

Source IP: 203.0.113.50

- Targeted accounts: admin, user01, user02, user03
- Total events: 10
- Observed pattern: Multiple accounts targeted from one source IP.

Source IP: 198.51.100.25

- Targeted account: guest
- Total events: 4
- Observed pattern: Repeated failed logins followed by a successful login.

4. Account-Level Findings

Account| Failed| Success
admin| 3| 1
user01| 1| 1
user02| 2| 0
user03| 2| 0
guest| 3| 1

5. Potential Attack Pattern

The activity from 203.0.113.50 is consistent with possible password spraying because multiple accounts were targeted from a common source IP.

The admin and guest accounts recorded repeated failed authentication attempts followed by successful logins.

6. MITRE ATT&CK Mapping

- T1110 – Brute Force
- T1110.003 – Password Spraying (potential technique; requires further validation)

7. Analyst Assessment

Assessment: Suspicious authentication activity requiring further investigation.

Confidence: Moderate that suspicious login patterns exist. Insufficient evidence to confirm account compromise.

8. Recommended Response

1. Validate whether the source IPs are authorised.
2. Review authentication history for affected accounts.
3. Check MFA status and unusual sign-in activity.
4. Investigate activity following successful authentication.
5. Escalate to the SOC L2 team if suspicious activity is confirmed.

9. Conclusion

The investigation identified suspicious authentication patterns involving multiple accounts and source IPs. Further validation is required before confirming an account compromise.

10. Limitations

- Synthetic dataset used for this exercise.
- No real corporate endpoints or user accounts were investigated.
- No actual account compromise was confirmed.
- Findings represent a simulated SOC investigation.

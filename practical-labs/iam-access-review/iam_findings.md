IAM Access Review – Day 9

1. Lab Information

- Review Type: Simulated IAM access review
- Data Source: Fictional user and access records
- Objective: Identify excessive privileges, dormant accounts and MFA gaps.

2. Findings

Finding 1 – Excessive Privileges

- Account: bob
- Assigned Role: Global Administrator
- Department: Finance
- Issue: Global Administrator access may exceed the user's job requirements.
- Recommendation: Verify business justification and reduce privileges to the minimum required role.

Finding 2 – Dormant Account

- Account: charlie
- Assigned Role: User
- Last Login: 2026-06-01
- Issue: No recent login activity in the fictional dataset.
- Recommendation: Confirm whether the account is still required. Disable it if no longer needed, following approval.

Finding 3 – MFA Gaps

- Accounts: bob and david
- Issue: MFA is not enabled.
- Recommendation: Enforce MFA and verify successful enrollment.

3. Accounts Reviewed

Total fictional accounts reviewed: 5

- Excess privilege identified: 1
- Dormant account identified: 1
- MFA gaps identified: 2

These findings can overlap; they are not separate account counts.

4. Recommended Remediation

1. Apply least-privilege access.
2. Review and remove unnecessary administrative roles.
3. Validate dormant accounts with account owners.
4. Enforce MFA for accounts without protection.
5. Schedule periodic access reviews.

5. Conclusion

The simulated review identified potential excessive privileges, one dormant account and two MFA gaps. Remediation should be completed only after validating business requirements and obtaining appropriate approval.

Note: This is a fictional IAM training exercise, not a real organizational audit.

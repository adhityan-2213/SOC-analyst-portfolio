Account Compromise Investigation – Findings

Dataset

- File: day5_account_compromise.csv
- Platform: Splunk Cloud
- Data: Synthetic authentication events
- Total events: 14

Failed Login Analysis

- Total failed login events: 11
- Total successful login events: 3

Source IP Analysis

Source IP| Unique Accounts| Total Events
203.0.113.50| 4| 10
198.51.100.25| 1| 4

Account Analysis

Account| Failed| Success
admin| 3| 1
user01| 1| 1
user02| 2| 0
user03| 2| 0
guest| 3| 1

Key Observations

1. Source IP 203.0.113.50 generated authentication events against four accounts.
2. Admin recorded three failed attempts followed by one success.
3. Guest recorded three failed attempts followed by one success.
4. User02 and user03 recorded repeated failed attempts.
5. User01 recorded one failed attempt and one successful login.

Assessment

The activity from 203.0.113.50 is consistent with a possible password-spraying pattern. Admin and guest require further investigation.

Limitation

The dataset is synthetic. No real account compromise was confirmed.

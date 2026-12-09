Azure Data Explorer – Security Authentication Log Investigation

Objective

Investigate synthetic Windows authentication events using Kusto Query Language (KQL) and identify suspicious login patterns.

Environment

- Platform: Azure Data Explorer
- Cluster: KQL Help Cluster
- Database context: Samples
- Query Language: Kusto Query Language (KQL)
- Dataset: Synthetic authentication events created using "datatable()"

Investigation Tasks

1. Created a synthetic authentication dataset containing 10 events.
2. Retrieved and reviewed authentication records.
3. Filtered failed login events using "where".
4. Grouped failed login attempts by username and source IP.
5. Correlated failed and successful login events using "summarize" and "countif()".
6. Identified accounts with repeated failed logins followed by successful logins.

Investigation Results

Account| Source IP| Failed Logins| Successful Logins
admin| 192.168.1.50| 3| 1
testuser| 192.168.1.60| 3| 1

- Total authentication events: 10
- Failed login events: 7
- Successful login events: 3
- Accounts requiring further investigation: 2

KQL Concepts Practised

- "datatable()"
- "where"
- "project"
- "summarize"
- "count()"
- "countif()"
- "order by"

SOC Analyst Observation

Both admin and testuser accounts recorded three failed login attempts followed by one successful login from the same source IP.

This pattern may indicate brute-force activity or possible account compromise. Further investigation is required.

Conclusion

Successfully performed a simulated authentication log investigation using KQL and identified suspicious login patterns.

Limitations

- The dataset is synthetic and created for learning purposes.
- This exercise was performed in Azure Data Explorer.
- This is not a Microsoft Sentinel investigation.
- No real account compromise was confirmed.

Evidence

Screenshots of the dataset, failed login filtering, IP-wise event counts, and login correlation are available in the "evidence/" folder.

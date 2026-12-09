Linux Authentication Log Investigation

1. Lab Details

- Platform: Windows Notepad
- Dataset: Synthetic Linux authentication log
- File: day7_linux_auth.log
- Investigation: SSH authentication and sudo activity

2. SSH Authentication Findings

- Total failed SSH attempts: 6
- Source IP 192.168.1.50: 3 failures
- Source IP 192.168.1.60: 3 failures

Targeted Usernames

Username| Failed Attempts
admin| 1
root| 2
test| 3

Successful Authentication

- Username: user01
- Source IP: 192.168.1.20

3. Sudo Activity

- User: user01
- Command: /usr/bin/apt update
- Observation: Sudo command activity was recorded.
- Limitation: The log entry alone does not confirm command completion.

4. SOC Assessment

Repeated failed SSH authentication attempts were observed from two source IP addresses.

This may indicate suspicious authentication activity. However, brute-force activity and account compromise are not confirmed.

5. Recommended Investigation

1. Review additional SSH authentication logs.
2. Check whether the source IPs are expected.
3. Correlate successful logins with the failed attempts.
4. Review sudo activity and command execution results.
5. Escalate if suspicious activity is validated.

6. Limitations

This investigation used synthetic training logs, not logs collected from a real Linux server.

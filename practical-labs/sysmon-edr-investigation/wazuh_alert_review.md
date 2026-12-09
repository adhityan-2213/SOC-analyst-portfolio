Sysmon Endpoint Investigation – Day 9

1. Lab Information

- Platform: Windows Event Viewer
- Log Source: Microsoft-Windows-Sysmon/Operational
- Event ID: 1 – Process Creation
- Scenario: Simulated endpoint investigation
- Wazuh Status: Not installed; Sysmon used as the endpoint telemetry source.

2. Objective

To inspect a Windows process creation event and identify the process, command line, parent process, user account and integrity level.

3. Observed Event Details

Field| Observed Value
Event ID| 1
Image| C:\Windows\System32\mmc.exe
Description| Microsoft Management Console
CommandLine| mmc.exe eventvwr.msc
ParentImage| C:\Windows\explorer.exe
ParentProcessId| 7832
User| Z14-55M\acer
IntegrityLevel| High
ProcessId| 15556

4. Investigation Findings

- "mmc.exe" is the Microsoft Management Console process.
- The command line indicates that Event Viewer was opened using "eventvwr.msc".
- The parent process was Windows Explorer.
- The process ran with High integrity level.
- The observed process activity is consistent with normal administrative Event Viewer usage.

5. Analyst Conclusion

No suspicious activity was identified in this specific process creation event.

Verdict: No suspicious indicator observed in the reviewed event.

Confidence: Moderate for this individual event only.

6. Limitations

- Only one Event ID 1 event was reviewed in detail.
- No complete endpoint timeline or network activity correlation was performed.
- This was a Sysmon-based exercise, not a Wazuh deployment.

7. Recommended Next Steps

- Review additional process creation events.
- Correlate process activity with network connections and user logons.
- Investigate unusual command-line arguments and unexpected parent-child relationships.

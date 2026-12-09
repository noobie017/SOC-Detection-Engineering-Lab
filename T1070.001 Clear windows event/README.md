T1070.001 – Clear Windows Event Logs Detection with Wazuh

Overview

This exercise documents a controlled adversary simulation using Atomic Red Team to test MITRE ATT&CK technique T1070.001 (Indicator Removal: Clear Windows Event Logs) against a Windows endpoint monitored by Wazuh SIEM.

The objective is to examine how Windows Event Logs can be cleared during a defense evasion attempt and determine whether Wazuh can collect and detect the resulting activity.

On Windows systems, clearing the Security audit log generates Event ID 1102 (The audit log was cleared). Related process creation events may also provide additional context about the activity, including the use of tools such as wevtutil or PowerShell.

Detection Objective

Simulate Windows Event Log clearing in a controlled lab.

Identify relevant Windows Security events.

Verify that Wazuh receives the generated events.

Evaluate existing Wazuh detection rules.

Create or improve custom detection rules if necessary.

Document the resulting alerts and investigation findings.

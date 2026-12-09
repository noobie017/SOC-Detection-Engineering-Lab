# T1053.005 – Scheduled Task Detection with Wazuh

## Overview

This exercise documents a controlled adversary simulation using Atomic Red Team to test MITRE ATT&CK technique T1053.005 (Scheduled Task/Job: Scheduled Task) against a Windows endpoint monitored by Wazuh SIEM.

The objective is to examine how scheduled tasks can be abused to establish persistence or execute commands on a compromised system and determine whether Wazuh can detect the resulting activity.

On Windows systems, scheduled tasks can be created using tools such as `schtasks.exe`. When the appropriate auditing is enabled, task creation can generate **Windows Security Event ID 4698** (A scheduled task was created). Related process creation events may provide additional context about the commands and processes involved.

## Detection Objective

- Simulate scheduled task creation in a controlled lab.
- Identify relevant Windows Security events.
- Verify that Wazuh receives the generated events.
- Evaluate existing Wazuh detection rules.
- Create or improve custom detection rules if necessary.
- Document the resulting alerts and investigation findings.
  

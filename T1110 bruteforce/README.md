# Atomic Red Team – T1110.001 Brute Force Detection with Wazuh

## Overview

This exercise simulates a password-guessing attack against a Windows 10 endpoint using Atomic Red Team.

The objective is to generate failed logon events (Windows Security Event ID 4625), monitor the activity through Wazuh, and evaluate detection capabilities.

## Environment

| Component | Details |
|---|---|
| Target | Windows 10 (`windows10`) |
| Target IP | `192.168.175.131` |
| SIEM | Wazuh |
| Attack Framework | Atomic Red Team |
| MITRE ATT&CK | T1110.001 – Password Guessing |
| Tactic | Credential Access (TA0006) |

## Prerequisites

- Atomic Red Team installed.
- PowerShell running as Administrator.
- Wazuh agent installed and connected.
- Windows Security logon auditing enabled.

## Execution

### 1. Load Atomic Red Team

Open an elevated PowerShell session:

```powershell
cd C:\AtomicRedTeam

Import-Module .\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1 -Force
```

### 2. Execute the Atomic Test

```powershell
Invoke-AtomicTest T1110.001 -TestNumbers 1
```

### 3. Verify Execution

Check the Atomic Red Team output and Windows Security logs to determine whether the test executed successfully.

Look for failed logon events:

- Event ID: 4625
- Log: Windows Security
- Purpose: Failed logon attempts

### 4. Wazuh Detection

Check whether the generated Windows events were forwarded to Wazuh and whether an existing or custom detection rule generated an alert.

Record:

- Wazuh rule ID.
- Alert description.
- Severity level.
- Event timestamp.
- Source and target account information, where available.

## Conclusion

This exercise demonstrates how password-guessing activity can generate Windows security telemetry and how Wazuh can be used to monitor, investigate, and detect suspicious authentication activity.

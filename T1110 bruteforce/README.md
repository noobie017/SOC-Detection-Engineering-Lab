# Windows Firewall Disable Detection with Wazuh – T1562.004

## Overview

This exercise simulates an adversary impairing host-based security defenses by disabling Windows Defender Firewall on a Windows 10 endpoint.

The simulation uses the Windows `netsh` command-line utility to disable the firewall across all network profiles.

The objective is to validate whether Windows endpoint telemetry is successfully forwarded to Wazuh, examine the resulting security events, and evaluate whether the default Wazuh ruleset detects this activity.

## Environment

| **Component** | **Details** |
|---|---|
| Target | Windows 10 (`windows10`) |
| Target IP | `192.168.175.131` |
| SIEM | Wazuh Manager (Ubuntu Server 24.04) |
| Attack Method | Windows Command Prompt (`netsh`) |
| MITRE ATT&CK | T1562.004 – Disable or Modify System Firewall |
| Tactic | Defense Evasion (TA0005) |

## Prerequisites

- Windows 10 endpoint configured with Windows Defender Firewall.
- Wazuh agent installed and connected to the Wazuh Manager.
- Administrative privileges on the Windows endpoint.
- Windows endpoint telemetry collection configured.
- Access to the Wazuh dashboard for event and alert analysis.

## Execution

### 1. Open Command Prompt

On the Windows 10 endpoint, open Command Prompt as Administrator.

### 2. Execute the Firewall Disable Command

Execute the following command to disable Windows Defender Firewall across all network profiles:

```cmd
netsh advfirewall set allprofiles state off
```

### 3. Verify Execution

Verify that Windows Defender Firewall has been successfully disabled.

Execute:

```cmd
netsh advfirewall show allprofiles
```

Check the firewall state for each profile:

- Domain Profile
- Private Profile
- Public Profile

Expected result:

```text
State    OFF
```

### 4. Wazuh Telemetry Validation

After executing the command, examine the Windows endpoint telemetry forwarded to the Wazuh Manager.

Check whether the firewall modification activity is recorded in the collected Windows events.

Review the available event information and determine whether Wazuh successfully received the relevant telemetry.

### 5. Wazuh Detection Analysis

Navigate to the Wazuh dashboard and examine the alerts generated during the simulation.

Determine whether the default Wazuh ruleset generated an alert corresponding to the firewall-disabling activity.

Record:

- Wazuh rule ID, if an alert was generated.
- Alert description.
- Severity level.
- Event timestamp.
- Source endpoint.
- Relevant Windows event information.
- Detection status (Alert Generated / No Alert Generated).

## Observed Results

- Firewall disable command successfully executed.
- Windows Defender Firewall disabled across all network profiles.
- Windows endpoint telemetry successfully forwarded to Wazuh.
- No default Wazuh alert was triggered for the tested activity.
- A potential detection gap was identified.

## Conclusion

This exercise demonstrates how an adversary can impair endpoint security defenses by disabling Windows Defender Firewall using native Windows command-line utilities.

The simulation confirmed that Windows endpoint telemetry was successfully forwarded to the Wazuh Manager. However, the absence of a corresponding default alert highlighted a potential detection gap in the existing Wazuh ruleset.

This finding emphasizes the importance of developing and validating custom detection rules to identify suspicious firewall configuration changes and potential defense-evasion activity.


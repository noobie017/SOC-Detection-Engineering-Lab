# T1136.001 – Create Account: Local Account

**MITRE ATT&CK ID:** T1136.001  
**Tactic:** Persistence (TA0003)  
**Platforms:** Windows, Linux, macOS  
**Data Sources:** Windows Security Event Logs (Event ID 4720), Process Creation, Command Execution

## 1. Technique Overview

Adversaries may create local accounts on compromised systems to maintain persistent access. Unlike domain accounts, local accounts are managed on an individual host and do not require domain authentication.

On Windows systems, local accounts can commonly be created using:

- `net user /add`
- PowerShell cmdlet `New-LocalUser`

These accounts may provide an additional way to access a compromised system, even if other access methods become unavailable.

**Detection focus:** Monitor Windows Security Event ID **4720**, which records the creation of a user account. Correlate this event with process creation and command execution logs where available to investigate potentially unauthorized account creation.

INCOMPELETE 

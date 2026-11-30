# Custom Detection Rules

This directory contains custom Wazuh rules developed for the **SOC Detection Engineering Lab**.

The goal of these rules is to detect MITRE ATT&CK techniques that are **not adequately covered** (or not covered at all) by the default Wazuh ruleset. All rules are written to work with the lab’s Windows 10 endpoint telemetry (Sysmon + Windows Event Logs) and the Wazuh manager running on Ubuntu Server 24.04.

## Purpose

- Close detection gaps identified during Atomic Red Team testing
- Provide high-fidelity, low-noise detections for specific techniques
- Serve as a practical example of detection engineering in a home lab environment

## Structure



## Rule Development Guidelines

All custom rules in this repository follow these principles:

- **Technique-focused** – Each rule is mapped to a specific MITRE ATT&CK technique/sub-technique
- **Evidence-based** – Rules are created only after observing real telemetry from Atomic Red Team tests
- **Low false-positive** – Prefer high-confidence indicators over broad patterns
- **Well-documented** – Every rule includes:
  - MITRE ATT&CK ID
  - Description of the behavior
  - Log source(s) used
  - False positive considerations
  - Reference to the Atomic test used for validation

## Adding a New Rule

1. Execute the corresponding Atomic Red Team test against the Windows 10 endpoint/ or Manualy perform the attack if possible 
2. Analyze the resulting telemetry in Wazuh (and/or raw Sysmon/Windows logs).
3. Write the rule in `local_rules.xml` (or a dedicated rule file).
4. Document the rule thoroughly (technique, logic, expected alert, known FPs).
5. Validate the rule by re-running the Atomic test and confirming the alert fires.
6. Commit the rule + documentation.

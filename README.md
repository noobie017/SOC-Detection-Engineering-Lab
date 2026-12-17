# Windows 10 Endpoint – Atomic Red Team Detection Lab

**Component:** Windows 10 Virtual Machine  
**Purpose:** Adversary emulation and endpoint security monitoring.

## Overview

This Windows 10 VM serves as the endpoint for my Wazuh detection engineering lab.

It is used to simulate adversary techniques using Atomic Red Team and controlled manual testing. The generated Windows security events are forwarded to the Wazuh server for monitoring, analysis, and detection validation.

## Lab Environment

| Component | Purpose |
|---|---|
| Windows 10 VM | Endpoint under test |
| Wazuh Agent | Endpoint log collection |
| Atomic Red Team | Adversary emulation |
| Ubuntu Server 24.04 | Wazuh Manager, Indexer and Dashboard |

## Lab Objectives

- Simulate MITRE ATT&CK techniques.
- Generate and analyze Windows security events.
- Monitor endpoint activity through Wazuh.
- Create and validate custom detection rules.
- Build dashboards to visualize security alerts.

## Project Scope

This endpoint is used to practice attack simulation, log analysis, detection engineering, and security monitoring in an isolated virtual lab.




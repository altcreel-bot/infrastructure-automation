# Event-Driven Infrastructure Remediation

## Overview

An event-driven automation pipeline that integrates infrastructure monitoring, managed identity authentication, Azure Automation and Ansible AWX to remediate low system-drive capacity on Windows servers. The orchestration interface is reusable for additional remediation workflows.

## Key Features

- Monitoring-triggered, host-specific remediation.
- Azure Arc managed identity authentication to Azure Resource Manager.
- Reusable AWX job-template orchestration with DNS and inventory name normalization.
- Domain controller exclusion and application-aware cleanup.
- Age-based file retention and service-aware cache cleanup.
- Bounded Disk Cleanup execution and deferred component-store maintenance.
- Before-and-after disk capacity reporting and distributed execution logging.

## Operational Impact

| Metric | Result |
|---|---:|
| AWX job executions | 109 |
| Successful jobs | 106 |
| AWX job success rate | 97.2% |
| Estimated annual administrative time saved | 270 hours |

Execution statistics cover November 3–December 3, 2026. Job success is not equivalent to confirmed alert resolution; time savings are an annual estimate.

## Architecture

![Event-driven infrastructure remediation](docs/remediation-architecture.drawio.png)

- [Architecture documentation](docs/architecture.md)
- [Remediation algorithms (pseudocode)](docs/pseudocode.md)
- [Editable architecture diagram](docs/remediation-architecture.drawio)

## Technologies

- PRTG Network Monitor
- PowerShell
- Azure Arc and managed identity
- Azure Automation and Hybrid Runbook Workers
- Azure Resource Manager REST API
- Ansible / AWX
- Windows Server
- Windows servicing tools (DISM and Disk Cleanup)

# System Architecture

## Overview

The remediation pipeline converts a low-disk-space monitoring event into a targeted Windows Server maintenance job. PRTG initiates the event, Azure Automation bridges the monitoring and orchestration platforms, and Ansible AWX executes application-aware cleanup against the selected inventory host.

## Architecture Diagram

![Event-driven infrastructure remediation](remediation-architecture.drawio.png)

[Editable Draw.io diagram](remediation-architecture.drawio) · [Remediation algorithms (pseudocode)](pseudocode.md)

## Platform Integrations

| Platform | Responsibility |
|---|---|
| PRTG Network Monitor | Detect low disk capacity and invoke a notification action with device, group and sensor metadata. |
| PowerShell notification handler | Parse disk metadata, evaluate eligibility, authenticate and submit a runbook job. |
| Azure Arc managed identity | Obtain an Azure Resource Manager access token without a stored application secret in the notification script. |
| Azure Automation | Execute the AWX orchestration runbook on a Hybrid Runbook Worker. |
| Ansible AWX | Launch the selected job template with a host-specific inventory limit; retain job and task output. |
| Windows Server | Measure system-drive capacity and execute conditional cleanup and deferred maintenance. |

## Event Processing and Orchestration

1. PRTG invokes the notification handler with device, operating system group and sensor details.
2. The handler extracts the disk label and dispatches remediation only for Windows operating system disks.
3. The monitoring server obtains an ARM token through its managed identity endpoint and creates an Azure Automation job using a unique job identifier. The request specifies the orchestration runbook, hybrid worker group, target hostname and AWX template identifier.
4. The runbook resolves the hostname using DNS, applies its configured domain suffix when resolution returns an unqualified name, normalizes the inventory limit to lowercase and invokes the AWX template launch integration. Optional extra variables are supported by the runbook interface.
5. AWX runs the disk-cleanup playbook with the requested host limit. The playbook excludes domain controllers through inventory group membership, measures system-drive capacity, executes the remediation role and measures capacity again.

The AWX launch helper is supplied by the orchestration environment; its internal authentication and API implementation are outside the scope of this architecture description.

## Remediation Workflow

| Operation | Execution approach |
|---|---|
| Temporary files | Remove files beyond a configured age from system and user-profile temporary locations. |
| Update and management caches | Clean selected aged cache files, stopping and restarting associated services during normal execution. |
| Diagnostic and application logs | Apply age-based retention to selected Windows, IIS and management log locations. |
| Recycle Bin | Remove contents across user SID directories while preserving desktop metadata files. |
| Component store | Check current and recent archived servicing logs for successful cleanup; schedule deferred analysis and conditional cleanup when no prior cleanup is detected. |
| Windows Disk Cleanup | Run the available cleanup utility with a bounded wait; if it remains running after timeout, terminate it and schedule a fallback when none exists. |
| Exchange | Detect the Exchange service and clean aged diagnostic, performance and trace logs from selected locations. |
| WSUS | Ensure the WSUS service is started for applicable inventory hosts. |

### Deferred Maintenance

Component-store maintenance and the Disk Cleanup fallback are scheduled locally as one-time Windows tasks. Existing tasks prevent duplicate scheduling of the same maintenance operation. The component-store task analyzes the store before initiating cleanup; the Disk Cleanup fallback avoids starting another utility instance when one is already running.

The AWX job does not wait for these deferred tasks to complete. Immediate post-run capacity measurements therefore do not necessarily include all eventual reclaimed space.

## Security and Operational Controls

The monitoring handler uses managed identity for Azure authentication. Azure access should be scoped to creating the required Automation jobs. AWX access should be restricted to launching approved templates against authorized inventory targets, and Windows execution requires appropriate local maintenance privileges.

Eligibility filtering limits monitoring-triggered execution to Windows system disks. Inventory-based domain controller exclusion adds a second host-level safeguard. Cleanup targets are predefined, file retention rules limit age-based deletion, and bounded execution and existing-task checks control selected maintenance operations.

The current workflow records cleanup warnings and errors, but some failures are handled locally rather than propagated as a failed AWX task. Service restart after a terminating cleanup error is not guaranteed by the current implementation. The final measurement reports capacity rather than asserting that a free-space target has been reached.

## Operational Reporting

The notification handler records the event and Azure job submission result. Azure Automation records the orchestration request and AWX launch invocation. AWX records task output and system-drive capacity before and after the role executes.

These logs provide visibility at each stage but do not establish an end-to-end correlation identifier or a verified monitoring alert closure. AWX job success should be interpreted as execution status, not as proof of complete remediation.


# Infrastructure Engineering & Automation Portfolio

A collection of enterprise infrastructure automation projects demonstrating systems integration, configuration management, cloud administration and operational engineering.

## Projects

### CMDB-Driven Infrastructure Synchronization

PowerShell-based automation that translates CMDB data and relationships into infrastructure configuration across Active Directory, Azure, Microsoft Configuration Manager and enterprise security platforms.

Key design features include scoped execution, cached API retrieval, configuration reconciliation and structured logging.

- [System architecture](cmdb-sync/docs/architecture.md)

### [Azure Arc Lifecycle Automation](azure-arc/)

Ansible-based automation for agent onboarding, service recovery, controlled reinstallation and CMDB-driven resource group migration, with validation and post-migration verification.

- [System architecture](azure-arc/docs/architecture.md)
- [Lifecycle algorithms (pseudocode)](azure-arc/docs/pseudocode.md)

### [Event-Driven Infrastructure Remediation](event-driven-remediation/)

Monitoring-triggered automation integrating PRTG, Azure Automation and Ansible AWX to perform targeted Windows Server disk cleanup, with conditional maintenance and before-and-after capacity reporting.

- [System architecture](event-driven-remediation/docs/architecture.md)
- [Remediation algorithms (pseudocode)](event-driven-remediation/docs/pseudocode.md)

### [Managed Identity Permission Management](graph-permission-auditor/)

A parameterized Azure Automation runbook design for auditing and granting Microsoft Graph application permissions, with parameterized execution modes, identity validation, additive provisioning and post-assignment verification.

- [System architecture](graph-permission-auditor/docs/architecture.md)
- [Permission management algorithms (pseudocode)](graph-permission-auditor/docs/pseudocode.md)

## Technologies

PowerShell | Ansible | Azure | Azure Automation | Azure Arc | Active Directory | Microsoft Graph | REST APIs | MECM | Intune

## About This Repository

This portfolio showcases enterprise infrastructure engineering solutions and automation design patterns. Organization-specific configuration, credentials and sensitive implementation details are excluded.

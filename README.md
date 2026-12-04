# Infrastructure Engineering & Automation Portfolio

A collection of enterprise infrastructure automation projects demonstrating systems integration, configuration management, cloud administration and operational engineering.

The original source code cannot be shared due to University of Kansas (KU) policy. Architecture documentation, diagrams and pseudocode are provided to illustrate the engineering approach.

## Projects

### [CMDB-Driven Infrastructure Synchronization](cmdb-sync/)

PowerShell-based automation that translates CMDB data and relationships into infrastructure configuration across Active Directory, Azure, Microsoft Configuration Manager and enterprise security platforms.

Key design features include scoped execution, cached API retrieval, configuration reconciliation and structured logging.

- [System architecture](cmdb-sync/docs/architecture.md)
- [Synchronization algorithm (pseudocode)](cmdb-sync/docs/pseudocode.md)

### [Azure Arc Lifecycle Automation](azure-arc/)

Ansible-based automation for agent onboarding, service recovery, controlled reinstallation and CMDB-driven resource group migration, with validation and post-migration verification.

- [System architecture](azure-arc/docs/architecture.md)
- [Lifecycle algorithms (pseudocode)](azure-arc/docs/pseudocode.md)

### [Event-Driven Infrastructure Remediation](event-driven-remediation/)

Monitoring-triggered automation integrating PRTG, Azure Automation and Ansible AWX to perform targeted Windows Server disk cleanup, with conditional maintenance and before-and-after capacity reporting.

- [System architecture](event-driven-remediation/docs/architecture.md)
- [Remediation algorithms (pseudocode)](event-driven-remediation/docs/pseudocode.md)

### [Managed Identity Permission Management](managed-identity-permissions/)

An Azure Automation runbook design for auditing and granting Microsoft Graph application permissions, with distinct Audit and Set modes, identity validation, additive provisioning and post-assignment verification.

- [System architecture](managed-identity-permissions/docs/architecture.md)
- [Permission management algorithms (pseudocode)](managed-identity-permissions/docs/pseudocode.md)

## Technologies

PowerShell | Ansible | AWX | PRTG | HashiCorp Vault | Azure | Azure Automation | Azure Arc | Active Directory | Microsoft Graph | REST APIs | MECM | Intune

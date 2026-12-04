# CMDB-Driven Infrastructure Synchronization

## Overview

PowerShell-based automation that uses CMDB configuration items and relationships to derive and reconcile configuration across enterprise infrastructure management platforms.

## Key Features

- Relationship-based infrastructure configuration.
- Modified-date filtering and targeted CI execution.
- Execution-scoped API caching and rate limiting.
- Active Directory organizational unit and Azure resource group creation.
- Configuration Manager collection and membership reconciliation.
- Security platform asset identification and tagging.
- Independent maintenance window synchronization.
- Diagnostic execution and structured error reporting.

## Operational Impact

Execution-scoped API caching and relationship-based processing reduce synchronization runtime from approximately 45 minutes to 3–5 minutes, an approximately 89–93% reduction.

## Architecture

![CMDB-Driven Infrastructure Synchronization](docs/architecture_updated.drawio.png)

- [Architecture documentation](docs/architecture.md)
- [Synchronization algorithm (pseudocode)](docs/pseudocode.md)
- [Editable architecture diagram](docs/architecture_updated.drawio)
- [API caching diagram](docs/api-caching_.drawio.png)

## Technologies

- PowerShell 7
- Azure Automation
- TeamDynamix CMDB
- Active Directory and Group Policy
- Microsoft Azure
- Microsoft Configuration Manager (MECM)
- Microsoft Defender for Endpoint
- Rapid7 Nexpose
- HashiCorp Vault
- REST APIs

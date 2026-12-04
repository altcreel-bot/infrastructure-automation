# Azure Arc Lifecycle Automation

## Overview

An Ansible-based automation solution for Azure Arc agent lifecycle management and CMDB-driven resource group alignment across enterprise Windows Server infrastructure.

The automation evaluates agent installation, service health and registration state to determine the appropriate onboarding, configuration or resource migration workflow.

## Key Features

- CMDB-driven resource group determination.
- Automated agent installation and onboarding.
- HIMDS service configuration and recovery settings.
- Non-destructive agent recovery and disconnected resource assessment.
- Controlled single-host reinstallation of unregistered agents.
- State-based workflow selection.
- Secure credential retrieval through HashiCorp Vault.
- Azure resource group creation and migration.
- Non-destructive validation-only execution.
- Migration eligibility and post-migration resource, extension and local agent registration verification.
- Native Ansible change and failure reporting.

## Architecture

![Azure Arc Lifecycle Automation](docs/azure-arc-architecture_.drawio.png)

- [Architecture documentation](docs/architecture.md)
- [Lifecycle algorithms (pseudocode)](docs/pseudocode.md)
- [Editable architecture diagram](docs/azure-arc-architecture_.drawio)

## Technologies

- Ansible / AWX
- PowerShell
- Azure Arc
- Azure Resource Manager
- Microsoft Entra ID
- HashiCorp Vault
- TeamDynamix CMDB
- REST APIs
- Windows Server
 

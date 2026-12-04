# Managed Identity Permission Management

## Overview

A consolidated Azure Automation runbook design for auditing and granting Microsoft Graph application permissions to managed identities in Microsoft Entra ID. A parameterized execution mode separates read-only reporting from additive permission provisioning while sharing authentication, directory discovery and input validation.

The design builds on two existing PowerShell runbooks and incorporates additional identity validation, assignment safeguards and verification.

## Key Features

- Explicit `Audit` and `Set` execution modes.
- Managed identity authentication and shared directory discovery.
- Normalized, deduplicated batch inputs for identities and permissions.
- Exact, unambiguous managed identity resolution.
- Dynamic lookup of Microsoft Graph application roles.
- Read-only auditing scoped to Graph resource assignments.
- Additive provisioning of enabled application permissions, with existing-grant checks and post-assignment verification.
- Structured per-target results and error reporting.

## Architecture

![Managed identity permission management](docs/permission-architecture.drawio.png)

- [Architecture documentation](docs/architecture.md)
- [Permission management algorithms (pseudocode)](docs/pseudocode.md)
- [Editable architecture diagram](docs/permission-architecture.drawio)

## Technologies

- PowerShell
- Azure Automation
- Microsoft Entra ID
- Microsoft Graph PowerShell SDK
- Managed identities

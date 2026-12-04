# System Architecture

## Overview

This solution uses a Configuration Management Database (CMDB) as the authoritative source for infrastructure configuration across multiple enterprise management platforms. It is designed to reduce manual administration, maintain configuration consistency across management platforms, and improve operational reliability.

A PowerShell 7 runbook hosted in Azure Automation retrieves configuration items (CIs) and their relationships through the TeamDynamix REST API, derives the desired infrastructure configuration, and reconciles downstream management systems.

## Architecture Diagram

![CMDB-Driven Infrastructure Synchronization](architecture.png)

[Editable architecture diagram](architecture.drawio)

## Platform Integrations

- **TeamDynamix:** Configuration items and relationship data.
- **Active Directory and Group Policy:** Organizational structure and policy targeting.
- **Microsoft Azure:** Resource group management.
- **Microsoft Configuration Manager:** Device collections, deployment targeting and maintenance windows.
- **Microsoft Defender for Endpoint:** Device tagging.
- **Rapid7 Nexpose:** Asset tagging.

## Design Considerations

- Relationship-based infrastructure configuration.
- Scoped execution through modified-date filtering or targeted CI selection.
- Independently scoped maintenance window synchronization.
- Non-destructive diagnostic execution.
- Structured logging and execution status reporting.

### API Retrieval and Caching

The synchronization engine uses execution-scoped, in-memory caching for configuration item records and relationship data. Separate hash tables store normalized API responses, allowing previously retrieved data to be reused throughout relationship traversal and configuration processing.

Combined with early relationship scoping, this approach minimizes redundant API requests, reduces the impact of API rate limiting, and improves execution performance while maintaining fresh data between synchronization runs.


# System Architecture

## Overview

This solution uses a Configuration Management Database (CMDB) as the authoritative source for infrastructure configuration across multiple enterprise management platforms. It is designed to reduce manual administration, maintain configuration consistency across management platforms, and improve operational reliability.

A PowerShell 7 runbook hosted in Azure Automation retrieves configuration items (CIs) and their relationships through the TeamDynamix REST API, derives the desired infrastructure configuration, and reconciles downstream management systems.

## Architecture Diagram

![CMDB-Driven Infrastructure Synchronization](architecture_updated.drawio.png)

[Editable Draw.io diagram](architecture_updated.drawio) · [Synchronization algorithm (pseudocode)](pseudocode.md)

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
- Execution-scoped API response caching.
- Independently scoped maintenance window synchronization.
- Non-destructive diagnostic execution.
- Structured logging and execution status reporting.

### API Retrieval and Caching

The synchronization engine uses execution-scoped, in-memory caching for configuration item records and relationship data. Two separate PowerShell hash tables maintain cached data:

- **Relationship cache:** Stores normalized CI relationship records, indexed by CI ID.
- **Full CI cache:** Stores complete CI records with normalized attributes, indexed by CI type and ID.

Before issuing a REST API request, the engine checks the appropriate cache. Cached data is returned directly when available. Otherwise, a rate-limited API request is issued, and the retrieved data is normalized and cached for subsequent use.

![API Retrieval and Caching](api-caching_.drawio.png)

[Editable Draw.io diagram](api-caching.drawio)

Combined with early relationship scoping, this approach minimizes redundant API requests, reduces the impact of API rate limiting, and improves execution performance.

Caches are initialized for each execution and are not persisted between synchronization runs. Failed full CI retrievals are not cached, allowing subsequent retrieval attempts.

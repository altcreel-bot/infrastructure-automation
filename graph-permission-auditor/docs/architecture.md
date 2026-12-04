# System Architecture

## Overview

The consolidated runbook design brings permission auditing and additive provisioning into a single Azure Automation interface. Both execution modes share input normalization, authentication, service principal discovery and role resolution. Only the `Set` mode permits directory writes.

The architecture represents a proposed consolidation of two existing runbooks, including strengthened safeguards. The consolidated implementation has not been deployed or runtime-tested.

## Architecture Diagram

![Managed identity permission management](permission-architecture.drawio.png)

[Editable Draw.io diagram](permission-architecture.drawio) · [Permission management algorithms (pseudocode)](pseudocode.md)

## Platform Integrations

| Platform | Responsibility |
|---|---|
| Azure Automation | Parameterized runbook execution, access control and job output. |
| Managed identity | Shared noninteractive authentication to Microsoft Graph. |
| Microsoft Graph PowerShell SDK | Directory discovery, assignment enumeration, creation and verification. |
| Microsoft Entra ID | Target managed identity service principals, Graph application role definitions and grants. |

## Runbook Interface

| Parameter | Purpose |
|---|---|
| `Mode` | `Audit` or `Set`; defaults to `Audit`. Invalid modes are rejected. |
| `ManagedIdentityNames` | Required delimited list of managed identity display names. |
| `Permissions` | Required for `Set`; rejected in `Audit` to avoid ambiguous requests. Contains Graph application permission names. |

The interface accepts comma-, semicolon- or newline-separated inputs, trims whitespace, removes empty values and deduplicates names. Mode-specific validation occurs before any write operation.

## Permission Model

A Graph application permission is an application role assignment between the target service principal (principal), the tenant's Microsoft Graph service principal (resource) and a Graph application role (permission). The runbook resolves roles dynamically from the directory and indexes them by role ID and permission name, avoiding static mappings and repeated nested searches.

## Shared Discovery and Validation

1. Validate execution mode and normalize inputs.
2. Authenticate with the Azure Automation managed identity.
3. Retrieve the Microsoft Graph service principal and build role lookup tables.
4. Resolve each requested target by exact display name and require a unique service principal of type `ManagedIdentity`. Reject missing, ambiguous or non-managed-identity targets.
5. In `Set` mode, validate all requested permissions before issuing grants. Require a unique, enabled Graph application role that allows the `Application` member type. Invalid requests or unresolved targets prevent the batch from beginning.

## Audit Mode

Retrieve all role assignments for each resolved target and retain only assignments whose resource ID identifies Microsoft Graph. Resolve role IDs to names, report sorted unique permissions, and flag any assignment with an unrecognized role ID for investigation. Audit includes existing grants even if their role definition is disabled. Missing or invalid targets are reported without preventing inspection of other valid targets; the final result identifies incomplete audits.

Audit mode performs no permission writes.

## Set Mode

For each validated target, retrieve existing Graph assignments and compare requested role IDs against the current grant set. Skip existing grants and create only missing assignments. Update the in-memory grant set after each successful creation, avoiding duplicates within the execution. If creation reports a possible concurrent duplicate, re-read the target's assignments and accept the existing grant only if it can be verified.

After provisioning, re-read the target's Graph assignments with bounded retries and require every requested role to be present. Report new grants, existing grants, verification failures and partial completion. API errors and unverified grants are surfaced as failures rather than reported as successful provisioning.

The workflow is additive: it does not revoke permissions, replace existing grants or roll back successful assignments after a later failure. Preflight validation reduces avoidable partial changes, but the operation is not transactional.

## Required Graph Permissions

| Mode | Application permissions required by the operations |
|---|---|
| Audit | `Application.Read.All` |
| Set | `Application.Read.All`, `AppRoleAssignment.ReadWrite.All` |

The design uses a single execution identity with the combined permissions. Audit mode is read-only by control flow, not by the identity's authorization: the identity retains grant capability in either mode. Consequently, restrict permission to start or edit the combined runbook to operators authorized to grant application roles. Azure Automation job submission permissions alone do not provide a mode-specific security boundary. Microsoft Graph application permissions are distinct from Azure resource RBAC.

Microsoft references: [Read application role assignments](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-list-approleassignments?view=graph-rest-1.0) · [Grant application role assignments](https://learn.microsoft.com/en-us/graph/api/serviceprincipal-post-approleassignments?view=graph-rest-1.0).

## Operational Reporting

The runbook emits structured per-target results including mode, identity resolution, permission names, assignment outcome and verification status. Missing or ambiguous identities, invalid permissions and API failures are explicitly reported. Incomplete audits and failed provisioning result in unsuccessful runbook status. The Graph session is disconnected during cleanup without masking the original failure.

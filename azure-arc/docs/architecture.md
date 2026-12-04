# System Architecture

## Overview

This solution automates Azure Arc agent lifecycle management and resource group alignment across enterprise Windows Server infrastructure using Ansible and AWX.

The automation uses CMDB relationships to determine the desired Azure resource group, evaluates the current agent installation and registration state, and selects the appropriate onboarding, recovery or migration workflow.

## Architecture Diagram

![Azure Arc Lifecycle Automation](azure-arc-architecture_.drawio.png)

[Editable Draw.io diagram](azure-arc-architecture_.drawio) · [Lifecycle algorithms (pseudocode)](pseudocode.md)

## Platform Integrations

- **TeamDynamix CMDB:** Service relationships and resource group determination.
- **Ansible AWX:** Inventory management, workflow execution and operational reporting.
- **HashiCorp Vault:** Secure retrieval of service principal credentials.
- **Microsoft Entra ID:** Service principal authentication.
- **Azure Resource Manager:** Resource group management, migration validation and execution.
- **Azure Connected Machine Agent:** Local agent configuration, registration and status assessment.
- **Windows Server:** Agent installation, service management and recovery configuration.

## Azure Permissions

The automation authenticates using a Microsoft Entra service principal. Azure RBAC permissions should be scoped to the resources and operations required by the enabled workflows.

| Capability | Required access |
|---|---|
| Resource discovery and verification | Read resource groups, Azure Arc machine resources and machine extensions in the relevant source and destination scopes. |
| Agent onboarding | Azure Connected Machine Onboarding role at the intended resource group; read access to the Arc Private Link Scope when used. |
| Resource group creation | Resource group write permission at subscription scope when the automation must create missing groups. |
| Move validation | Permission to validate resource moves at the source resource group. |
| Resource migration | Move permission at the source resource group and resource group write permission at the destination. |
| Asynchronous operation monitoring | Read access to the applicable Azure Resource Manager operation status endpoints. |

Grant only the permissions required for authorized workflows, using scoped built-in or custom roles. Validation requires inspection and move-validation permissions but does not require executing a move. Local agent installation, service management and status inspection are governed separately by Windows permissions.

The table describes capabilities rather than a complete deployable RBAC role definition. Actual assignments depend on resource scope and connectivity configuration.

Microsoft references: [Arc onboarding permissions](https://learn.microsoft.com/en-us/azure/azure-arc/servers/onboard-service-principal), [agent prerequisites](https://learn.microsoft.com/en-us/azure/azure-arc/servers/prerequisites), [resource move permissions](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription), [Azure RBAC management permissions](https://learn.microsoft.com/en-us/azure/role-based-access-control/permissions/management-and-governance).

## Design Considerations

- CMDB-driven resource group determination.
- State-based workflow selection.
- Conditional agent installation and onboarding.
- Automated HIMDS service configuration and recovery.
- Non-destructive recovery and disconnected resource assessment.
- Controlled single-host reinstallation of unregistered agents.
- Centralized credential management.
- Non-destructive validation-only execution.
- Explicit authorization for resource migration.
- Asynchronous Azure operation monitoring.
- Post-migration cloud resource, extension and local agent registration verification.
- Native Ansible change and failure reporting.

### Agent Lifecycle Management

The automation evaluates the installation and registration state of the Azure Connected Machine Agent to determine the appropriate workflow.

Missing agents are installed when changes are authorized. Existing agents are assessed for connectivity and registration status, and HIMDS service recovery settings are configured to improve operational reliability.

Machines without an existing registration are onboarded to Azure Arc. Machines with a valid existing registration are evaluated for resource group alignment when migration or validation is requested. Unreadable or ambiguous registration states prevent automated onboarding or migration.

### Agent Recovery and Reinstallation

When authorized, recovery attempts restore service health and reassess registration without deleting the cloud resource or resetting the local registration. Persistently disconnected registered machines are assessed for connectivity and cloud resource state. Eligible recovery candidates are reported through AWX, and their existing registrations are preserved.

Agent reinstallation requires explicit authorization, single-host execution and confirmation that no existing resource registration is retained. After removal, the normal installation and onboarding workflow resumes, unless a reboot is required.

### Resource Group Migration

The desired resource group is derived from CMDB service relationships and compared against the machine's existing Azure resource group.

The migration workflow:

1. Verifies the existing Azure Arc registration and subscription.
2. Checks the destination resource group and creates it when necessary and authorized.
3. Evaluates source and destination resources to determine whether migration is required.
4. Validates migration eligibility through Azure Resource Manager.
5. Executes the resource move when explicitly authorized.
6. Monitors asynchronous Azure operations through completion.
7. Confirms that the destination resource exists, the source resource is absent and the destination extension inventory matches the original extension names.
8. Retries read-only local agent status checks until the agent reports Connected and its tenant, subscription, resource group and full resource ID match the expected destination.
9. Reports migration success only after these verification checks pass.

Machines already aligned with their desired resource group do not require migration.

If local registration verification fails after a successful Azure move, the workflow reports the completed cloud migration separately from the failed local verification and requires manual investigation. It does not automatically roll back, disconnect or re-register the machine. The local verification enhancement has not yet been validated in a live migration.

### Operational Safeguards

Validation-only execution allows administrators to assess existing registrations and migration eligibility without modifying local agent configuration or Azure resources.

Resource migration requires explicit authorization. Assertions and state validation prevent unintended re-registration, migration of ambiguous resources, and operations against unexpected subscriptions.

Task results, configuration changes and failures are reported through native Ansible and AWX execution logging.



\# System Architecture



\## Overview



This solution automates Azure Arc agent lifecycle management and resource group alignment across enterprise Windows Server infrastructure using Ansible and AWX.



The automation uses CMDB relationships to determine the desired Azure resource group, evaluates the current agent installation and registration state, and selects the appropriate onboarding or migration workflow.



\## Architecture Diagram



!\[Azure Arc Lifecycle Automation](azure-arc-architecture.drawio.png)



\[Editable Draw.io diagram](azure-arc-architecture.drawio)



\## Platform Integrations



\- \*\*TeamDynamix CMDB:\*\* Service relationships and resource group determination.

\- \*\*Ansible AWX:\*\* Inventory management, workflow execution and operational reporting.

\- \*\*HashiCorp Vault:\*\* Secure retrieval of service principal credentials.

\- \*\*Microsoft Entra ID:\*\* Service principal authentication.

\- \*\*Azure Resource Manager:\*\* Resource group management, migration validation and execution.

\- \*\*Azure Connected Machine Agent:\*\* Local agent configuration, registration and status assessment.

\- \*\*Windows Server:\*\* Agent installation, service management and recovery configuration.



\## Design Considerations



\- CMDB-driven resource group determination.

\- State-based workflow selection.

\- Conditional agent installation and onboarding.

\- Automated HIMDS service configuration and recovery.

\- Centralized credential management.

\- Non-destructive validation-only execution.

\- Explicit authorization for resource migration.

\- Asynchronous Azure operation monitoring.

\- Post-migration verification.

\- Native Ansible change and failure reporting.



\### Agent Lifecycle Management



The automation evaluates the installation and registration state of the Azure Connected Machine Agent to determine the appropriate workflow.



Missing agents are installed when changes are authorized. Existing agents are assessed for connectivity and registration status, and HIMDS service recovery settings are configured to improve operational reliability.



Machines without an existing registration are onboarded to Azure Arc. Machines with a valid existing registration are evaluated for resource group alignment when migration or validation is requested. Unreadable or ambiguous registration states prevent automated onboarding or migration.



\### Resource Group Migration



The desired resource group is derived from CMDB service relationships and compared against the machine's existing Azure resource group.



The migration workflow:



1\. Verifies the existing Azure Arc registration and subscription.

2\. Checks the destination resource group and creates it when necessary and authorized.

3\. Evaluates source and destination resources to determine whether migration is required.

4\. Validates migration eligibility through Azure Resource Manager.

5\. Executes the resource move when explicitly authorized.

6\. Monitors asynchronous Azure operations through completion.

7\. Verifies the destination resource and local agent registration.



Machines already aligned with their desired resource group do not require migration.



\### Operational Safeguards



Validation-only execution allows administrators to assess existing registrations and migration eligibility without modifying local agent configuration or Azure resources.



Resource migration requires explicit authorization. Assertions and state validation prevent unintended re-registration, migration of ambiguous resources, and operations against unexpected subscriptions.



Task results, configuration changes and failures are reported through native Ansible and AWX execution logging.




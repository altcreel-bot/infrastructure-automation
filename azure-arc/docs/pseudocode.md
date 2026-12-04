# Azure Arc Lifecycle Algorithms

Language-independent pseudocode describing the agent lifecycle, recovery and resource group alignment workflows.

## Execution Controls

The role defaults to validation-only mode. Execution requires explicit authorization for onboarding, service maintenance, recovery or migration. The calling playbook enables these operations and processes hosts serially.

```text
PROCEDURE ManageAzureArc
    Require validation mode or an authorized operation
    Reject destructive resource recreation

    IF cloud registration or recovery operations are requested
        Resolve desired resource group from CMDB
    END IF

    Inspect agent installation and existing registration

    IF cloud operations are requested
        Authenticate to Azure Resource Manager
    END IF

    IF installed AND recovery is authorized AND NOT validation-only
        Assess and recover agent health
    END IF

    Validate existing registration before cloud operations

    IF agent is missing AND onboarding is authorized AND NOT validation-only
        Install agent
    END IF

    Recheck installation
    IF agent is missing
        Report missing agent
        Fail if installation was authorized
        Return
    END IF

    IF service maintenance is authorized OR service configuration is needed for onboarding
        Configure service when not in validation-only mode
    END IF

    Read and validate current registration

    IF registration is disconnected and retained pending recovery
        Report deferred recovery
        Do not onboard or migrate
    ELSE IF agent is unregistered AND validation or onboarding is requested
        Validate or onboard machine
    ELSE IF agent is connected AND validation or migration is requested
        Validate or migrate resource
    ELSE
        Report applicable maintenance or skipped operation
    END IF
END PROCEDURE
```

## CMDB Resource Group Resolution

```text
FUNCTION ResolveDesiredResourceGroup
    Require upstream application relationships
    Collect service identifiers from upstream service offerings
    Normalize, deduplicate and sort identifiers
    Require at least one valid identifier

    IF multiple identifiers exist
        Report deterministic selection
    END IF

    Return resource group derived from first sorted identifier
END FUNCTION
```

## Authentication

```text
PROCEDURE Authenticate
    Retrieve application credentials from secure credential store
    Validate credential structure
    Request Azure Resource Manager access token from identity provider
    Retain token for authorized API operations
    Suppress sensitive authentication output
END PROCEDURE
```

## Installation and Service Configuration

```text
PROCEDURE InstallAgent
    IF agent executable is absent
        Download official installer
        Install agent package
        Remove temporary installer
    END IF
    Require agent executable to exist
END PROCEDURE

PROCEDURE ConfigureService
    Ensure HIMDS is configured for automatic startup
    Ensure service is running
    Configure restart actions and failure counter reset
    Enable recovery actions for non-crash failures
END PROCEDURE
```

## Registration State Validation

```text
PROCEDURE ValidateRegistration
    Require readable agent status for registration operations

    ACCEPT connected state with resource identity
    ACCEPT disconnected state without resource identity
    ACCEPT deferred recovery only for a retained disconnected registration

    Reject other inconsistent or ambiguous registration states
    After recovery, require any deferred registration to retain its original identity
END PROCEDURE
```

## Onboarding

```text
PROCEDURE ValidateOrOnboard
    Verify prerequisites and read current registration
    Reject an existing registration in an unexpected subscription
    Reject inconsistent or disconnected existing registrations

    IF already connected
        Report existing registration
        Return
    END IF

    Check destination resource group
    Report onboarding plan and authorization

    IF validation-only OR onboarding is not authorized
        Return
    END IF

    Create destination resource group if missing
    Register agent using approved private connectivity configuration
    Read agent status
    Require connected status, expected subscription and resource group
END PROCEDURE
```

## Non-Destructive Recovery

```text
PROCEDURE AssessAndRecoverAgent
    IF registration is unreadable, inconsistent or disconnected while registered
        Restart HIMDS
        Allow services to recover
        Read registration again
        Require readable status
    END IF

    IF agent remains disconnected with existing resource identity
        Verify subscription and machine identity
        Check network and private connectivity
        Retrieve cloud resource status
        Determine disconnection duration when available

        Mark recovery as deferred

        IF connectivity checks succeed
           AND cloud provider is not Azure
           AND (resource is missing OR sufficiently stale and disconnected)
            Record candidate for further recovery assessment in AWX
        END IF

        Preserve existing registration
        Report assessment results
    END IF
END PROCEDURE
```

The recovery assessment never deletes the cloud resource or resets the local registration. Candidate reporting does not perform resource recreation.

## Controlled Agent Reinstallation

```text
PROCEDURE ReinstallUnregisteredAgent
    Require explicit reinstall request and single-host scope
    Require onboarding authorization and execution mode
    Resolve desired resource group and authenticate
    Require existing agent installation

    Read current registration
    Require disconnected state without resource identity
    Identify exactly one installed agent package
    Uninstall agent

    IF reboot is required
        Stop and require reboot before proceeding
    END IF

    Verify agent executable is absent
    Continue normal lifecycle workflow for installation and onboarding
END PROCEDURE
```

## Resource Group Migration

```text
PROCEDURE ValidateOrMigrate
    Require validation mode or explicit migration authorization
    Read local registration
    Require connected state and complete Azure Arc identity
    Verify expected subscription

    Derive source and destination resource identities
    Check destination resource group

    IF destination group is missing
        IF validation-only
            Report missing prerequisite and fail
        ELSE
            Create destination group
        END IF
    END IF

    Inspect source and destination resources

    IF source and destination identities match AND resource exists
        Report already aligned
        Return
    END IF

    Require existing source and absent destination
    Reject ambiguous or missing resources

    Capture complete source extension inventory

    Submit move validation
    Retry only transient resource-move conflicts
    Poll accepted asynchronous validation to completion
    Require successful validation

    IF validation-only
        Report validation success
        Return
    END IF

    Submit validated resource move
    Retry only rejected transient conflicts
    Do not resubmit an accepted operation
    Poll asynchronous move to completion
    Require successful move

    Verify resource exists at destination
    Verify resource no longer exists at source
    Verify complete destination extension inventory
        matches original extension names

    VerifyLocalRegistration(expected destination identity)
    Report verified migration
END PROCEDURE
```

### Post-Migration Local Agent Verification

```text
PROCEDURE VerifyLocalRegistration(expected destination identity)
    Repeat read-only agent status inspection with a bounded retry interval

        IF status is readable AND agent is connected
           AND tenant and subscription match expected values
           AND resource group and full resource ID match destination
            Return verification success
        END IF

        Retry temporary command failures, unreadable responses
            and registration state mismatches

    Until verification succeeds or retry budget is exhausted

    IF verification did not succeed
        Report Azure migration succeeded but local registration is unverified
        Fail task and require manual investigation
        Do not roll back, disconnect or re-register
    END IF
END PROCEDURE
```

This check runs only after an executed migration and successful cloud-side resource and extension verification. It reports no configuration change. The verification logic has been added to the implementation but has not yet been validated in a live migration.

## Operational Reporting

Inspection tasks report no configuration change. Authorized changes and failures are reported through native Ansible task results and AWX execution logs. Recovery candidates are aggregated in AWX job statistics for subsequent assessment.

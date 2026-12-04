# Permission Management Algorithms

Language-independent pseudocode for managed identity permission auditing and additive provisioning.

## Runbook Entry Point

```text
PROCEDURE ManageIdentityPermissions(mode = Audit, identityInput, permissionInput)
    Require mode to be Audit or Set
    identities = NormalizeList(identityInput)
    Require at least one identity

    IF mode is Set
        requestedNames = NormalizeList(permissionInput)
        Require at least one permission
    ELSE
        Reject nonempty permission input
    END IF

    TRY
        Authenticate to Microsoft Graph using managed identity
        graphResource, rolesByID, rolesByName = DiscoverGraphRoles()
        targets, resolutionErrors = ResolveTargets(identities)
        Record resolution errors

        IF mode is Audit
            FOR EACH valid target
                AuditPermissions(target, graphResource, rolesByID)
            END FOR
            Fail if any target audit was incomplete
        ELSE
            requestedRoles = ValidateRequestedRoles(requestedNames, rolesByName)
            Require all targets and requested roles to be valid before writing

            FOR EACH target
                GrantPermissions(target, graphResource, requestedRoles)
            END FOR
        END IF
    ON ERROR
        Record failure and any completed operations
        Fail runbook
    FINALLY
        Report accumulated per-target outcomes
        Disconnect from Graph without masking original failure
    END TRY
END PROCEDURE
```

## Input Normalization

```text
FUNCTION NormalizeList(input)
    Split input on commas, semicolons and line breaks
    Trim values and discard empty entries
    Deduplicate using case-insensitive comparison
    Return normalized list
END FUNCTION
```

## Graph Role Discovery

```text
FUNCTION DiscoverGraphRoles
    Locate Microsoft Graph service principal using known application identity
    Require exactly one result
    Read application role definitions
    Index roles by ID
    Index named roles by permission name, retaining ambiguous matches
    Return Graph service principal ID and role indexes
END FUNCTION
```

## Managed Identity Resolution

```text
FUNCTION ResolveTargets(names)
    targets = empty list
    errors = empty list

    FOR EACH name IN names
        Escape name for directory query
        Retrieve all exact display-name matches

        IF no matches
            Record missing identity
        ELSE IF multiple matches
            Record ambiguous identity
        ELSE IF matching principal type is not ManagedIdentity
            Record invalid principal type
        ELSE
            Add unique service principal ID to targets
        END IF
    END FOR

    Return targets and errors
END FUNCTION
```

## Graph Assignment Discovery

```text
FUNCTION ReadGraphAssignments(target, graphResource)
    Retrieve all application role assignments, including paginated results
    Retain only assignments whose resource ID equals graphResource
    Return assignments indexed by role ID
END FUNCTION
```

## Audit Mode

```text
PROCEDURE AuditPermissions(target, graphResource, rolesByID)
    assignments = ReadGraphAssignments(target, graphResource)
    permissions = empty list

    FOR EACH assignment
        IF role ID resolves to a named Graph role
            Add permission name to permissions
        ELSE
            Record unrecognized Graph role ID for investigation
        END IF
    END FOR

    Report sorted unique permission names and unresolved role IDs
    IF assignments is empty
        Report no Graph application roles assigned
    END IF
END PROCEDURE
```

Audit reports existing grants without filtering out disabled role definitions and never creates or removes an assignment.

## Requested Permission Validation

```text
FUNCTION ValidateRequestedRoles(names, rolesByName)
    roles = empty set
    errors = empty list

    FOR EACH name IN names
        Lookup matching Graph role definitions
        IF role is missing or ambiguous
            Record invalid permission
        ELSE IF role is disabled OR does not allow Application member type
            Record ineligible permission
        ELSE
            Add unique role ID to roles
        END IF
    END FOR

    Report all invalid requests
    Require no validation errors and at least one eligible role
    Return roles
END FUNCTION
```

## Set Mode: Additive Provisioning

```text
PROCEDURE GrantPermissions(target, graphResource, requestedRoles)
    existing = ReadGraphAssignments(target, graphResource)

    FOR EACH requestedRole IN requestedRoles
        IF existing contains requestedRole ID
            Record already assigned
            Continue to next role
        END IF

        TRY
            Create application role assignment
                Principal = target service principal ID
                Resource = graphResource
                Role = requestedRole ID
            Add role ID to existing grant set
            Record creation accepted
        ON POSSIBLE CONCURRENT DUPLICATE
            Refresh existing Graph assignments
            IF requested role is present
                Record existing grant verified
            ELSE
                Fail assignment
            END IF
        END TRY
    END FOR

    VerifyRequestedAssignments(target, graphResource, requestedRoles)
    Record verified provisioning result
END PROCEDURE
```

Only missing grants are added. An accepted creation request is not treated as final verification. Existing permissions are preserved, and completed grants are not rolled back after later failures.

## Post-Assignment Verification

```text
PROCEDURE VerifyRequestedAssignments(target, graphResource, requestedRoles)
    Repeat within bounded retry budget
        actual = ReadGraphAssignments(target, graphResource)
        missing = requestedRoles absent from actual
        IF missing is empty
            Report verified grants
            Return
        END IF
        Wait before next attempt
    Until retry budget is exhausted

    Report missing or unverified grants
    Fail provisioning and preserve completed assignments
END PROCEDURE
```

## Operational Reporting

Return per-target outcomes that distinguish identity resolution, audit results, existing grants, accepted creations and verified assignments. Surface API errors and incomplete results as runbook failures. Preserve completed-operation records for investigation. The shared execution identity has write capability, but the audit branch never invokes provisioning functions.

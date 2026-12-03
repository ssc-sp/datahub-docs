# Workspace Role Expiry

This document describes the proposed expiry workflow for workspace role assignments in `UserRoleLinks`. Each workspace has an expiry date. That date is the default expiry for Collaborator and GoC-user assignments.

The expiry applies to each workspace-role assignment, not to the user's global identity or to the workspace itself.

## Scope

### Roles excluded from expiry

A role assignment does not expire when its `RoleId` is:

- `WorkspaceLead` (`2`)
- `Admin` (`3`)

These roles retain their existing access until they are explicitly changed or removed.

### Roles subject to expiry

The following active workspace roles expire:

- `Collaborator` (`4`)
- `Guest` (`5`)
- External `Web Application Access` (`7`)
- External `Storage` (`8`)
- External `Web Application and Storage` (`9`)

`Removed` (`1`) and `DisabledUser` (`6`) are already non-access roles. They should not create or maintain an active expiry.

Collaborator (`4`) and GoC-user assignments (including `Guest` (`5`)) use the workspace expiry date as their default role expiry. A workspace lead or admin may select an earlier date, but not a later one. Other expiring roles continue to use an explicitly selected expiry.

### Access types not represented by a workspace role

DataHub administrator elevated access and approver, CBR owner, and support roles are outside this `UserRoleLinks` expiry mechanism. They are not workspace-role assignments and must not be changed by the workspace role expiry job.

## Data Model

Each workspace must have an expiry date:

| Property | C# Type | Notes |
|---|---|---|
| `WorkspaceExpiryDate` | `DateTimeOffset` | Required workspace expiry; stored and compared in UTC |

Add an expiry field to `UserRoleLinks`:

| Property | C# Type | Notes |
|---|---|---|
| `RoleExpiryDate` | `DateTimeOffset?` | Access expiry for the workspace-role assignment |

The active assignment field should use `DateTimeOffset` and UTC for timezone-safe comparisons. The existing `Approved_DT` remains the role-assignment or approval timestamp and is not automatically equivalent to the expiry.

The user or system that changed the role or expiry, the change timestamp, and the reason must not be stored on `UserRoleLinks`. They belong in the append-only `UserRoleLinkAudit` table described below.

Use `null` for:

- `WorkspaceLead`
- `Admin`
- `Removed`
- `DisabledUser`

For an expiring role, `RoleExpiryDate` must be in the future when the assignment is created or renewed. For Collaborator and GoC-user assignments, the default `RoleExpiryDate` is the workspace's `WorkspaceExpiryDate`; an explicitly selected earlier date is allowed. No role expiry may be later than the workspace expiry.

If the role is changed to `WorkspaceLead` or `Admin`, clear `RoleExpiryDate`. When a role is changed to an expiring role, apply the default and override rules for the new role and user type.

## Expiry Selection Policy

Collaborator and GoC-user assignments use the workspace expiry date as their default; managers may choose an earlier expiry for an individual assignment. This workspace date may be more than one year in the future.

For Collaborator and GoC-user assignments:

- Prepopulate the expiry with `WorkspaceExpiryDate` when assigning or renewing the role.
- Allow a workspace lead or admin to choose an earlier date; it must be in the future.
- Do not allow an assignment expiry later than `WorkspaceExpiryDate`.
- When the workspace expiry changes, update assignments still using the previous workspace expiry to the new date. Preserve earlier user-specific dates and audit each resulting role-expiry change.

For other expiring roles, a workspace lead or admin selects the expiry date when assigning or renewing. It must be in the future, no more than one year from the assignment or renewal, and no later than `WorkspaceExpiryDate`.

The assignment and renewal UIs must clearly show the workspace expiry used as the default. The authorization and audit logic must use the resulting `RoleExpiryDate`.

## Assignment Workflow

```mermaid
sequenceDiagram
    actor Owner as Workspace Lead/Admin
    participant UI as Workspace User UI
    participant Portal as FSDH Portal
    participant DB as FSDH Database

    Owner->>UI: Add or update workspace role
    UI->>Portal: Submit user, workspace, role, and optional expiry override
    Portal->>DB: Load existing UserRoleLinks row
    Portal->>DB: Load WorkspaceExpiryDate
    alt Role is Workspace Lead or Admin
        Portal->>DB: Clear RoleExpiryDate and expiry audit fields
    else Role is an active expiring role
        Portal->>Portal: Apply workspace default for Collaborator/GoC user, then validate expiry
        Portal->>DB: Set RoleExpiryDate
    else Role is Removed or Disabled
        Portal->>DB: Set non-access role and clear expiry
    end
    Portal->>DB: Save role assignment
    Portal->>DB: Recompute external user's latest workspace role expiry
    Portal-->>Owner: Confirm assignment
```

The assignment UI should default Collaborator and GoC-user assignments to `WorkspaceExpiryDate` and allow an earlier user-specific expiry. For other expiring roles, it should require an explicitly selected expiry. Do not inherit `Approved_DT`. Every selected or defaulted expiry must be future-dated and no later than the workspace expiry; other expiring roles are also subject to the one-year maximum.

Workspace leads and admins may still manage the assignment, but the system must prevent them from entering or changing an expiry for their own exempt role.

## Renewal Workflow

A workspace lead or admin renews an expiring role before or after it expires.

```mermaid
sequenceDiagram
    actor Manager as Workspace Lead/Admin
    participant Portal as FSDH Portal
    participant DB as FSDH Database
    participant Email as Email Notification Service

    Manager->>Portal: Open expired or expiring assignment
    Portal->>DB: Load UserRoleLinks and current role
    Manager->>Portal: Confirm workspace default or select earlier expiry
    Portal->>Portal: Validate role is not exempt, expiry is future-dated, and expiry is within policy
    Portal->>DB: Set new future RoleExpiryDate
    Portal->>DB: Recompute ExternalUser.UserExpiryDate from latest active role expiry
    Portal->>DB: Record renewal actor and timestamp
    Portal->>Email: Send renewal confirmation
    Portal-->>Manager: Confirm renewal
```

For Collaborator and GoC-user renewals, prepopulate the current workspace expiry and allow an earlier date. Renewal must not set an expiry later than the workspace expiry. For other expiring roles, retain the explicit selection and one-year maximum.

Renewal must not change an assignment to an unlimited role, create a duplicate `UserRoleLinks` row, or automatically grant a different role.

If an expired assignment is not renewed, it remains in the database for audit but is no longer active.

## Expiration on Access

Expiry is enforced whenever the assignment is used for authorization or access.

```mermaid
sequenceDiagram
    actor User as Workspace User
    participant Portal as FSDH Portal or UI
    participant DB as FSDH Database
    participant Auth as Authorization Services

    User->>Portal: Request workspace access
    Portal->>DB: Load the UserRoleLinks assignment
    Portal->>Portal: Compare RoleExpiryDate with current UTC time
    alt Assignment is active
        Portal->>Auth: Include the workspace role
        Auth-->>Portal: Authorization or UI access allowed
        Portal-->>User: Provide requested workspace access
    else Assignment is expired
        Portal->>DB: Optionally mark the assignment expired
        Portal->>DB: Recompute ExternalUser.UserExpiryDate from remaining active role expiries
        Portal->>Auth: Exclude the workspace role
        Auth-->>Portal: Authorization or UI access denied
        Portal-->>User: Display expired/renewal access state
    end
```

`UserRoleLinks.RoleExpiryDate` is the source of truth for whether the assignment is active.

Every authorization and resource-access check treats an assignment as inactive once its `RoleExpiryDate` is reached, using the current UTC time. The daily workflow below also triggers the Python resource-synchronization function to remove provisioned access from downstream resources.

When an expired assignment is encountered during access, leave the role assignment unchanged and deny access based on `UserRoleLinks.RoleExpiryDate`. Authorization must bypass stale caches so expired access is not retained beyond the next authorization check.

## Authorization Enforcement

Every authorization path that consumes `UserRoleLinks` must exclude expired assignments:

- Entra role authorization queries
- GCCF/external role authorization queries
- `RoleClaimTransformer`
- Blazor `DatahubAuthView`
- Workspace UI role checks
- Storage, Databricks, and Key Vault resource synchronization

The active-assignment predicate must be:

```text
RoleId is active
AND (RoleId is WorkspaceLead or Admin
     OR RoleExpiryDate is not null
     AND RoleExpiryDate > current UTC time)
```

For Collaborator and GoC-user assignments, the stored `RoleExpiryDate` is the workspace default or an earlier user-specific date, so checking it also enforces the workspace expiry boundary.

Authorization failures should result in no workspace role claim for the expired assignment.

DataHub administrators retain elevated access only through the existing elevated-support mechanism and must not have that access inferred from an expired role link.

## External User Global Expiry Synchronization

`ExternalUser.UserExpiryDate` represents the external user's effective global expiry. Whenever an external user's workspace roles change, the portal must recompute it from the latest expiry date across all active external-workspace roles in `UserRoleLinks`.

The synchronized value is:

```text
max(RoleExpiryDate)
for active expiring role assignments belonging to the external user's PortalUser
```

The synchronization rules are:

- Assign or renew an external role: set `ExternalUser.UserExpiryDate` to the latest future expiry across all active expiring roles.
- Change an external role to `WorkspaceLead` or `Admin`: recompute from the remaining external role expiries. Internal exempt roles do not extend or replace the external identity expiry.
- Remove or expire an external role: recompute from the remaining active expiring roles.
- If no active expiring role remains: set `ExternalUser.UserExpiryDate` to the current UTC time or another clearly defined inactive expiry value.
- If one or more active expiring roles remain: set `ExternalUser.UserExpiryDate` to the latest of those role expiry dates.

This means the external user's existing global expiry is maintained at the same value as the longest-running active workspace-role expiry. It does not reset on an unrelated role update, and an earlier role expiry cannot shorten a later role expiry while that later role remains active.

The role-link update and `ExternalUser.UserExpiryDate` update must be saved atomically. The append-only `UserRoleLinkAudit` record should also be written in the same transaction.

## Email Notifications

The notification service sends email and does not perform authorization or expire role records.

Email notifications may be sent when an expiry is newly assigned, approaching expiry, encountered as expired during a workspace access attempt, renewed, changed to an exempt role, or removed.

At minimum, an expiry email should include:

- workspace,
- role,
- expiry date,
- assigned user,
- renewal contact or action,
- and whether access is already expired.

The notification service should not send an email for every authorization check. Prefer one email per notification state or throttle repeated messages.

For external users, emails should be coordinated with the existing external invitation and global expiry workflows.

### Daily Processing of Newly Expired Roles

A daily workflow should find active expiring assignments whose `RoleExpiryDate` has passed and that have not yet been processed for that expiry date. This workflow handles downstream resource synchronization and notification; authorization must deny expired assignments immediately, independently of the workflow.

```mermaid
sequenceDiagram
    participant Scheduler as Daily Scheduler
    participant Portal as Expiry Processing Workflow
    participant DB as FSDH Database
    participant Python as Resource Synchronization Function
    participant Email as Email Notification Service

    Scheduler->>Portal: Start daily expired-role sweep
    Portal->>DB: Find newly expired active assignments
    Portal->>DB: Resolve active WorkspaceLead and Admin recipients
    Portal->>Python: Trigger resource synchronization for expired assignments
    Portal->>Email: Send a summary of expired roles to workspace leads and admins
    Portal->>DB: Record processing outcome for each assignment and expiry date
```

The workflow should:

- Compare `RoleExpiryDate` with the current UTC time and exclude exempt, removed, and disabled roles.
- Group notifications by workspace and send one summary to active workspace leads and admins.
- Include the workspace, assigned user, role, expiry date, and renewal or role-management action in the email.
- Trigger the Python resource-synchronization function for the affected assignments so downstream access is removed.
- Track notification and synchronization outcomes by assignment and expiry date. Retry failed actions without resending successful notifications or skipping incomplete resource synchronization.
- Record automatic expiry in the audit history when the role state is changed.

### Notify Workspace Leads and Admins of Upcoming Role Expiry

Workspace leads and admins should receive an email when expiring roles in their workspace are approaching expiry. This upcoming-expiry notification may run when a workspace or workspace-user management page is accessed, or when the role-expiry data is loaded; the daily workflow above handles roles that have already expired.

```mermaid
sequenceDiagram
    actor Manager as Workspace Lead or Admin
    participant Portal as FSDH Portal
    participant DB as FSDH Database
    participant Email as Email Notification Service

    Manager->>Portal: Open workspace or user-management page
    Portal->>DB: Find expiring UserRoleLinks in the workspace
    Portal->>Portal: Filter roles with RoleExpiryDate in the notification window
    Portal->>DB: Find active WorkspaceLead and Admin recipients
    Portal->>Portal: Group affected users and roles by workspace
    Portal->>Email: Send one summarized email to leads and admins
    Email-->>Manager: Deliver upcoming-expiry notification
```

The notification query should include only active assignments with an expiry in a configured notification window, such as 30, 14, and 7 days before expiry.

It should exclude:

- `WorkspaceLead` and `Admin` role assignments,
- `Removed` and `DisabledUser` assignments,
- already expired assignments,
- roles that have been renewed after the most recent notification,
- and duplicate users or workspaces.

Recipients should be active `WorkspaceLead` or `Admin` role assignments in the affected workspace. They should be resolved from `UserRoleLinks` and only include users with a valid email address.

The email should contain one summary for the workspace, for example:

| Assigned user | Role | Expiry date |
|---|---|---|
| User A | Collaborator | 2026-12-15 |
| User B | Guest | 2026-12-15 |

The email should include a workspace link to the user-management page and a renewal or role-management action.

To avoid repeated email on repeated access, record notification delivery or access the most recent notification state per workspace, role assignment, and notification window. Notifications may be throttled until either:

- the role is renewed,
- the role is removed or changed to an exempt role,
- the expiry date changes,
- or the next configured notification window is reached.

This flow sends email only as a response to workspace access or workspace-role data being viewed. It does not create a background expiry or notification job.

## Audit and History

The implementation should use a dedicated append-only `UserRoleLinkAudit` table for every change to a workspace-role assignment.

`UserRoleLinkAudit` is separate from the existing `PortalUserRoleChange` table. `PortalUserRoleChange` may remain for compatibility, but new role and expiry history should be recorded in `UserRoleLinkAudit`.

| Property | C# Type | Constraints / Notes |
|---|---|---|
| `Id` | `int` | Primary key |
| `ProjectUserId` | `int` | Foreign key or audit reference to `UserRoleLinks.ProjectUser_ID` |
| `PortalUserId` | `int` | User whose workspace role changed |
| `ProjectId` | `int` | Workspace affected by the change |
| `PreviousRoleId` | `int?` | Role before the change |
| `NewRoleId` | `int?` | Role after the change |
| `PreviousRoleExpiryDate` | `DateTimeOffset?` | Expiry before the change |
| `NewRoleExpiryDate` | `DateTimeOffset?` | Expiry after the change |
| `ChangeType` | `string` | e.g. `Assigned`, `Renewed`, `Expired`, `Removed`, `RoleChanged`, or `ExpiryChanged` |
| `Reason` | `string?` | Optional policy or business reason |
| `UpdatedByPortalUserId` | `int?` | Portal user who performed the change; null for system activity |
| `UpdatedDate` | `DateTimeOffset` | UTC date and time of the change |
| `CorrelationId` | `string?` | Optional request or workflow correlation identifier |

Audit rows must be append-only and must not be updated or deleted. All role changes and expiry changes should create one audit record atomically with the `UserRoleLinks` update.

The audit table should preserve:

- Assignment creation
- Role changes
- Expiry date changes
- Renewal
- Automatic expiry
- Manual removal
- Actor and update timestamp
- Previous and resulting role/expiry values

Use indexes for:

- `(ProjectUserId, UpdatedDate)`
- `(PortalUserId, UpdatedDate)`
- `(ProjectId, UpdatedDate)`

## Audit Record Examples

| Event | `ChangeType` | Previous/new role | Previous/new expiry | Updated by |
|---|---|---|---|---|
| Guest assigned | `Assigned` | null / Guest | null / future date | Manager |
| Role renewed | `Renewed` | Guest / Guest | old date / future date | Manager |
| Role expires on access | `Expired` | Guest / Guest | past date / past date | null/system |
| Guest changed to Collaborator | `RoleChanged` | Guest / Collaborator | old date / new date | Manager |
| Collaborator changed to Admin | `RoleChanged` | Collaborator / Admin | old date / null | Manager |
| Assignment removed | `Removed` | Guest / Removed | old date / null | Manager |

## Resource Synchronization

When a role assignment is created, changed, renewed, removed, or found expired, the portal must trigger the Python function that synchronizes resources so downstream access matches the current role state.

- Storage: remove or restore the storage role assignment.
- Databricks: remove or restore workspace membership and group mapping.
- Key Vault: remove or restore the applicable access policy.
- Portal: remove or restore role claims and workspace UI access.

For expiring roles, resource synchronization should use the same active-assignment predicate as portal authorization rather than inferring access from `Approved_DT`.

## Workflow Edge Cases

| Scenario | Required behavior |
|---|---|
| Collaborator or GoC user is assigned or renewed | Default `RoleExpiryDate` to `WorkspaceExpiryDate`; allow an earlier future date, never a later one |
| Other expiring role is assigned or renewed | Require an explicitly selected future expiry within one year and no later than `WorkspaceExpiryDate` |
| Workspace expiry is already past | Do not create or renew an expiring role using that date; require the workspace expiry to be extended first |
| Workspace expiry changes | Update Collaborator and GoC-user assignments still using the former workspace expiry; preserve earlier overrides and audit each change |
| Role changes from Guest to Collaborator | Apply the Collaborator/GoC-user workspace default and allow an earlier future date |
| Role changes from Collaborator to Workspace Lead | Clear role expiry |
| Role changes from Workspace Lead to Guest | Apply the workspace default or an earlier future expiry |
| Role expires while the user has another active role | Revoke only the expired assignment; preserve other valid workspace or role access |
| External role expires while another external role remains | Recompute `ExternalUser.UserExpiryDate` to the latest remaining active role expiry |
| External role expires and no active expiring role remains | Set `ExternalUser.UserExpiryDate` to an inactive expiry and deny further external access |
| External role is renewed | Extend `ExternalUser.UserExpiryDate` to the latest active expiring role date |
| External role is removed but another role remains | Preserve global expiry based on the latest remaining role |
| User is globally locked or deactivated | External/global expiry and deactivation continue to deny access |
| Workspace lead or admin role expires | It must not expire |
| Assignment is renewed before expiry | Replace the expiry and record the renewal |
| Assignment is renewed after expiry | Restore access only if the user and workspace are otherwise eligible |
| Role is removed | Clear active expiry and use the existing removed-role behavior |
| Cache contains stale authorization | Filter expired assignments during authorization and bypass stale workspace claims |

## Implementation Notes

- Query by expiry in UTC, not by local time.
- Perform expiry checks in database queries and authorization services when access is requested.
- Run the daily newly-expired-role workflow for notification and resource synchronization; do not make authorization depend on that workflow.
- Clear authorization and workspace-role caches daily so cached role claims are refreshed against `RoleExpiryDate`; continue checking expiry during every authorization request rather than relying on cache clearing alone.
- On access, use the central active-role predicate before creating role claims or granting resource access.
- Add database indexes for `RoleExpiryDate` and `(Project_ID, RoleExpiryDate)`.
- Require a future `WorkspaceExpiryDate` for every workspace and load it when assigning or renewing expiring roles.
- When a workspace expiry changes, update role expiries that still match the previous workspace expiry and recompute any affected external user's `UserExpiryDate` atomically.
- Centralize the active-role predicate so UI, claims, and resource synchronization use the same rules.
- Recompute and persist `ExternalUser.UserExpiryDate` atomically with every external role assignment, renewal, role change, removal, or expiry.
- Query the latest active external role expiry from `UserRoleLinks` rather than copying the expiry of an unrelated workspace.
- Treat `ExternalUser.UserExpiryDate` as a derived global expiry; do not let direct updates bypass role-link synchronization.
- Add focused tests for exempt roles, expired roles, renewal, role changes, cache invalidation, and resource synchronization.
- Keep `ExternalUser.UserExpiryDate` synchronized with workspace-role expiry while preserving other external identity rules such as `UserDeactivatedAt`.

> This document was developed with the assistance of generative AI tools to support drafting, diagram generation and structuring activities. No Protected B or sensitive Government of Canada information was entered into these tools. All content has been reviewed, validated, and approved by the author to ensure accuracy, completeness, and compliance with Government of Canada security policies, standards, and applicable Treasury Board guidance.

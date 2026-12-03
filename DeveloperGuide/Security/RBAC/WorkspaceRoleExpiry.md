# Workspace Role Expiry

This document describes the proposed expiry workflow for workspace assignments in `UserRoleLinks`. A workspace assignment is one user's role in one workspace, represented by a `UserRoleLinks` row. The workspace expiry is the default and maximum expiry for every expiring assignment. In Phase 1, all assignment expiries match the workspace expiry; in Phase 2, workspace leads may set an earlier expiry.

`RoleExpiryDate` is the expiry of a workspace assignment, not of a role or the user's global identity. An active workspace assignment has a `RoleId` that grants access and, if that ID is subject to expiry, a `RoleExpiryDate` later than the current UTC time. `WorkspaceLead` and `Admin` assignments do not expire. `ExternalUser.UserExpiryDate` is the latest `RoleExpiryDate` across an external user's active workspace assignments with an expiring `RoleId`.

> This change would
>
>- hide and automate the global expiry for external users
>- add expiry of workspace assignments for both external and GoC users
>- add global expiry date for workspaces

## Scope

### Workspace assignments excluded from expiry

A workspace assignment does not expire when its `RoleId` is:

- `WorkspaceLead` (`2`)
- `Admin` (`3`)

These assignments retain their existing access until their `RoleId` is explicitly changed or the assignment is removed.

### Workspace assignments subject to expiry

Assignments with the following active workspace-role IDs are subject to expiry:

- `Collaborator` (`4`)
- `Guest` (`5`)
- External `Web Application Access` (`7`)
- External `Storage` (`8`)
- External `Web Application and Storage` (`9`)

`Removed` (`1`) and `DisabledUser` (`6`) are already non-access roles. They should not create or maintain an active expiry.

In Phase 1, each active workspace assignment with one of these roles uses its workspace's `WorkspaceExpiryDate` as its `RoleExpiryDate`, and the date is hidden from users. In Phase 2, end users can view their assignment expiry in the workspace UI, while workspace leads can view and customize another user's workspace assignment. Exempt `WorkspaceLead` and `Admin` assignments have no expiry to customize. Any custom date must be in the future and strictly before the workspace expiry.

### Access types not represented by a workspace assignment

DataHub administrator elevated access and approver, CBR owner, and support roles are outside this `UserRoleLinks` expiry mechanism. They are not workspace assignments and must not be changed by the workspace-assignment expiry job.

## Implementation Phases

### Phase 1

Phase 1 implements the internal expiry, authorization, audit, external-user synchronization, and resource-synchronization foundation.

- Store `RoleExpiryDate` on `UserRoleLinks`.
- Keep `RoleExpiryDate` hidden from users in assignment, workspace, and role-management UI during Phase 1.
- Do not provide a post-expiry renewal workflow. `RoleExpiryDate` is system-managed and follows the workspace expiry.
- Use `RoleExpiryDate` internally for authorization and resource synchronization.
- Implement audit history for workspace-assignment `RoleId` and expiry-date changes.
- In Phase 1, derive `ExternalUser.UserExpiryDate` from the latest expiry across that user's active external workspace assignments with an expiring `RoleId`. Recompute it whenever an external workspace assignment or its expiry changes.
- Provide an FSDH-admin flow to globally deactivate an external user using `ExternalUser.UserDeactivatedAt`.
- Do not implement email or in-app notifications.
- Do not create a notification window, notification throttle, or notification delivery state.

When a workspace assignment with an expiring `RoleId` is created, the system sets `RoleExpiryDate` to the workspace's `WorkspaceExpiryDate`, regardless of user type. A workspace expiry change updates every unexpired assignment in that workspace only; it must not change assignments in other workspaces or reactivate expired assignments. Any affected external user's `UserExpiryDate` is recomputed from all remaining active external workspace assignments with an expiring `RoleId`.

### Phase 2

Phase 2 completes the remaining user-facing and operational features: expiry customization, renewal/reactivation, and notifications.

- Allow workspace leads to view and set a custom future `RoleExpiryDate` when creating or customizing another user's workspace assignment with an expiring `RoleId`; the custom date must be strictly before `WorkspaceExpiryDate`. The assigned user may view the effective date in the workspace UI but cannot edit it.
- Display each end user's effective `RoleExpiryDate` in that user's workspace view as read-only.
- Allow workspace leads to renew an active workspace assignment with an expiring `RoleId`, or renew and reactivate an expired assignment when the user and workspace remain eligible. The renewed expiry must be in the future and no later than `WorkspaceExpiryDate`; a custom expiry must be strictly before it.
- Send upcoming-expiry notifications to workspace leads and admins, and summaries for newly expired workspace assignments.
- Track notification delivery and throttling by assignment and notification window; keep notification retries separate from resource-synchronization retries.

Email notification details in this document are Phase 2 and are not part of Phase 1.

## Data Model

Each workspace must have an expiry date:

| Property | C# Type | Notes |
|---|---|---|
| `WorkspaceExpiryDate` | `DateTimeOffset` | Required workspace expiry; stored and compared in UTC |

Add an expiry field to `UserRoleLinks`:

| Property | C# Type | Notes |
|---|---|---|
| `RoleExpiryDate` | `DateTimeOffset?` | Access expiry for this workspace assignment |

The active assignment field should use `DateTimeOffset` and UTC for timezone-safe comparisons. The existing `Approved_DT` remains the role-assignment or approval timestamp and is not automatically equivalent to the expiry.

The user or system that changed the role or expiry, the change timestamp, and the reason must not be stored on `UserRoleLinks`. They belong in the append-only `UserRoleLinkAudit` table described below.

Use `null` for:

- `WorkspaceLead`
- `Admin`
- `Removed`
- `DisabledUser`

For every workspace assignment with an expiring `RoleId`, set `RoleExpiryDate` to the workspace's `WorkspaceExpiryDate` when the assignment is created or renewed. The workspace expiry must be in the future. In Phase 1, do not allow per-user expiry overrides or renewal. In Phase 2, a workspace lead may set a custom future date strictly before the workspace expiry when assigning, renewing, or editing an unexpired assignment.

If the assignment's `RoleId` changes to `WorkspaceLead` or `Admin`, clear `RoleExpiryDate`. When the assignment's `RoleId` changes to an expiring ID, default `RoleExpiryDate` to the workspace's `WorkspaceExpiryDate`; in Phase 2, a workspace lead may set an earlier custom date.

## Workspace-Based Expiry Policy

The workspace expiry is the default and maximum expiry for every workspace assignment with an expiring `RoleId`; it may be more than one year in the future. Phase 2 workspace leads may set an earlier custom expiry for an unexpired assignment. In Phase 2, the assigned user can view the effective assignment expiry in the workspace UI but cannot edit it.

When a workspace expiry changes, update every unexpired workspace assignment in that workspace to the new `WorkspaceExpiryDate`, including Phase 2 custom dates. Preserve assignments that have already expired; changing a workspace expiry must not restore their access. Do not change assignments in other workspaces. Audit each updated assignment. For affected external users, recompute `ExternalUser.UserExpiryDate` from their active external workspace assignments with an expiring `RoleId` across all workspaces.

## Assignment Workflow

```mermaid
sequenceDiagram
    actor Owner as Workspace Lead/Admin
    participant UI as Workspace User UI
    participant Portal as FSDH Portal
    participant DB as FSDH Database

    Owner->>UI: Add or update a workspace assignment
    UI->>Portal: Submit user, workspace, role, and optional Phase 2 expiry
    Portal->>DB: Load existing UserRoleLinks row
    Portal->>DB: Load WorkspaceExpiryDate
    alt Assignment RoleId is Workspace Lead or Admin
        Portal->>DB: Clear RoleExpiryDate and expiry audit fields
    else Assignment RoleId is subject to expiry
        Portal->>Portal: Validate WorkspaceExpiryDate is in the future
        alt Phase 2 custom expiry supplied
            Portal->>Portal: Validate custom expiry is future-dated and before WorkspaceExpiryDate
            Portal->>DB: Set custom RoleExpiryDate
        else No custom expiry supplied
            Portal->>DB: Set RoleExpiryDate to WorkspaceExpiryDate
        end
    else Assignment RoleId is Removed or Disabled
        Portal->>DB: Set non-access role and clear expiry
    end
    Portal->>DB: Save workspace assignment
    Portal->>DB: Recompute external user's latest active workspace-assignment expiry
    Portal-->>Owner: Confirm assignment
```

For every workspace assignment with an expiring `RoleId`, the system defaults `RoleExpiryDate` to `WorkspaceExpiryDate`; do not inherit `Approved_DT`. In Phase 1, the assignment UI does not display or accept an expiry date. In Phase 2, workspace leads can view and customize the expiry when assigning a role or editing an unexpired assignment, and the assigned user can view it read-only in the workspace UI.

## Assignment Expiry and Workspace Changes

Changing the workspace expiry does not reactivate expired assignments. Phase 1 has no post-expiry renewal or reactivation flow; Phase 2 provides an explicit renewal workflow for eligible assignments.

```mermaid
sequenceDiagram
    actor Manager as Workspace Lead/Admin
    participant Portal as FSDH Portal
    participant DB as FSDH Database

    Manager->>Portal: Change workspace expiry
    Portal->>DB: Load active workspace assignments and previous workspace expiry
    Portal->>Portal: Select all unexpired assignments in the changed workspace
    Portal->>DB: Set each selected RoleExpiryDate to the new WorkspaceExpiryDate
    Portal->>DB: Audit each role-expiry change
    Portal->>DB: Recompute affected ExternalUser.UserExpiryDate values
    Portal-->>Manager: Confirm workspace expiry change
```

The workspace expiry is the only expiry control in Phase 1. In Phase 2, workspace leads may set an earlier expiry for an unexpired assignment, but never a date after the workspace expiry. Changing a workspace expiry resets every unexpired assignment in that workspace to the new workspace expiry, including custom dates; assignments in other workspaces are unchanged. An assignment that has already expired stays inactive and is not extended.

## Renewal and Reactivation Workflow (Phase 2)

In Phase 2, a workspace lead may renew an active workspace assignment with an expiring `RoleId`, or renew an expired one, if the user and workspace are otherwise eligible. Renewal updates the existing assignment; it must not create a duplicate assignment or change its `RoleId`. Renewing an expired assignment reactivates it. The new expiry defaults to `WorkspaceExpiryDate`. A lead may select an earlier future expiry, strictly before `WorkspaceExpiryDate`. The workspace expiry itself must be in the future.

```mermaid
sequenceDiagram
    actor Lead as Workspace Lead
    participant UI as Workspace User UI
    participant Portal as FSDH Portal
    participant DB as FSDH Database
    participant Python as Resource Synchronization Function

    Lead->>UI: Open expiring or expired assignment and request renewal
    UI->>Portal: Submit existing assignment and optional Phase 2 expiry
    Portal->>DB: Load assignment and WorkspaceExpiryDate
    Portal->>Portal: Validate user/workspace eligibility and future expiry
    Portal->>DB: Update RoleExpiryDate on existing assignment
    Portal->>DB: Audit renewal actor, time, and previous/new expiry
    Portal->>DB: Recompute ExternalUser.UserExpiryDate when applicable
    Portal->>Python: Synchronize resources for the renewed assignment
    Portal-->>Lead: Confirm renewal
```

The renewed expiry must be in the future and no later than `WorkspaceExpiryDate`; any custom expiry must be strictly earlier. Renewal must not bypass global external-user deactivation, workspace eligibility, or other authorization rules. Synchronize renewed access immediately, and apply the same authorization predicate as for any other active assignment.

Save the role-expiry update and renewal audit record atomically. For external users, recompute `ExternalUser.UserExpiryDate` from all remaining active external workspace assignments with an expiring `RoleId` in the same transaction.

## Expiration on Access

Expiry is enforced whenever the assignment is used for authorization or access.

```mermaid
sequenceDiagram
    actor User as Workspace User
    participant Portal as FSDH Portal or UI
    participant DB as FSDH Database
    participant Auth as Authorization Services

    User->>Portal: Open a workspace page or use a workspace resource
    Portal->>DB: Load the UserRoleLinks assignment
    Portal->>Portal: Compare RoleExpiryDate with current UTC time
    alt Assignment is active
        Portal->>Auth: Include the role from the active workspace assignment
        Auth-->>Portal: Authorization or UI access allowed
        Portal-->>User: Provide the workspace page or resource
    else Assignment is expired
        Portal->>DB: Optionally mark the assignment expired
        Portal->>DB: Recompute ExternalUser.UserExpiryDate from remaining active role expiries
        Portal->>Auth: Exclude the role from the expired workspace assignment
        Auth-->>Portal: Authorization or UI access denied
        Portal-->>User: Return the standard access-denied response
    end
```

`UserRoleLinks.RoleExpiryDate` is the source of truth for whether the assignment is active.

Every authorization and resource-access check treats an assignment as inactive once its `RoleExpiryDate` is reached, using the current UTC time. The daily workflow below also triggers the Python resource-synchronization function to remove provisioned access from downstream resources.

When an expired assignment is encountered during access, leave the workspace assignment unchanged and deny access based on `UserRoleLinks.RoleExpiryDate`. Clear cached assignment claims during the daily cache refresh.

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

Every expiring assignment's `RoleExpiryDate` matches its workspace's expiry date, so checking it enforces the workspace expiry boundary.

Authorization failures should result in no claim for the expired workspace assignment.

DataHub administrators retain elevated access only through the existing elevated-support mechanism and must not have that access inferred from an expired workspace assignment.

## Global External User Deactivation (Phase 1)

An FSDH admin can globally deactivate an external user. This is an identity-level action, separate from workspace assignment expiry: it denies the user access across all workspaces even if workspace assignments remain active. Set `ExternalUser.UserDeactivatedAt` to the current UTC time, and record the acting admin, timestamp, and reason in the audit history. Do not change workspace assignments or overwrite the derived `ExternalUser.UserExpiryDate`.

```mermaid
sequenceDiagram
    actor Admin as FSDH Admin
    participant UI as FSDH Admin UI
    participant Portal as FSDH Portal
    participant DB as FSDH Database
    participant Python as Resource Synchronization Function
    participant Auth as Authorization Services

    Admin->>UI: Select external user and globally deactivate
    UI->>Portal: Submit user and deactivation reason
    Portal->>Portal: Verify FSDH admin authorization
    Portal->>DB: Set ExternalUser.UserDeactivatedAt to current UTC time
    Portal->>DB: Audit admin, timestamp, and reason
    Portal->>Python: Revoke external user's access across all workspaces
    Portal->>Auth: Invalidate identity and workspace authorization state
    Auth-->>Portal: Deny access while UserDeactivatedAt is set
    Portal-->>Admin: Confirm global deactivation
```

Authorization and resource synchronization must treat `UserDeactivatedAt` as a global deny, independently of `UserExpiryDate` and every `RoleExpiryDate`. The deactivation must take effect immediately; workspace expiry changes or active workspace assignments must not restore access.

## External User Global Expiry Synchronization

`ExternalUser.UserExpiryDate` represents the external user's effective global expiry. A user has at most one workspace assignment at a time in a workspace, but may have assignments in multiple workspaces. Whenever an external user's workspace assignment, its `RoleId`, or its expiry changes, including renewal and Phase 2 customization, the portal must recompute it from the latest expiry date across all active external workspace assignments with an expiring `RoleId` in `UserRoleLinks`.

The synchronized value is:

```text
max(RoleExpiryDate)
for active expiring workspace assignments belonging to the external user's PortalUser
```

The synchronization rules are:

- Create or change an external workspace assignment: set `ExternalUser.UserExpiryDate` to the latest future expiry across all active external workspace assignments with an expiring `RoleId`.
- Renew an external workspace assignment: recompute `ExternalUser.UserExpiryDate` after reactivating the assignment.
- Change an external workspace assignment's `RoleId` to `WorkspaceLead` or `Admin`: recompute from the remaining active external workspace assignments with an expiring `RoleId`. Exempt roles do not extend or replace the external identity expiry.
- Remove or expire an external workspace assignment: recompute from the remaining active external workspace assignments with an expiring `RoleId`.
- If no active external workspace assignment with an expiring `RoleId` remains: set `ExternalUser.UserExpiryDate` to the current UTC time or another clearly defined inactive expiry value.
- If one or more active external workspace assignments with an expiring `RoleId` remain: set `ExternalUser.UserExpiryDate` to the latest of their `RoleExpiryDate` values.

This means the external user's existing global expiry is maintained at the same value as the latest expiry among active external workspace assignments with an expiring `RoleId`. It does not reset on an unrelated assignment update, and a shorter expiry in one workspace cannot shorten a later expiry from another active assignment.

The role-link update and `ExternalUser.UserExpiryDate` update must be saved atomically. The append-only `UserRoleLinkAudit` record should also be written in the same transaction.

## Email Notifications (Phase 2)

Email notifications are not implemented in Phase 1.

The notification service sends email and does not perform authorization or expire role records.

In Phase 2, email notifications are sent when an expiry is newly assigned, approaching expiry, encountered as expired during a workspace access attempt, renewed, changed to an exempt role, or removed.

At minimum, an expiry email should include:

- workspace,
- role,
- assigned user,
- workspace contact or role-management action,
- and whether access is already expired.

Do not disclose `RoleExpiryDate` in emails or other user-facing notifications. Describe the status as upcoming or expired instead.

The notification service should not send an email for every authorization check. Prefer one email per notification state or throttle repeated messages.

For external users, emails should be coordinated with the existing external invitation and global expiry workflows.

### Daily Processing of Newly Expired Workspace Assignments

A daily workflow should find active expiring assignments whose `RoleExpiryDate` has passed and that have not yet been processed for that expiry date. The Phase 1 workflow handles downstream resource synchronization; notification is deferred to Phase 2. Authorization must deny expired assignments immediately, independently of the workflow.

```mermaid
sequenceDiagram
    participant Scheduler as Daily Scheduler
    participant Portal as Expiry Processing Workflow
    participant DB as FSDH Database
    participant Python as Resource Synchronization Function

    Scheduler->>Portal: Start daily expired-role sweep
    Portal->>DB: Find newly expired active assignments
    Portal->>Python: Trigger resource synchronization for expired assignments
    Portal->>DB: Record processing outcome for each assignment and expiry date
```

The workflow should:

- Compare `RoleExpiryDate` with the current UTC time and exclude exempt, removed, and disabled roles.
- Trigger the Python resource-synchronization function for the affected assignments so downstream access is removed.
- Track synchronization outcomes by assignment and expiry date. Retry failed actions without skipping incomplete resource synchronization.
- Record automatic expiry in the audit history when the workspace assignment's state changes.

In Phase 2, group newly expired workspace assignments and send the documented summaries to active workspace leads and admins.

### Notify Workspace Leads and Admins of Upcoming Assignment Expiry

Workspace leads and admins should receive an email when workspace assignments with expiring `RoleId` values in their workspace are approaching expiry. This upcoming-expiry notification may run when a workspace or workspace-user management page is accessed, or when the workspace-assignment expiry data is loaded; the daily workflow above handles assignments that have already expired.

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

- assignments with `WorkspaceLead` or `Admin` `RoleId` values,
- `Removed` and `DisabledUser` assignments,
- already expired assignments,
- assignments that have been renewed or whose workspace expiry has changed since the most recent notification,
- and duplicate users or workspaces.

Recipients should have active workspace assignments with `WorkspaceLead` or `Admin` roles in the affected workspace. Resolve them from `UserRoleLinks` and include only users with a valid email address.

The email should contain one summary for the workspace without disclosing the expiry date, for example:

| Assigned user | Role | Expiry status |
|---|---|---|
| User A | Collaborator | Upcoming |
| User B | Guest | Upcoming |

The email should include a workspace link to the user-management page and a role-management action.

To avoid repeated email on repeated access, record notification delivery or access the most recent notification state per workspace assignment and notification window. Notifications may be throttled until either:

- the workspace assignment is renewed,
- the workspace expiry changes,
- the workspace assignment is removed or changed to an exempt role,
- the expiry date changes,
- or the next configured notification window is reached.

This flow sends email only as a response to workspace access or workspace-role data being viewed. It does not create a background expiry or notification job.

## Audit and History

The implementation should use a dedicated append-only `UserRoleLinkAudit` table for every change to a workspace assignment.

`UserRoleLinkAudit` is separate from the existing `PortalUserRoleChange` table. `PortalUserRoleChange` may remain for compatibility, but new role and expiry history should be recorded in `UserRoleLinkAudit`.

| Property | C# Type | Constraints / Notes |
|---|---|---|
| `Id` | `int` | Primary key |
| `ProjectUserId` | `int` | Foreign key or audit reference to `UserRoleLinks.ProjectUser_ID` |
| `PortalUserId` | `int` | User whose workspace assignment changed |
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

Audit rows must be append-only and must not be updated or deleted. All workspace-assignment `RoleId` changes and expiry-date changes should create one audit record atomically with the `UserRoleLinks` update.

The audit table should preserve:

- Assignment creation
- Workspace-assignment `RoleId` changes
- Expiry date changes
- Renewal and reactivation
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
| Expired Guest renewed | `Renewed` | Guest / Guest | past date / future date | Workspace Lead |
| Workspace assignment expires on access | `Expired` | Guest / Guest | past date / past date | null/system |
| Workspace assignment `RoleId` changes from Guest to Collaborator | `RoleChanged` | Guest / Collaborator | old date / new date | Manager |
| Workspace assignment `RoleId` changes from Collaborator to Admin | `RoleChanged` | Collaborator / Admin | old date / null | Manager |
| Assignment removed | `Removed` | Guest / Removed | old date / null | Manager |

## Resource Synchronization

When a workspace assignment is created, changed, renewed, removed, or found expired, the portal must trigger the Python function that synchronizes resources so downstream access matches the current role state.

- Storage: remove or restore the storage role assignment.
- Databricks: remove or restore workspace membership and group mapping.
- Key Vault: remove or restore the applicable access policy.
- Portal: remove or restore role claims and workspace UI access.

For workspace assignments with an expiring `RoleId`, resource synchronization should use the same active-assignment predicate as portal authorization rather than inferring access from `Approved_DT`.

## Workflow Scenarios

| ID | Scenario | Required behavior | Phase |
|---|---|---|---|
| WS-01 | Primary use case: create a `UserRoleLinks` assignment with an expiring `RoleId` | Phase 1: set that assignment's `RoleExpiryDate` to the workspace's future `WorkspaceExpiryDate` and hide it. Phase 2: a workspace lead may set an earlier future date; show the effective assignment expiry read-only to the assigned user in the workspace UI. For external users, recompute the separate global `ExternalUser.UserExpiryDate` from all active external workspace assignments with an expiring `RoleId` | Phase 1 and Phase 2 |
| WS-02 | A workspace lead customizes another user's assignment | Accept only a future date strictly before `WorkspaceExpiryDate`; audit the change. Exempt `WorkspaceLead` and `Admin` roles have no expiry to customize | Phase 2 |
| WS-03 | Workspace expiry is already past | Disable **Add User** and all workspace-assignment changes for users, including external users, until the workspace expiry is extended to a future date | Phase 1 |
| WS-04 | Workspace expiry changes | Update every unexpired assignment in the changed workspace to the new workspace expiry, including custom dates. Preserve already-expired assignments and do not change assignments in other workspaces. Audit updates and recompute affected external users' global expiry from active external workspace assignments with an expiring `RoleId` across all workspaces | Phase 1 and Phase 2 |
| WS-05 | An exempt workspace assignment's `RoleId` changes from `WorkspaceLead` or `Admin` to an expiring ID | Set `RoleExpiryDate` to the workspace's `WorkspaceExpiryDate` by default; in Phase 2, a workspace lead may apply an earlier future date through the assignment flow | Phase 1 and Phase 2 |
| WS-06 | A workspace assignment's `RoleId` changes from an expiring ID to `WorkspaceLead` or `Admin` | Clear `RoleExpiryDate` | Phase 1 |
| WS-07 | An external workspace assignment expires and no active external workspace assignment with an expiring `RoleId` remains | Set `ExternalUser.UserExpiryDate` to an inactive expiry and deny further external access | Phase 1 |
| WS-08 | FSDH admin globally deactivates an external user | Set `UserDeactivatedAt`, audit the action, and deny/revoke access across all workspaces without changing the derived `UserExpiryDate` | Phase 1 |
| WS-09 | Active assignment is renewed | Set a new future `RoleExpiryDate` no later than `WorkspaceExpiryDate`; audit the renewal without changing the role | Phase 2 |
| WS-10 | Assignment has expired | Allow an eligible workspace lead to renew and reactivate it with a future expiry no later than `WorkspaceExpiryDate`; workspace expiry changes alone do not reactivate it | Phase 2 |
| WS-11 | A workspace assignment's `RoleId` changes to `Removed` | Clear its `RoleExpiryDate` and use the existing removed-assignment behavior. For external users, recompute `ExternalUser.UserExpiryDate` from all remaining active external workspace assignments with an expiring `RoleId`; set it to the defined inactive expiry if none remain | Phase 1 |
| WS-12 | Authorization cache contains stale assignment claims | Refresh authorization and workspace-role caches daily so claims for expired assignments are cleared | Phase 1 |

## Phase 1 Implementation Notes

- Perform expiry checks in database queries and authorization services when access is requested.
- Enforce `ExternalUser.UserDeactivatedAt` as a global deny on every external-user authorization path.
- Run the daily newly-expired-assignment workflow for resource synchronization in Phase 1; do not make authorization depend on that workflow. Notification processing belongs to Phase 2.
- Clear authorization and workspace-role caches daily so cached role claims are refreshed against `RoleExpiryDate`. Continue checking expiry during every authorization request.
- On access, use the central active-assignment predicate before creating role claims or granting resource access.
- Add database indexes for `RoleExpiryDate` and `(Project_ID, RoleExpiryDate)`.
- Require a future `WorkspaceExpiryDate` for every workspace and load it when creating a workspace assignment with an expiring `RoleId`.
- When a workspace expiry changes, update all unexpired workspace assignments in that workspace to the new expiry, preserve expired assignments, and leave assignments in other workspaces unchanged. Recompute affected external users' `UserExpiryDate` atomically from active external workspace assignments with an expiring `RoleId` across all workspaces.
- Centralize the active-assignment predicate so UI, claims, and resource synchronization use the same rules.
- Recompute and persist `ExternalUser.UserExpiryDate` atomically with every external workspace assignment creation, `RoleId` or expiry-date change, removal, workspace-expiry change, or expiry.
- Query the latest expiry from active external workspace assignments with an expiring `RoleId` in `UserRoleLinks` rather than copying the expiry of an unrelated workspace.
- Treat `ExternalUser.UserExpiryDate` as a derived global expiry; do not let direct updates bypass role-link synchronization.
- Add focused tests for exempt assignments, workspace-based expiry, expired assignments, workspace-expiry changes, assignment `RoleId` changes, global external-user deactivation, cache invalidation, and resource synchronization.
- Keep `ExternalUser.UserExpiryDate` synchronized with workspace-assignment expiry while preserving other external identity rules such as `UserDeactivatedAt`.

## Phase 2 Implementation Notes

- Display each end user's effective `RoleExpiryDate` in the workspace UI; make it read-only for the end user and refresh it when the role or workspace expiry changes.
- Show `RoleExpiryDate` to workspace leads for another user's expiring assignment and allow them to set an earlier future date when assigning or editing it, strictly before `WorkspaceExpiryDate`; show the effective date read-only to the assigned user in the workspace UI. Exempt lead/admin assignments have no expiry to customize.
- Implement renewal for active assignments and renewal/reactivation for eligible expired assignments, without creating duplicate role links or changing the role; audit the renewal and synchronize access.
- Test custom-date validation, workspace-expiry changes with custom dates, renewal/reactivation eligibility and audit, and rejection of reactivation when the workspace/user is ineligible.
- Implement the upcoming and newly-expired email notifications described above as Phase 2 scope.
- Trigger upcoming-expiry summaries when workspace or workspace-user management data is accessed, and include only active assignments within the configured notification windows.
- Send a daily summary of newly expired workspace assignments to workspace leads and admins while retaining the Phase 1 resource-synchronization workflow.
- Track notification delivery and throttling separately from resource-synchronization outcomes so retries do not duplicate successful notifications or skip incomplete synchronization.
- Do not include `RoleExpiryDate` in emails or other notifications; this does not restrict its display in the workspace-lead expiry-management UI.
- Test notification filtering, summary grouping, delivery deduplication, and retry behavior.

> This document was developed with the assistance of generative AI tools to support drafting, diagram generation and structuring activities. No Protected B or sensitive Government of Canada information was entered into these tools. All content has been reviewed, validated, and approved by the author to ensure accuracy, completeness, and compliance with Government of Canada security policies, standards, and applicable Treasury Board guidance.

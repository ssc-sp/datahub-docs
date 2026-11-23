# External User Model

This document describes the external-user entities currently implemented in the FSDH portal. It combines the external identity schema with the related portal identity, invitation, expiry, and lock-audit behavior.

## Entity Relationships

```mermaid
erDiagram
    PortalUser ||--o| ExternalUser : "active external identity"
    PortalUser ||--o{ ExternalUser : "external identity history"
    PortalUser ||--o| EntraUser : "Entra identity"
    ExternalUser ||--o{ WorkspaceInvitation : "invitations"
    PortalUser ||--o{ WorkspaceInvitation : "invited by"
    WorkspaceInvitation }o--|| Datahub_Project : "workspace"
    WorkspaceInvitation }o--|| Project_Role : "requested role"
    PortalUser ||--o{ UserRoleLinks : "workspace roles"
    Datahub_Project ||--o{ UserRoleLinks : "workspace members"
    PortalUser ||--o{ ExternalUserLockAuditEvent : "audited user"
    PortalUser ||--o{ ExternalUserLockAuditEvent : "performed by"
```

## PortalUser

`PortalUser` is the provider-agnostic identity used throughout the portal.

| Property | C# Type | Constraints / Notes |
|---|---|---|
| `Id` | int | Primary key |
| `Email` | string | Required; maximum 256 characters |
| `DisplayName` | string? | Maximum 128 characters |
| `ExternalUserId` | int? | Unique active external-user relationship |
| `ExternalUser` | ExternalUser? | Active GCCF-backed external identity |
| `ExternalUserHistory` | ICollection&lt;ExternalUser&gt; | Historical external identity records associated with the portal user |
| `EntraUser` | EntraUser? | Azure Entra-backed identity |
| `FirstLoginDateTime` | DateTime? | First portal login |
| `LastLoginDateTime` | DateTime? | Most recent portal login |
| `Timestamp` | byte[]? | EF row-version concurrency token |

Relationship rules:

- `PortalUser.ExternalUserId` links to the active `ExternalUser`.
- `ExternalUser.PortalUserId` is required and links an external identity to the portal user.
- `ExternalUserHistory` retains external identity records associated with the portal user.
- `PortalUser.EntraUser` links to an optional `EntraUser`.
- A portal user is expected to have either an external or Entra identity.

## ExternalUser

`ExternalUser` represents the GCCF external identity and access lifecycle.

| Property | C# Type | Internal | Unique | Nullable | Required | Primary Key | Purpose |
|---|---|---|---|---|---|---|---|
| `Id` | int | Yes | Yes | No | Yes | Yes | Unique external identity record |
| `ExternalSubject` | string? | No | Yes, when populated | Yes | No | No | GCCF `sub` claim, maximum 100 characters |
| `FirstName` | string | No | No | No | Yes | No | External user's first name, maximum 100 characters |
| `LastName` | string | No | No | No | Yes | No | External user's last name, maximum 100 characters |
| `Organization` | string | No | No | No | Yes | No | Organization context, maximum 255 characters |
| `FirstLoginDateTime` | DateTimeOffset? | No | No | Yes | No | No | Set when invitation acceptance completes |
| `LastLoginDateTime` | DateTimeOffset? | No | No | Yes | No | No | Most recent external login |
| `CreatedAt` | DateTimeOffset? | Yes | No | Yes | No | No | External identity record creation time |
| `UpdatedAt` | DateTimeOffset? | Yes | No | Yes | No | No | External identity record update time |
| `UserDeactivatedAt` | DateTimeOffset? | Yes | No | Yes | No | No | Deactivation time |
| `UserExpiryDate` | DateTimeOffset | Yes | No | No | Yes | No | Global access expiry used by authorization checks |
| `DeactivatedByUserId` | int? | Yes | No | Yes | No | No | Portal user who deactivated this identity |
| `DeactivatedByUser` | PortalUser? | No | No | Yes | No | No | Deactivating portal user |
| `DeactivationReason` | string? | No | No | Yes | No | No | Optional reason, maximum 500 characters |
| `PortalUserId` | int | Yes | No | No | Yes | No | Owning portal user |
| `PortalUser` | PortalUser | No | No | No | Yes | No | Owning portal-user navigation |
| `Invitations` | ICollection&lt;WorkspaceInvitation&gt; | No | No | No | Yes | No | Invitation history |
| `Timestamp` | byte[]? | Yes | No | Yes | No | No | EF row-version concurrency token |

The active identity is determined by the current application checks:

- `PortalUser.ExternalUser.ExternalSubject` matches the GCCF subject.
- `UserDeactivatedAt` is null.
- `UserExpiryDate` is later than `DateTimeOffset.UtcNow`.

The current model does not contain an `AccountExpiry`, `Affiliation`, or `ExternalUserPortalLink` entity.

## EntraUser

`EntraUser` represents an Azure Entra-backed identity.

| Property | C# Type | Constraints / Notes |
|---|---|---|
| `Id` | int | Primary key |
| `GraphGuid` | string | Required Azure object ID; maximum 64 characters in the migration model |
| `PortalUserId` | int? | One-to-one foreign key to `PortalUser` |
| `PortalUser` | PortalUser | Required navigation |
| `Timestamp` | byte[]? | EF row-version concurrency token |

The Graph GUID is retained in `EntraUser`; it is not stored on `PortalUser`.

## WorkspaceInvitation

The database table is `WorkspaceInvitations`. The EF DbSet name is `ExternalUserRequests`.

| Property | C# Type | Constraints / Notes |
|---|---|---|
| `RequestID` | int | Primary key; generated on add |
| `User` | ExternalUser | Required external identity receiving the invitation |
| `InvitedBy` | PortalUser | Required portal user who created the invitation |
| `Project` | Datahub_Project | Required target workspace |
| `Requested_Role` | Project_Role | Required workspace role granted on acceptance |
| `InvitationToken` | Guid | Required unique token; generated for each invitation |
| `InvitedEmail` | string | Required email snapshot; maximum 256 characters |
| `InvitationExpiry` | DateTimeOffset | Required invitation expiration |
| `InvitationTokenAccepted` | DateTimeOffset? | Set after successful token verification |
| `InvitationCode` | string | Required 12-character verification code formatted in groups of four |
| `InvitationCodeAccepted` | DateTimeOffset? | Set after successful code verification |
| `ExternalSubjectInvited` | string? | GCCF subject snapshot from invitation creation; maximum 100 characters |
| `InvitationRationale_EN` | string | Required English reason; maximum 200 characters |
| `Request_DT` | DateTimeOffset | Timestamp when the invitation was created |
| `Timestamp` | byte[]? | EF row-version concurrency token |

There is no invitation `Status` enum or separate revoked/accepted status column. Lifecycle state is derived from:

- `InvitationTokenAccepted`
- `InvitationCodeAccepted`
- `InvitationExpiry`

See [External User Invitation](/DeveloperGuide/Database/ExternalUserInvitation.md) for the invitation schema and usage.

## Invitation Lifecycle

The default invitation duration is one day (`InvitationDurationDays = 1`).

1. The workspace owner selects an external user, workspace, and role.
2. The portal creates a unique GUID token and 12-character invitation code.
3. The portal sends the invitation by GC Notify.
4. The external user follows the link and completes GCCF authentication.
5. The portal records `InvitationTokenAccepted`.
6. The user enters the invitation code.
7. The portal verifies the code and that `InvitationExpiry >= DateTimeOffset.UtcNow`.
8. The portal records `InvitationCodeAccepted`, sets the external subject, and grants or updates the requested workspace role.

Cancellation sets `InvitationExpiry` to the current UTC time. Resending expires active invitations for the same user and workspace, then creates a new invitation record with a new token and code.

Expired, invalid, or previously accepted invitations do not complete onboarding. The current implementation directs the user to request a new invitation.

## Workspace Role Assignment

Invitation acceptance updates or creates a `UserRoleLinks` row for:

- `Project_ID`
- `PortalUserId`
- `RoleId`

If no role link exists, one is created with `Approved_DT` set to acceptance time. Otherwise, the existing role and approval timestamp are updated according to the invitation.

## ExternalUserLockAuditEvent

`ExternalUserLockAuditEvents` records global lock, unlock, and evidence-upload activity.

| Property | C# Type | Constraints / Notes |
|---|---|---|
| `Id` | int | Primary key |
| `PortalUserId` | int | Required portal user referenced by the event |
| `User` | PortalUser? | Portal user navigation |
| `EventType` | string | `Locked`, `Unlocked`, or `EvidenceUploaded` |
| `EventDate` | DateTime | UTC event timestamp |
| `Reason` | string? | Lock reason |
| `EvidenceUrl` | string? | Optional uploaded evidence URL |
| `PreviousExpiryDate` | DateTimeOffset? | External-user expiry before lock or unlock |
| `AppliedExpiryDate` | DateTimeOffset? | External-user expiry applied by lock or unlock |
| `PerformedByUserId` | int? | Portal user who performed the action |
| `PerformedByUser` | PortalUser? | Performer navigation |
| `Notes` | string? | Additional notes and external-user reference details |

Locking sets `ExternalUser.UserExpiryDate` to approximately one minute before the current UTC time and writes a `Locked` event. Unlocking restores the latest lock's previous expiry when it is still in the future; otherwise it sets expiry to one year from the unlock time and writes an `Unlocked` event.

## Lock and Deactivation Behavior

Two separate mechanisms affect external access:

- **Global expiry or lock:** `UserExpiryDate` is not in the future.
- **Explicit deactivation:** `UserDeactivatedAt` is populated.

Application authorization queries require both a matching GCCF subject and active expiry/deactivation state.

The `ExternalUserLockAuditEvent` entity provides lock/unlock and evidence history, while `DeactivatedByUser` and `DeactivationReason` provide explicit external identity deactivation details.

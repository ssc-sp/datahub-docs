# Databricks & Unity RBAC Role Mapping

This document describes the current implementation used by the Resource Provisioner.

## Current role mapping in code

The role-to-group mapping is defined in `get_definition_role_lookup()` in `ResourceProvisioner/src/ResourceProvisioner_PyFunctions/lib/databricks_utils.py`:

| Portal role | Databricks group |
| --- | --- |
| `Owner` | `project_lead` |
| `Admin` | `admins` |
| `User` | `project_users` |
| `Guest` | `project_users` |
| `Removed` | user is deleted from the Databricks workspace |

The implementation treats `Guest` as part of the shared `project_users` group rather than a separate Databricks group.

## Workspace group behavior

When the workspace definition is synchronized, the Resource Provisioner:

1. Reads each user and role from the workspace definition JSON.
2. Finds or creates the matching Databricks user.
3. Adds the user to the role-mapped Databricks group.
4. Deletes users with `Role == Removed` from the workspace.
5. Synchronizes the membership of the workspace's Unity Catalog account groups (see below).

The workspace group mapping is a direct role-to-group lookup and does not create separate groups such as `project_admins` or `project_guests`.

## Unity Catalog account groups

The `azure-databricks` and `azure-databricks-enhanced` Terraform modules create three Databricks account groups per workspace, assign them to the workspace, and grant them access to the workspace's external location (`<databricks-workspace>-datahub`) and catalog. The groups are named after the Databricks workspace, `<resource_prefix>-dbk-<acronym>-<environment>`:

- `<databricks-workspace>-lead`
- `<databricks-workspace>-user`
- `<databricks-workspace>-guest`

For example, workspace `DT1` on dev has `g2dc-cto-fsdh-dbk-dt1-dev-lead`, `g2dc-cto-fsdh-dbk-dt1-dev-user` and `g2dc-cto-fsdh-dbk-dt1-dev-guest`.

The Terraform modules only create the groups. Their membership is kept in sync by `synchronize_unity_catalog_account_groups()` in `databricks_utils.py`, which runs on every workspace user sync. The role-to-group mapping is defined in `get_unity_catalog_account_group_lookup()`:

| Portal role | Definition role | Account group |
| --- | --- | --- |
| Workspace Lead | `Owner` | `<databricks-workspace>-lead` |
| Admin | `Admin` | `<databricks-workspace>-lead` |
| Collaborator | `User` | `<databricks-workspace>-user` |
| Guest | `Guest` | `<databricks-workspace>-guest` |

On each sync the function:

1. Finds the three groups among the groups assigned to the workspace, by name (`-dbk-<acronym>-` plus the `-lead`/`-user`/`-guest` suffix). No extra configuration is needed. Workspaces without these groups are skipped.
2. Adds each user to the group for their role.
3. Removes a user from the other two groups when their role changes.
4. Removes users with `Role == Removed` from all three groups. These users are already deleted from the workspace at this point, so they are also matched by email.
5. Leaves members that aren't users in the workspace definition (for example service principals) alone.

Membership is read and updated with the Databricks account groups SCIM API through the workspace host (`GET`/`PATCH https://<workspace-host>/api/2.0/account/scim/v2/Groups/<group-id>`), the same endpoint the Terraform modules use to create the groups.

## Unity Catalog permissions

The catalog-level permission presets are defined in `ResourceProvisioner/src/ResourceProvisioner_PyFunctions/lib/unity_catalog_constants.py`.

| Role | Preset | Applied catalog privileges |
| --- | --- | --- |
| `Owner` | `ALL_PRIVILEGES` | `ALL_PRIVILEGES` |
| `Admin` | `DATA_EDITOR` | `USE_CATALOG`, `CREATE_SCHEMA`, `BROWSE`, `APPLY_TAG`, `USE_SCHEMA`, `EXECUTE`, `READ_VOLUME`, `SELECT`, `MODIFY`, `WRITE_VOLUME`, `CREATE_FUNCTION`, `CREATE_MATERIALIZED_VIEW`, `CREATE_MODEL`, `CREATE_TABLE`, `CREATE_VOLUME` |
| `User` | `DATA_EDITOR` | same as `Admin` |
| `Guest` | `DATA_READER` | `USE_CATALOG`, `BROWSE`, `USE_SCHEMA`, `EXECUTE`, `READ_VOLUME`, `SELECT` |

In `synchronize_unity_catalog_permissions()`, the code resolves each workspace user to a Databricks principal and calls `workspace_client.grants.update(...)` against the workspace catalog.

## What is not part of the current implementation

The current Resource Provisioner code does not create or manage:

- separate `project_admins` account group
- separate `project_guests` account group
- storage credentials for Azure managed identities
- external locations
- `READ FILES` / `WRITE FILES` grants on external locations
- Access Connector setup for workspace storage access

External locations, their grants and the `-lead`/`-user`/`-guest` account groups are created by the Terraform modules; the Resource Provisioner only manages the groups' membership.

## Current implementation summary

The Resource Provisioner currently implements a simple user synchronization model:

- `Owner` -> `project_lead`
- `Admin` -> `admins`
- `User` -> `project_users`
- `Guest` -> `project_users`

And applies Unity Catalog grants directly to the user principal at the catalog level using the preset values above.

It also keeps the Unity Catalog account groups in sync:

- `Owner` and `Admin` -> `<databricks-workspace>-lead`
- `User` -> `<databricks-workspace>-user`
- `Guest` -> `<databricks-workspace>-guest`

This is the behavior represented in the current code and is the basis for the role mapping shown here.

> This document was developed with the assistance of generative AI tools to support drafting, diagram generation and structuring activities. No Protected B or sensitive Government of Canada information was entered into these tools. All content has been reviewed, validated, and approved by the author to ensure accuracy, completeness, and compliance with Government of Canada security policies, standards, and applicable Treasury Board guidance.

# Admin Data Steward Catalog Access

> **Status: proposal.** This page describes a planned feature. It is not available yet.

This document describes how Admin Data Stewards will see the Unity Catalog catalogs of every FSDH workspace in their environment, from one Databricks workspace, for data governance. Today a catalog can only be seen from its own workspace, so a steward has to be a member of each workspace to see its data assets.

## Who is an Admin Data Steward

No new role is needed. An Admin Data Steward is a member of the **Datahub Admins** portal workspace (acronym `DHPGLIST`) who has:

- the **Admin** role in that workspace, and
- the **Data Steward** checkbox ticked (`IsDataSteward` on `UserRoleLinks`, see [Portal](./Portal.md)).

Both are managed in the portal as today. The access below follows them: when a user loses the Admin role, the Data Steward checkbox is unticked, or the user is removed from the Datahub Admins workspace, the access is removed at the next user sync.

Each environment has its own Datahub Admins workspace. A steward on dev sees the dev workspaces only; a steward on pre or prod sees that environment only.

## Capabilities

| | Protected B workspace catalogs | Unclassified workspace catalogs |
| --- | --- | --- |
| See the catalog in Catalog Explorer | Yes | Yes |
| See the catalog's name, owner and comment | Yes | Yes |
| See schemas, tables, views, volumes and their columns, comments and tags | No | Yes |
| Query data (`SELECT`), preview sample rows | No | Yes, read-only |
| Create, change or delete anything | No | No |
| Grant or revoke access | No | No |
| Read files in the workspace storage account | No | No |
| See catalogs of another environment | No | No |

Unity Catalog privileges granted to the steward group, on each workspace catalog:

| Workspace classification | Privileges |
| --- | --- |
| Protected B | `USE_CATALOG` |
| Unclassified | `BROWSE`, `USE_CATALOG`, `USE_SCHEMA`, `SELECT` |

For Protected B, `USE_CATALOG` alone lets the steward see that the catalog exists, but not what is inside it: listing schemas and tables needs `USE_SCHEMA` or `BROWSE`, which stewards don't get. Neither the data nor the names of the schemas and tables leave a Protected B workspace.

For unclassified workspaces, catalog-level grants are inherited by current and future schemas and tables, so the steward sees new tables without any change.

## User workflow

1. An FSDH administrator adds the user to the Datahub Admins workspace in the portal with the **Admin** role and ticks **Data Steward**.
2. The next user sync adds the user to the environment's steward account group.
3. The steward goes to the Datahub Admins workspace in the portal and opens its Databricks workspace.
4. In Databricks, the steward opens **Catalog Explorer**. Under the organization's catalogs, the steward sees the catalog of every FSDH workspace in the environment, next to the Datahub Admins workspace's own catalog. Each workspace catalog is named after its workspace.
5. For an unclassified workspace, the steward browses or searches its schemas and tables, reads their columns, comments and tags, and can preview rows and query tables from a notebook or the SQL editor, read-only.
6. For a Protected B workspace, the steward sees only that the catalog exists, with its name, owner and comment. Its schemas, tables and data are not shown.
7. When a new workspace with Databricks is created, its catalog appears for stewards once its provisioning run finishes. No action is needed from the steward.

All access is recorded in the Unity Catalog audit logs, as for any other user.

## How it works

Every workspace catalog is a managed catalog in isolated mode, bound only to its own Databricks workspace. A workspace that isn't bound to a catalog can't use it, even with grants. So the feature needs two things on every workspace catalog, plus the steward group:

1. **A read-only binding** of the catalog to the Datahub Admins workspace's Databricks workspace (`databricks_workspace_binding` with `BINDING_TYPE_READ_ONLY`). Even with `SELECT`, nothing can be written to the catalog from the steward workspace.
2. **A grant** of the privileges above to the steward account group. The catalog grants are set with `databricks_grants`, which is authoritative (see [Databricks RBAC Unity](./Databricks-RBAC-Unity.md)), so the steward grant must be added to the same `grants_catalog` block in `uc.tf`, in both `azure-databricks` and `azure-databricks-enhanced`. A grant added any other way would be revoked at the next module upgrade.
3. **An environment-scoped steward account group**, named `<resource_prefix>-data-stewards-<environment>` (for example `g2dc-cto-fsdh-data-stewards-dev`). The dev and pre Databricks workspaces share one Unity Catalog metastore, so the group name must include the environment; a single group would let dev stewards see pre catalogs.

No new configuration is needed per environment. Both values are derived:

- **Steward group name:** built by the Terraform modules from the `resource_prefix` and `environment_name` variables they already receive, the same way the workspace `-lead`, `-user` and `-guest` group names are built.
- **Datahub Admins Databricks workspace ID:** the numeric Databricks workspace ID used by the binding. The Resource Provisioner reads it from the Datahub Admins workspace's Databricks resource in the portal database: the stored `workspace_url` (`adb-<workspace-id>.<n>.azuredatabricks.net`) contains it. The stored `workspace_id` is the Azure resource ID, not the numeric ID. The Resource Provisioner passes it to the modules as a Terraform variable.

If the Datahub Admins workspace has no provisioned Databricks workspace in the environment, the Resource Provisioner leaves the variable empty and the modules skip the binding and the steward grant, so provisioning doesn't fail. Those workspaces get them at their next provisioning run after the Datahub Admins Databricks workspace exists.

Existing workspaces get the binding and the grant at their next upgrade to the module version that adds them.

The steward group's membership is kept in sync by the Python RBAC sync, like the workspace `-lead`, `-user` and `-guest` groups (`synchronize_unity_catalog_account_groups()` in `databricks_utils.py`): members of the Datahub Admins workspace with the Admin role and the Data Steward flag are added, everyone else is removed.

## Decisions

- **Protected B:** stewards see the catalog only (name, owner and comment), with `USE_CATALOG`. No schemas, tables or data.
- **Unclassified:** only data registered in Unity Catalog is in scope: tables, views and volumes in the workspace catalog. Files in the workspace storage account are not part of this feature.
- **Datahub Admins Databricks:** the steward workspace is the Databricks workspace of the Datahub Admins portal workspace, in each environment. The Datahub Admins workspace must be on a module version that supports this feature before stewards can use it.
- **Steward flag in the sync:** the workspace definition sent to the user sync lists each user's object ID, email and role (`TerraformUser`), not the Data Steward flag, and the Python sync has no steward handling yet. Adding both is tracked as AB#5328.

## Limits

- **Unity Catalog request rate:** the Azure Databricks [resource limits](https://learn.microsoft.com/en-us/azure/databricks/resources/limits) page (checked 2026-12-17) doesn't publish a request-rate limit for the Unity Catalog catalog, grants or workspace bindings APIs, or say what to do when one is hit. In practice the limit exists: read-only Unity Catalog calls on dev returned `UC_REQUEST_LIMIT_EXCEEDED` after about a dozen requests in a short time (2026-12-08). Adding the binding and grant to every existing catalog must therefore be spread out, for example by upgrading workspaces in batches, and API calls should retry with a backoff.
- **Catalogs per metastore:** the same page lists a limit of 1,000 catalogs per metastore (can be raised through the Databricks account team). The dev and pre workspaces share one metastore, and each Databricks workspace has its own catalog. This feature doesn't add catalogs, but the shared count is worth watching.

## Related documentation

- [Databricks RBAC Unity](./Databricks-RBAC-Unity.md)
- [Databricks Workspace](./DatabricksWorkspace.md)
- [Portal](./Portal.md)

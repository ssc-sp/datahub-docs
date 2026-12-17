# Admin Data Steward Catalog Access

> **Status: proposal.** This page describes a planned feature. It is not available yet. The open questions at the end must be answered before it is built.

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

## Open questions

- **Binding permissions:** the ADO service principal owns each workspace catalog through the workspace admins group. Confirm that it can create a binding to another workspace, or whether a metastore admin is needed.
- **Unclassified data from another workspace:** tables stored in the workspace's external location use a storage credential and external location that are also isolated. Confirm that `SELECT` on those tables works from the steward workspace, or whether the external location also needs a read-only binding.
- **Protected B with `USE_CATALOG` only:** confirm on dev that a steward sees the Protected B catalog in Catalog Explorer but no schemas or tables.
- **Steward flag in the sync:** the user sync receives the workspace users' object ID, email and role, not the Data Steward flag. The flag needs to be added to the workspace definition sent to the sync.
- **Datahub Admins Databricks:** the Datahub Admins workspace needs a Databricks workspace in each environment. Check that it exists, and which classification it has. Until it exists, workspaces are provisioned without the binding and the steward grant.
- **Rate limits:** Unity Catalog limits API calls per organization. Adding bindings and grants to all existing catalogs at once must be throttled, for example by upgrading workspaces in batches.

## Related documentation

- [Databricks RBAC Unity](./Databricks-RBAC-Unity.md)
- [Databricks Workspace](./DatabricksWorkspace.md)
- [Portal](./Portal.md)

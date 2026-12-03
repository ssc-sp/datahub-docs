# Databricks workspace RBAC grants

This page documents how the Resource Provisioner Python function app applies user access in an Azure Databricks workspace, based on the current implementation in [ResourceProvisioner/src/ResourceProvisioner_PyFunctions/function_app.py](https://github.com/ssc-sp/datahub-portal/tree/develop/ResourceProvisioner/src/ResourceProvisioner_PyFunctions/function_app.py) and related helper modules.

## Databricks permissions vs Azure RBAC

There are two separate permission systems involved:

- **Databricks workspace permissions** (data plane): what a user can do *inside* the Databricks workspace (for example: sign in to the workspace UI, use notebooks/clusters, access secret scopes), governed by Databricks users/groups and Databricks ACLs.
- **Azure RBAC on the Databricks workspace resource** (management plane): what a user can do to the *Azure resource* representing the Databricks workspace (for example: view the workspace resource, configure Azure-side settings, assign Azure roles), governed by Azure role assignments.

FSDH only assigns permissions on the databricks workspace to users. There are no RBAC permissions on the Azure Resource.

**Important implications:**

- **Being assigned to a Databricks group by the Resource Provisioner does not automatically grant Azure RBAC permissions on the Databricks workspace resource.**
- **Having Azure RBAC permissions on the Databricks workspace resource does not automatically make a user a member of the Databricks workspace or grant Databricks in-workspace privileges.**

## Role mapping

Roles in the workspace definition are mapped to Databricks groups:

- `Owner` -> `project_lead`
- `Admin` -> `admins`
- `User` -> `project_users`
- `Guest` -> `project_users`

**Important note:** `Guest` refers to GoC guest users. GCCF users cannot join the databricks workspace.

Roles are also mapped to the workspace's Unity Catalog account groups, which grant access to the workspace's external location and catalog:

- `Owner` -> `<databricks-workspace>-lead`
- `Admin` -> `<databricks-workspace>-lead`
- `User` -> `<databricks-workspace>-user`
- `Guest` -> `<databricks-workspace>-guest`

See [Databricks & Unity RBAC Role Mapping](Databricks-RBAC-Unity.md#unity-catalog-account-groups) for details.

## Behavior

- Users with Role == Removed are deleted from the workspace.
- Users are created if missing and updated to the correct group if present.
- Users are added to the Unity Catalog account group for their role and removed from the others; users with Role == Removed are removed from all three.
- A secret scope named dh-workspace is created if missing, backed by the project key vault, with initial_manage_principal set to users.

## Target resource

- Databricks workspace: host URL from AppData.DatabricksHostUrl in the workspace definition

## Sources

- [ResourceProvisioner/src/ResourceProvisioner_PyFunctions/lib/databricks_utils.py](https://github.com/ssc-sp/datahub-portal/tree/develop/ResourceProvisioner/src/ResourceProvisioner_PyFunctions/lib/databricks_utils.py)
- [ResourceProvisioner/src/ResourceProvisioner_PyFunctions/function_app.py](https://github.com/ssc-sp/datahub-portal/tree/develop/ResourceProvisioner/src/ResourceProvisioner_PyFunctions/function_app.py)

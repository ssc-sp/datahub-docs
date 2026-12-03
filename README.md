## Welcome

> DataHub is a portal and backend to support analytics and cloud storage

## Overall architecture

DataHub uses Azure DevOps for source control and CI/CD. Its infrastructure repository can contain both the core environment configuration and Terraform configuration for every workspace, organized under `terraform/projects`.

```mermaid
flowchart LR
    Users[Workspace users and administrators]

    subgraph DataHub[DataHub application]
        Portal[Portal]
        Services[Portal services]
        Functions[Infrastructure and background functions]
        RP[Resource Provisioner]
        Queue{{Azure Service Bus}}

        Portal <--> Services
        Portal <--> Queue
        Queue <--> Functions
        Queue <--> RP
    end

    subgraph DevOps[Azure DevOps]
        AppRepo[Application repositories]
        Build[CI build pipelines]
        Artifacts[Build artifacts]
        Deploy[CD release pipelines]
        InfraRepo["Infrastructure repository<br/>terraform/core/{environment}<br/>terraform/projects/{workspace acronym}"]
        TerraformPipeline[Infrastructure Terraform pipeline]

        AppRepo --> Build --> Artifacts --> Deploy
        InfraRepo --> TerraformPipeline
    end

    subgraph Azure[Azure environment]
        Core[Core DataHub infrastructure]
        WorkspaceResources[Workspace cloud resources]
    end

    Users <--> Portal
    Deploy -->|Deploy application| Azure
    RP -->|Create or update workspace pull request| InfraRepo
    InfraRepo -->|Pull request and merge| TerraformPipeline
    TerraformPipeline -->|Terraform apply| WorkspaceResources
    Core --> Portal
    WorkspaceResources -->|Terraform outputs| Queue
```

The Resource Provisioner writes workspace infrastructure changes to the shared infrastructure repository and opens a pull request. Azure DevOps pipelines apply the Terraform changes after the repository workflow; Terraform outputs return through Service Bus so DataHub can update workspace metadata.

## Architecture components

- **Portal** — Web interface to DataHub workspaces, backed by identity, user, project, notification, costing, and reporting services.
- **[RBAC Function (Python)](DeveloperGuide/Security/WorkspaceUsersRBAC.md)** — Assigns access to workspace storage and Databricks resources; communicates with the portal through Service Bus.
- **[Infrastructure Functions](DeveloperGuide/Architecture/InfraFunctions.md)** — Runs background workflows for invitations, notifications, health checks, usage, Terraform outputs, and workspace configuration.
- **[Resource Provisioner](DeveloperGuide/Architecture/ResourceProvisioner.md)** — Processes workspace resource requests, updates Terraform configuration in the infrastructure repository, and creates pull requests.
- **Azure DevOps Terraform pipeline** — Applies the infrastructure changes from the repository after its pull-request workflow.

See the [workspace provisioning walkthrough](DeveloperGuide/Architecture/WorkspaceProvisioning.md) for the end-to-end resource lifecycle, the [developer overview](DeveloperGuide/README.md) for the component diagram, and the [infrastructure setup guide](InstallationGuide/01-Create-Repositories.md) for repository configuration.



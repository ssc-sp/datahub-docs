# Workspace provisioning

Workspace provisioning turns a request in the DataHub portal into a reviewed Terraform change in the infrastructure repository, then deploys it through Azure DevOps.

## Repositories and responsibilities

| Component | Responsibility |
| --- | --- |
| [DataHub Resource Modules](https://github.com/ssc-sp/datahub-resource-modules) | Versioned source of Terraform templates and reusable Terraform modules. |
| Infrastructure repository | Stores generated Terraform for each workspace, normally under `terraform/projects/<workspace-acronym>`, along with its backend configuration. Core infrastructure can also be stored in this repository. |
| Resource Provisioner | Validates resource-run requests, copies and configures selected templates in the workspace project, and opens a pull request. It prepares the Terraform change; it does not apply it. |
| Azure DevOps pipeline | Reviews and applies the Terraform change according to the repository's pull-request and pipeline policies. |
| Infrastructure Functions | Consume Terraform outputs and update DataHub workspace metadata and resource records. |

## End-to-end flow

```mermaid
flowchart LR
    User[Workspace user or administrator] --> Portal[DataHub portal]
    Portal -->|Resource-run request| Queue{{Service Bus}}
    Queue --> Function[ResourceRunRequest Function]
    Function --> Provisioner[Resource Provisioner]

    subgraph Modules["datahub-resource-modules"]
        Templates[Selected templates]
        ModulesCode[Reusable Terraform modules]
        Templates -->|Terraform module references| ModulesCode
    end

    subgraph Infrastructure["Infrastructure repository"]
        WorkspaceFiles["terraform/projects/<workspace-acronym>"]
        PR[Workspace branch and pull request]
        WorkspaceFiles --> PR
    end

    Provisioner -->|Read selected templates| Templates
    Provisioner -->|Write generated files| WorkspaceFiles
    PR -->|Review and merge| Pipeline[Azure DevOps Terraform pipeline]
    Pipeline -->|terraform init, validate, apply| Azure[Azure workspace resources]
    Azure -->|Terraform outputs| Queue
    Queue --> OutputHandler[TerraformOutputHandler]
    OutputHandler -->|Update workspace metadata| Portal
```

## Provisioning steps

1. **Request resources in the portal.** For a new workspace, DataHub records the workspace and sends a resource-run request through Service Bus. The request identifies the workspace and the Terraform templates to run. Later resource runs can add or update resources for an existing workspace.
2. **Receive and validate the request.** The `ResourceRunRequest` Azure Function consumes the queue message, deserializes it as a `CreateResourceRunCommand`, and validates it before handing it to the Resource Provisioner.
3. **Prepare the repositories.** The Resource Provisioner fetches the requested version of the module repository and the infrastructure repository. It checks out or creates a workspace branch for the requested workspace.
4. **Generate the workspace Terraform.** For each requested template, the provisioner copies the template files into `terraform/projects/<workspace-acronym>`, substitutes applicable version placeholders, and generates workspace-specific variable and backend configuration.
5. **Open a pull request.** The provisioner commits and pushes the generated files on the workspace branch, then opens a pull request against the infrastructure repository's main branch. The portal can use the pull-request details and status to inform the requester and administrators.
6. **Review and deploy.** After the pull request is approved and merged according to repository policy, the Azure DevOps pipeline processes the changed workspace, initializes and validates Terraform, and applies the configuration. Each workspace has its own project directory and Terraform state.
7. **Process Terraform outputs.** The pipeline sends Terraform outputs through the configured queue. `TerraformOutputHandler` consumes them and updates DataHub's workspace metadata and resource records.

## How templates and modules work together

The [module repository](https://github.com/ssc-sp/datahub-resource-modules) separates **templates** from **modules**:

- A **template** represents a resource run that the portal or another caller can request. The provisioner uses the template name to find the corresponding folder under `templates/`.
- A template folder typically contains a `readme.md`, a `<template-name>.tf` file, and a `<template-name>.variables.tf.json` file. The `.tf` file defines the Terraform configuration for that resource run, commonly by referencing one or more reusable modules. The variables file describes template-specific inputs.
- A **module** under `modules/` contains reusable Terraform implementation. Templates compose or configure these modules; the provisioner copies the template configuration into the workspace's infrastructure project, and the Terraform pipeline later executes it.
- The new-project template establishes the base workspace configuration. Additional templates add or update resource types, such as Databricks or App Service.
- The module repository is versioned independently from the infrastructure repository. The provisioner selects the module-repository ref based on the workspace version, so generated Terraform can refer to a consistent version of the modules.

Template variable files should contain only variables specific to that template. Shared inputs are defined centrally, with the main resource-group module as the documented exception. The provisioner also generates the workspace-specific variable and backend files needed by the Terraform project.

## Related documentation

- [Resource Provisioner architecture](./ResourceProvisioner.md)
- [Module repository provisioning flow](../Resourcing/module-repository-provisioning-flow.md)
- [Resource-run message and lifecycle](../Resourcing/Resourcing-Resource-Runs.md)
- [Project infrastructure pipeline setup](../../InstallationGuide/08-Project-Pipelines-Setup.md)
  
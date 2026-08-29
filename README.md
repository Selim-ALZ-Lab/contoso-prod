# Azure Landing Zones Accelerator Starter Module for Terraform - Azure Verified Modules Complete Multi-Region

This module is part of the Azure Landing Zones Accelerator solution. It is a complete multi-region implementation of the Azure Landing Zones Platform Landing Zone for Terraform.

It deploys a hub and spoke virtual network or Virtual WAN architecture across multiple regions.

The module deploys the following resources:

- Management group hierarchy
- Azure Policy definitions and assignments
- Role definitions
- Management resources, including Log Analytics workspace and Automation account
- Hub and spoke virtual network or Virtual WAN architecture across multiple regions
- DDOS protection plan
- Private DNS zones

## Usage

The module is intended to be used with the [Azure Landing Zones Accelerator](https://aka.ms/alz/acc). Head over there to get started.

>NOTE: The module can be used independently if needed. Example `tfvars` files can be found in the `examples` directory for that use case.

### Running Directly

#### Run the local examples

Create a `terraform.tfvars` file in the root of the module directory with the following content, replacing the placeholders with the actual values:

```hcl
starter_locations            = ["uksouth", "ukwest"]
subscription_id_connectivity = "00000000-0000-0000-0000-000000000000"
subscription_id_identity     = "00000000-0000-0000-0000-000000000000"
subscription_id_management   = "00000000-0000-0000-0000-000000000000"
```

##### Hub and Spoke Virtual Networks Multi Region

```powershell
terraform init
terraform apply -var-file ./examples/full-multi-region/hub-and-spoke-vnet.tfvars
```

##### Virtual WAN Multi Region

```powershell
terraform init
terraform apply -var-file ./examples/full-multi-region/virtual-wan.tfvars
```

## Troubleshooting

### `terraform init` fails with `403 ... AuthorizationFailure` on the state storage account

Symptom, seen in the `CI / Validate Terraform Plan` and `CD / Plan with Terraform` jobs during the
`Terraform Init` step:

```text
Error: Failed to get existing workspaces: listing blobs: executing request: unexpected status 403
(403 This request is not authorized to perform this operation.)
with AuthorizationFailure: This request is not authorized to perform this operation.
```

This error is raised by the Azure Storage data plane before any Terraform configuration in this
repository is evaluated, so it cannot be fixed by changing the Terraform code or the `tfvars` files.
The workflows authenticate to the backend with OIDC and Microsoft Entra ID
(`ARM_USE_OIDC` and `ARM_USE_AZUREAD` are set to `true` by the reusable workflows in the
`contoso-prod-templates` repository), and the failure means that the request to the state storage
account (`BACKEND_AZURE_STORAGE_ACCOUNT_NAME`) was rejected. Check the following, in this order:

1. **Storage account networking (most common cause).** The `AuthorizationFailure` error code is
   returned when the account firewall blocks the caller. GitHub-hosted runners use ephemeral public
   IP addresses, so an IP allow list will stop working as soon as the runner IP changes. In the
   state storage account, under **Networking**, either enable public network access from all
   networks, or keep the firewall and run the workflows on a self-hosted runner / Azure DevOps
   agent that is on an allowed virtual network or IP range.
2. **Data plane role assignment.** The federated identity used by the workflows
   (`AZURE_CLIENT_ID` in the `contoso-prod-plan` and `contoso-prod-apply` environments) needs
   `Storage Blob Data Owner` (or `Storage Blob Data Contributor`) on the state storage account or
   container. `Contributor` on the resource group alone is not sufficient when
   `ARM_USE_AZUREAD` is enabled. A missing role assignment is reported as
   `AuthorizationPermissionMismatch` rather than `AuthorizationFailure`.
3. **Environment variables.** Confirm that `BACKEND_AZURE_RESOURCE_GROUP_NAME`,
   `BACKEND_AZURE_STORAGE_ACCOUNT_NAME`, `BACKEND_AZURE_STORAGE_ACCOUNT_CONTAINER_NAME`,
   `AZURE_CLIENT_ID`, `AZURE_SUBSCRIPTION_ID` and `AZURE_TENANT_ID` still point at the correct
   state storage account and identity, and that the federated credential subject matches the
   repository, branch and environment used by the workflow.

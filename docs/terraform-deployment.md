# Terraform deployment

The Terraform configuration requires Terraform `>= 1.8, < 2.0`, AzureRM `~> 4.30.0`, and AzureAD `~> 2.38.0`. It creates the resource group, supporting services, classic Foundry hub/project, and demonstration role assignments. This sample uses a **classic hub-based project**, not the newer Foundry resource/project model. Some newer capabilities require a Foundry project; see [project migration guidance](https://learn.microsoft.com/en-us/azure/foundry-classic/how-to/migrate-project) and [agent migration guidance](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate).

![Terraform deployment guidance](assets/images/terraform-infrastructure.png){ loading=lazy }

## Configure variables

The repository tracks an example `terraform.tfvars`. Create a separate untracked `local.tfvars` and supply every required variable from [`variables.tf`](https://github.com/Cloud2BR-MSFTLearningHub/AI-Agent-Infra-Blueprint/blob/main/terraform-infrastructure/variables.tf). Do not commit environment-specific values. Replace all placeholders below with valid, unique names and object IDs:

```hcl
subscription_id        = "<subscription-id>"
location               = "East US"
resource_group_name    = "<resource-group-name>"
keyvault_name          = "<unique-key-vault-name>"
aiservices_name        = "<ai-services-name>"
aifoundry_name         = "<hub-name>"
aifoundryproject_name  = "<project-name>"
storage_account_name   = "<unique-storage-account-name>"
openai_account_name    = "<openai-account-name>"
search_service_name    = "<unique-search-service-name>"
developer_principal_id = "<developer-object-id>"
openai_user_object_id  = "<openai-user-object-id>"
```

Use Azure CLI to find Entra user object IDs when required:

```sh
az ad user list --query "[].{Name:displayName, ObjectId:id, Email:userPrincipalName}" --output table
```

## Deploy sequence

```mermaid
flowchart LR
  A[az login] --> B[terraform init]
  B --> C[terraform plan]
  C --> D{Review changes}
  D -->|Approved| E[terraform apply]
  D -->|Not ready| F[Revise configuration]
  E --> G[Configure connections, models, and search index as needed]
```

```sh
cd terraform-infrastructure
az login
terraform init
terraform plan -var-file local.tfvars
terraform apply -var-file local.tfvars
```

!!! warning
    Creating the role assignments requires `Microsoft.Authorization/roleAssignments/write`; Contributor alone is insufficient. The template's `azuread_user.current` lookup expects the logged-in principal to be a user and can fail for a service principal. Review the Terraform plan before applying it. The template creates billable Azure resources, including Azure AI Search with the `standard` SKU and Azure OpenAI. Validate regional availability, quotas, service pricing, resource names, and role assignments first.

## Remove the demonstration

When the demonstration is no longer required, review dependent resources and then remove Terraform-managed infrastructure:

```sh
terraform destroy -var-file local.tfvars
```

See the source [Terraform guide](https://github.com/Cloud2BR-MSFTLearningHub/AI-Agent-Infra-Blueprint/blob/main/terraform-infrastructure/README.md), [main configuration](https://github.com/Cloud2BR-MSFTLearningHub/AI-Agent-Infra-Blueprint/blob/main/terraform-infrastructure/main.tf), and [outputs](https://github.com/Cloud2BR-MSFTLearningHub/AI-Agent-Infra-Blueprint/blob/main/terraform-infrastructure/outputs.tf) for the complete implementation.
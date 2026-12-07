# Architecture and access

The blueprint creates a classic hub and project, Azure OpenAI and Azure AI Search resources, plus supporting Key Vault and Storage resources. It does not create project connections, models, a search index, or an agent. Terraform also assigns the supplied principal IDs to the demonstration roles.

This sample uses a **classic hub-based project**, not the newer Foundry resource/project model. Some newer capabilities require a Foundry project; see [project migration guidance](https://learn.microsoft.com/en-us/azure/foundry-classic/how-to/migrate-project) and [agent migration guidance](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate).

![Blueprint resource overview](assets/images/architecture-overview.png){ loading=lazy }

## Resource topology

```mermaid
flowchart TB
  RG[Resource group] --> KV[Key Vault]
  RG --> SA[Storage account]
  RG --> AOAI[Azure OpenAI account]
  RG --> SEARCH[Azure AI Search service]
  RG --> AI[Azure AI Services account]
  AI --> HUB[AI Foundry hub]
  SA --> HUB
  KV --> HUB
  HUB --> PROJECT[AI Foundry project]
  PROJECT -. Optional manual connection .-> AOAI
  PROJECT -. Optional manual connection .-> SEARCH
```

| Resource | Purpose in this blueprint |
| --- | --- |
| Resource group | Provides the shared lifecycle boundary for the demonstration resources. |
| Azure AI Services and AI Foundry hub/project | Hosts the Foundry foundation and the project where agent work is organized. |
| Azure OpenAI | Supplies model deployments after infrastructure provisioning. |
| Azure AI Search | Supports search and retrieval scenarios after an index is created. |
| Key Vault and Storage | Supply supporting secret and storage capabilities to the hub. |

## Required access

The Terraform configuration creates role assignments at the resource-group scope for the principal IDs provided in `terraform.tfvars`.

| Role | Intended purpose |
| --- | --- |
| `Azure AI Developer` | Allows the designated developer principal to work with Azure AI resources. |
| `Cognitive Services OpenAI User` | Allows the configured OpenAI user principal to use Azure OpenAI. |

!!! warning
    Creating role assignments requires `Microsoft.Authorization/roleAssignments/write`; Contributor alone is insufficient. Confirm the correct principal type and least-privilege scope before applying. This demo uses resource-group scope; production implementations often need more deliberate role boundaries and managed identities.

## Post-provisioning actions

After Terraform creates the infrastructure, deploy a suitable chat model such as GPT-4o-mini, deploy an embedding model appropriate for the selected approach, and create the Azure AI Search index. Model availability, deployment names, and quotas vary by region and subscription.
# Azure AI Agent: <br/> Infrastructure Blueprint - Deployment Guide

Costa Rica

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-06

----------

> `How we move from basic coding all the way to AI agents?`

```mermaid
flowchart LR
    A[Scripting: Line-by-line instructions] --> B[Machine Learning: Packages + statistical foundations]
    B --> C[LLMs: Reasoning, understanding, human-like responses]
    C --> D[Agents: LLMs with ability to act]

    %% Styling
    classDef step fill:#4a90e2,stroke:#333,stroke-width:2px,color:#fff,font-weight:bold;
    class A,B,C,D step;

    %% Extra notes
    A:::step
    B:::step
    C:::step
    D:::step
```

> - We all `start with scripting`, no matter the language, it’s the first step. `Simple/complex instructions, written line by line`, to get something done
> - Then comes `machine learning`. At this stage, we’re not reinventing the math, we’re `leveraging powerful packages built on deep statistical and mathematical foundations.` These tools let us `automate smarter processes, like reviewing claims with predictive analytics. You’re not just coding anymore; you’re building systems that learn and adapt.`
> - `LLMs`. This is what most people mean when they say `AI.` Think of `yourself as the architect, and the LLM as your strategic engine. You can plug into it via an API, a key, or through integrated services. It’s not just about automation, it’s about reasoning, understanding, and generating human-like responses.`
> - And finally, `agents`. These are LLMs with the `ability to act`. They don’t just respond, `they take initiative. They can create code, trigger workflows, make decisions, interact with tools, with other agents. It’s where intelligence meets execution`

> [!IMPORTANT]
> This sample uses a **classic hub-based project**, not the newer Foundry resource/project model. Some newer capabilities require a Foundry project; see [project migration guidance](https://learn.microsoft.com/en-us/azure/foundry-classic/how-to/migrate-project) and [agent migration guidance](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/migrate). Terraform provisions resources only: it does not create project connections, model deployments, a search index, or an agent.

> [!TIP]
> Please `clone/download` this repository to use this configuration as a blueprint.

> [!IMPORTANT]
> This example is based on a `public network site and is intended for demonstration purposes only`. It showcases how several Azure resources can work together to achieve the desired result. Consider the section below about [Important Considerations for Production Environment](#important-considerations-for-production-environment).

<img width="1194" height="565" alt="image" src="https://github.com/user-attachments/assets/c8730a94-df95-4682-8b82-483c50194973" />

From [Ignite 2024: Announcing the Azure AI Foundry SDK](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/ignite-2024-announcing-the-azure-ai-foundry-sdk/4295862)

<details>
<summary><b>List of References </b> (Click to expand)</summary>

- [Azure AI Foundry: Your AI App and agent factory](https://azure.microsoft.com/en-us/blog/azure-ai-foundry-your-ai-app-and-agent-factory/)
- [Microsoft Build 2025: The age of AI agents and building the open agentic web](https://blogs.microsoft.com/blog/2025/05/19/microsoft-build-2025-the-age-of-ai-agents-and-building-the-open-agentic-web/)
- [Azure AI Foundry Agent Service documentation](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)
- [What are the resource providers for Azure services](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-services-resource-providers)
- [Role-based access control for Azure OpenAI in Azure AI Foundry Models](https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/role-based-access-control)
- [Quickstart: Deploy Azure AI Search service using Terraform](https://learn.microsoft.com/en-us/azure/search/search-get-started-terraform)
- [azurerm_ai_foundry_project](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/ai_foundry_project)
- [azure ai agent](https://github.com/nileshvj2/azure_ai_agent_workshop) - SMC workshop

</details>

<details>
<summary><b>Table of Content </b> (Click to expand)</summary>

- [Overview](#overview)
- [Important Considerations for Production Environment](#important-considerations-for-production-environment)

</details>

## Overview 

> Below are the resources set up in Azure via Terraform. Please [follow this guide](./terraform-infrastructure/) to deploy the listed resources:

<div align="center">
  <img src="https://github.com/user-attachments/assets/7aed9e41-cf9a-4c34-a49c-94a55236bffc" alt="Centered Image" style="border: 2px solid #4CAF50; border-radius: 5px; padding: 5px;"/>
</div>

1. **Azure AI Foundry** `Hub and Project`
2. **Connections**: Configure the Azure OpenAI and Azure AI Search connections separately if your chosen project and agent approach require them; the Terraform does not create these connections.
3. **Azure Infrastructure Components:**
    - **Azure Key Vault**: Securely store and manage secrets, keys, and certificates.
    - **Azure Storage Account**: Provides a scalable storage solution for AI-related data.
    - **Resource Group**: Centralized management for deployed Azure resources.
4. **Permissions assigned in Azure AI Foundry:**
    - `Azure AI Developer` permission for AI project/resource group level.
    - `Cognitive Services OpenAI User` permission at resource group level.
5. **Post-Provisioning Steps**:
    - **Deploy GPT-4o-mini** (or another model supported by your chosen region, quota, and agent approach) 🡢 `AFTER provisioning Azure Open AI`.
    - **Deploy a supported embedding model if needed** 🡢 `AFTER provisioning Azure Open AI` using the appropriate model deployment approach.
    - **Create Azure AI Search Index** 🡢 `AFTER provisioning Azure AI Search`.

## Important Considerations for Production Environment

<details>
  <summary>Public Network Site</summary>
  
  > This example is based on a public network site and is intended for demonstration purposes only. It showcases how several Azure resources can work together to achieve the desired result.

</details>

<details>
  <summary>Private Network Configuration</summary>

 > For enhanced security, consider configuring your Azure resources to operate within a private network. This can be achieved using Azure Virtual Network (VNet) to isolate your resources and control inbound and outbound traffic. Implementing private endpoints for services like Azure Blob Storage and Azure Functions can further secure your data by restricting access to your VNet.

</details>

<details>
  <summary>Security</summary>

  > Ensure that you implement appropriate security measures when deploying this solution in a production environment. This includes: <br/>
  >
  > - Securing Access: Use Microsoft Entra ID (formerly Azure Active Directory) for authentication and role-based access control (RBAC) to manage permissions. <br/>
  > - Managing Secrets: Store sensitive information such as connection strings and API keys in Azure Key Vault. <br/>
  > - Data Encryption: Enable encryption for data at rest and in transit to protect sensitive information.

</details>

<details>
  <summary>Scalability</summary>

  > While this example provides a basic setup, you may need to scale the resources based on your specific requirements. Azure services offer various scaling options to handle increased workloads. Consider using: <br/>
  >
  > - Auto-scaling: Configure auto-scaling for Azure Functions and other services to automatically adjust based on demand. <br/>
  > - Load Balancing: Use Azure Load Balancer or Application Gateway to distribute traffic and ensure high availability.

</details>

<details>
  <summary>Cost Management</summary>

  > Monitor and manage the costs associated with your Azure resources. Use Azure Cost Management and Billing to track usage and optimize resource allocation.

</details>

<details>
  <summary>Compliance</summary>

  > Ensure that your deployment complies with relevant regulations and standards. Use Azure Policy to enforce compliance and governance policies across your resources.
</details>

<details>
  <summary>Disaster Recovery</summary>
   
> Implement a disaster recovery plan to ensure business continuity in case of failures. Use Azure Site Recovery and backup solutions to protect your data and applications.

</details>

> [!NOTE]
> Please note that `these demos are intended as a guide and are based on my personal experiences. For official guidance, support, or more detailed information, please refer to Microsoft's official documentation or contact Microsoft directly`: [Microsoft Sales and Support](https://support.microsoft.com/contactus?ContactUsExperienceEntryPointAssetId=S.HP.SMC-HOME)

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-39-limegreen" alt="Total views">
  <p>Refresh Date: 2025-07-17</p>
</div>
<!-- END BADGE -->

---
title: Business Central AI Resources for Copilot Development
description: Learn how to choose between Microsoft-managed Business Central AI resources and your own Azure OpenAI subscription for Copilot in Marketplace extensions.
author: pborring
ms.author: solsen
ms.reviewer: solsen
ms.topic: article
ms.collection:
  - get-started
  - bap-ai-copilot
ms.date: 12/01/2026
ms.update-cycle: 180-days
ai-usage: ai-assisted
---

# Business Central AI resources (preview)

[This article is prerelease documentation and is subject to change.]

A key feature of the [!INCLUDE [prod_short](includes/prod_short.md)] developer tools for Copilot is that [!INCLUDE [prod_short](includes/prod_short.md)] partners can use Large Language Models (LLMs) via Microsoft-managed Azure OpenAI resources for their Marketplace extensions that extend Copilot in Business Central. This approach eliminates the need to independently procure and manage Azure OpenAI subscriptions for customers.

Using the [!INCLUDE [prod_short](includes/prod_short.md)] AI resources is the default and recommended approach.

In certain cases, partners or customers might need to use their own Azure OpenAI (AOAI) subscription for production environments, or when developing and testing in sandbox environments. [!INCLUDE [prod_short](includes/prod_short.md)] developer tools for Copilot fully support this option when specific requirements make it necessary.

[!INCLUDE [preview-note](~/../shared-content/shared/preview-includes/preview-note-d365.md)]

## Supported models

Starting in late November and early December 2026, the chat model used by [!INCLUDE [prod_short](includes/prod_short.md)] AI resources is being updated to GPT-5.6-Ceres. The update brings improved quality and performance and rolls out gradually to environments across all regions.

|Azure OpenAI model|Supported|
|------------------|---------|
|GPT-5.6-Ceres|Rolling out. Used after an environment receives the update.|
|GPT-4.1|Available only until the rollout of GPT-5.6-Ceres is complete.|
|GPT-4.1-mini|Available only until the rollout of GPT-5.6-Ceres is complete.|

We recommend evaluating your features after the update to verify their behavior and accuracy. Update your prompt instructions if needed. If you use your own Azure OpenAI subscription to access models of your choice, this update doesn't affect you.

Learn more about Azure OpenAI models in [Azure OpenAI models](/azure/ai-services/openai/concepts/models?tabs=global-standard%2Cstandard-chat-completions).

## Benefits of relying on the [!INCLUDE [prod_short](includes/prod_short.md)] AI resources

Using the AI resources provides several benefits, including:

- *Reduced operational overhead*<br>
Avoid the need to handle infrastructure management, updates, monitoring, troubleshooting, or maintenance of custom Azure OpenAI subscriptions, freeing up resources to focus on core business operations and providing value-adding IP to customers.
- *Simplified onboarding*<br>
Quickly integrate AI capabilities into your solutions without having to navigate the complexities of setting up and managing your own Azure OpenAI subscription.
- *Improved reliability*<br>
Proactive scaling, throttling, load balancing, and fault tolerance measures, ensuring consistent performance during peak demand.
- *Enhanced security compliance*<br>
Built-in compliance measures and governance, including robust protection from malicious and harmful content, ensuring compliance with data residency requirements, reducing the burden of ensuring regulatory compliance for ISVs.
- *Streamlined experience for customers*<br>
Customers experience a more seamless AI resource management process, avoiding the need to maintain different configurations for separate ISV solutions.

## Consumption-based customer billing when using [!INCLUDE [prod_short](includes/prod_short.md)] AI resources

By using the [!INCLUDE [prod_short](includes/prod_short.md)] AI resources, you can deliver a cohesive AI consumption tracking and billing experience for [!INCLUDE [prod_short](includes/prod_short.md)] customers. Customers who use AI resources across multiple AI-enabled solutions built with [!INCLUDE [prod_short](includes/prod_short.md)] developer tools for Copilot benefit from a unified approach to AI consumption monitoring and invoicing, thereby they avoid the need to reconcile multiple invoices or metrics from separate ISVs.

This allows customers to:

- Track AI consumption at a granular level, per Copilot feature.
- Receive a consolidated invoice for AI consumption.

[!INCLUDE [prod_short](includes/prod_short.md)] AI resources are billed in alignment with Copilot Studio message billing, and follow the AI Tools rates, that depends on the underlying language model of the Copilot feature prompts.

The following table lists the documented rates for the models used before the GPT-5.6-Ceres update. These rates don't establish the rate for GPT-5.6-Ceres. Review the billing guidance linked below for current rates.

|Business Central AI resources model|AI Tools rate|
|-----------------------------------|-------------|
|GPT-4.1|Standard|
|GPT-4.1-mini|Basic|

Learn more about the rates under AI Tools in [Billing rates and management](/microsoft-copilot-studio/requirements-messages-management#message-scenarios).

> [!NOTE]
> It's important to note that the AI billing model isn't intended to replace the existing Marketplace monetization pathway for [!INCLUDE [prod_short](includes/prod_short.md)] apps. Instead, it serves as another option to simplify AI consumption for customers and partners, with the Marketplace monetization option available to ISVs to monetize their intellectual property (IP).

### Gracefully handle errors if there is overconsumption

When using [!INCLUDE [prod_short](includes/prod_short.md)] AI resources, developers can easily react and handle cases of overconsumption. Overconsumption can happen, for example, when the customer provides nonvalid billing information, or when a user is using AI resources too fast.

To identify and handle these scenarios, developers can use the codeunit `AOAI Operation Response`, which is returned when using the [!INCLUDE [prod_short](includes/prod_short.md)] developer tools for Copilot.

Here are some examples of using an instance of `AOAI Operation Response` to identify errors related to AI consumption.

|AL code check|scenario|
|-----------------------------------|-------------|
|`AOAIOperationResponse.IsSuccess()`|The operation was successful and no more error handling is needed.|
|`AOAIOperationResponse.GetStatusCode() = 402`|The operation wasn't successful because the current Microsoft Entra tenant ran out of AI resources and has no valid billing setup.|
|`AOAIOperationResponse.GetStatusCode() = 429`|The current user is issuing requests to Copilot too fast. This can be an indication of automations or scheduled tasks that the user isn't aware of. This error disappears after a few seconds.|
|`AOAIOperationResponse.GetStatusCode() = 503`|The [!INCLUDE [prod_short](includes/prod_short.md)] backend is temporarily unavailable; this is a rare occurrence and typically transient.|

## Use your own subscription with customers

For most ISVs, the default [!INCLUDE [prod_short](includes/prod_short.md)] AI resources are enough, However, if you have needs that aren't fulfilled with the [!INCLUDE [prod_short](includes/prod_short.md)] AI resources, such as specific models including fine-tuned ones, you can bring your own (BYO) subscription to customers. If that's the case, the ISV is responsible for the deployment, maintenance, scaling, and security of the service - and the billing of AI resources to customers.

### Choose models for EU customers

When you use your own Azure OpenAI subscription for customers in the European Union (EU), evaluate the legal and regulatory requirements that apply to your solution, including the EU AI Act. Before you select a model, review whether its capabilities support those requirements. Availability in an Azure region isn't an assurance that your solution complies with applicable requirements.

Learn more about the EU AI Act in [Microsoft's EU AI Act guidance](https://www.microsoft.com/en/trust-center/compliance/eu-ai-act). For model-specific support for identifying AI-generated content, review [Content provenance](/azure/foundry/responsible-ai/content-safety/provenance-disclosure). You're responsible for evaluating and meeting the transparency obligations that apply to your solution.

Also check the model's regional availability and deployment options in [Foundry Models sold by Azure](/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure). Review where prompts and responses are processed in [Deployment types in Microsoft Foundry Models](/azure/foundry/foundry-models/concepts/deployment-types) against your customers' data residency requirements.

## Differences between [!INCLUDE [prod_short](includes/prod_short.md)] AI resources and custom Azure OpenAI subscriptions

By using the [!INCLUDE [prod_short](includes/prod_short.md)] developer tools for Copilot, partners can easily get access to AI resources when they extend Copilot in [!INCLUDE [prod_short](includes/prod_short.md)].

[!INCLUDE [prod_short](includes/prod_short.md)] AI resources are identical to those used in base application Copilot features and are the recommended default option. Partners, however, might sometimes need to use their own or customer-owned Azure OpenAI subscription in production environments when they have specific requirements. The following section provides an overview of the major differences between using the AI resources in the toolkit and using your own Azure OpenAI subscription and model deployment.
<br><br>

|Area|Business Central AI resources|Your own AOAI subscription|
|----|-----------------------------|--------------------------|
|Deployment|Microsoft manages the AI resources. <br><br>We ask you to have an active Azure OpenAI subscription for sign-up, but no model. | You must handle deploying models, keep them up to date, set up Azure subscriptions, take care of geography and data residency, etc. <br><br>You're charged for deployed models even if they aren't used.|
|Model support|Production-ready models and their preview equivalents are available. Microsoft manages model availability, including the gradual update to GPT-5.6-Ceres. Review [Supported models](#supported-models) for rollout details. <br><br> Get notified via developer telemetry when new models are coming, and old models are obsoleted. When models are no longer supported, partners are accountable for migrating to newer models and model versions as dictated by Microsoft within communicated SLA.<br><br>Embeddings aren't yet available.|Choose from the Azure OpenAI models available for your region and deployment type. For EU customers, review the [model selection guidance](#choose-models-for-eu-customers). <br><br>Follow Azure OpenAI model deprecation timelines. <br><br>Embeddings and fine tuning are available depending on your model.|
|Responsible AI|Azure OpenAI content filters predefined by Business Central. <br><br>Microsoft automatically appends safeguard prompts to your system prompt that increase protection against typical harms such as generation of harmful content and prompt injection attacks.|Azure OpenAI content filters, configurable by you. <br><br>Microsoft automatically appends safeguard prompts to your system prompt that increase protection against typical harms such as generation of harmful content and prompt injection attacks in Saas|
|Environments|SaaS only|Can be used in SaaS, and for testing in containers.|
|Billing|Microsoft charges the customer when they use AI. <br><br> Customers can track usage, set limits, and get a single, detailed invoice across Copilot features that use the toolkit AI resources. <br><br>You charge the customer for your IP.|You must track billing, split billing if multiple customers share the same subscription, manage spending limits, provide usage statistics etc.|
|Geographic availability|AI model endpoints are available in limited Azure geographies, managed by Microsoft, that might change over time. You can find the list of currently supported Azure geos [here](/dynamics365/business-central/ai-copilot-data-movement#how-data-movement-across-geographies-works). <br><br> Customer environments in all other geos connect to endpoints in the US and are managed by the data governance controls provided to administrators in Business Central.|Availability follows the general availability of the chosen model in Azure OpenAI. See [Azure OpenAI Models](/azure/ai-services/openai/concepts/models?tabs=global-standard%2Cstandard-chat-completions) for more.|

## Mandatory to migrate to newer models as older ones are deprecated

Models evolve and are replaced over time. By using the [!INCLUDE [prod_short](includes/prod_short.md)] AI resources, partners are accountable for migrating to newer models and model versions as dictated by Microsoft within the communicated SLA. Failure to do so can lead to Copilot features using the deprecated model in [!INCLUDE [prod_short](includes/prod_short.md)] AI resources to no longer work in production.

## Using the [!INCLUDE [prod_short](includes/prod_short.md)] AI resources and your own subscription in AL

The default and recommended approach is to use the developer toolkit AI resources when extending Copilot in [!INCLUDE [prod_short](includes/prod_short.md)]. All you need to do is to authenticate with the `SetManagedResourceAuthorization` method in the [AI Module AzureOpenAI](/dynamics365/business-central/application/system-application/codeunit/system.ai.azure-openai) codeunit.

The deployment selector used in the following examples is an AL API identifier. Its name alone doesn't identify the underlying model deployed by Microsoft.

```al
// Example of using the default toolkit AI resources in AL 
AzureOpenAI.SetManagedResourceAuthorization(Enum::"AOAI Model Type"::"Chat Completions", AOAIDeployments.GetGPT41Latest());
```

View more examples in [BCTech samples](https://github.com/microsoft/BCTech/tree/master/samples/AzureOpenAI).

> [!NOTE]
> The previous signature of `SetManagedResourceAuthorization` that required `AzureOpenAIAccountName` and `AzureOpenAIApiKey` parameters is obsolete. Partners no longer need to provide their own Azure OpenAI subscription details when using the [!INCLUDE [prod_short](includes/prod_short.md)] AI resources.

If you instead want to use your own subscription, whether for a customer, or just when you develop or test, you must authenticate with your own subscription using the `SetAuthorization` method.

```al
// Example of using your own Azure OpenAI subscription in AL 
AzureOpenAI.SetAuthorization(Enum::"AOAI Model Type"::"Chat Completions",GetEndpoint(),GetDeployment(),GetApiKey());
```

## Use your own subscription during development

The [!INCLUDE [prod_short](includes/prod_short.md)] AI resources can only be used in customer production environments. Therefore, it's recommended that partners create and use their own Azure OpenAI subscriptions as part of noncustomer usage, for example, when prototyping, developing, testing, and supporting AI capabilities.

> [!NOTE]
> You must have an Azure subscription in order to use the AI development toolkit in Business Central. If you don't have the Azure subscription, you might not use the AI development toolkit in Business Central. Azure OpenAI Service is made available to customers under the terms governing their subscription to Microsoft Azure Services, including Product Terms such as the Universal License Terms applicable to Microsoft Generative AI Services and the product offering terms for Azure OpenAI. Review these terms carefully as they contain important conditions and obligations governing your use of Azure OpenAI Service. Unless otherwise indicated in the service, all Azure customers are eligible for access to Azure OpenAI models, and all uses consistent with the Product Terms and Code of Conduct are permitted. If you're using the AI development toolkit in Business Central to develop features that run on managed AI resources, you should enable app/extension-level telemetry, so we can directly communicate the underlying AI model changes to you in a timely manner.

The [!INCLUDE [prod_short](includes/prod_short.md)] developer tools for Copilot easily allow conditionally branching on the Azure OpenAI subscription used, for example, using the [!INCLUDE [prod_short](includes/prod_short.md)] AI resources when running in customer environments and a custom Azure OpenAI subscription for the rest.

### Code snippet

The following code snippet demonstrates how to use the `EnvironmentInformation` to use a custom Azure OpenAI subscription during prototyping, developing, and testing, and the [!INCLUDE [prod_short](includes/prod_short.md)] AI resources in customers production environments.

```al
If not EnvironmentInformation.IsSaaSInfrastructure() then
    AzureOpenAI.SetAuthorization(Enum::"AOAI Model Type"::"Chat Completions",GetEndpoint(),GetDeployment(),GetApiKey())
else
    AzureOpenAI.SetManagedResourceAuthorization(Enum::"AOAI Model Type"::"Chat Completions", AOAIDeployments.GetGPT41Latest());
```

## Samples

You can find further AL code examples on using and calling LLM resources on [https://aka.ms/BCTech](https://github.com/microsoft/BCTech/tree/master/samples/AzureOpenAI).

## Related information

[AI models for agents (preview)](../ai/ai-agent-models.md)  
[Integrating AI using Developer Tools for Copilot](ai-integration-landing-page.yml)  
[Transparency note: Developer tools for Copilot in Business Central](../ai/transparency-note-dev-tools-for-copilot.md)  
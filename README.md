# Getting Started with Microsoft AI  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Artificial intelligence is transforming every discipline—and Microsoft’s ecosystem makes it accessible to educators, researchers, and students across all fields.  
This tutorial introduces you to three Microsoft AI platforms: **Copilot**, **Microsoft Foundry**, and **Fabric**. You’ll learn how these services connect, how to verify your access, and how to begin working responsibly within each environment.  
The goal isn’t just to log in—it’s to understand how Microsoft AI tools fit together as part of a secure, ethical, and interdisciplinary foundation for applied AI learning.

## What You’ll Learn
- Verify and configure access to Microsoft Copilot, Microsoft Foundry, and Fabric.  
- Understand how these platforms connect to create a unified AI learning ecosystem.  
- Practice responsible onboarding by applying security, privacy, and ethical-use guidelines.  
- Complete your first system validation and record reflections in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).  

## Tools You’ll Use
- **Microsoft Copilot for Microsoft 365** – access and personalize AI-assisted writing and research.  
- **Microsoft Foundry** (formerly Azure AI Studio) – try out AI models in your browser.  
- **Microsoft Fabric** – organize and visualize datasets for AI-enabled learning.  

## Prerequisites
- A work or school Microsoft account.  
- Microsoft 365, and Fabric through your institution or the [60-day free trial](https://learn.microsoft.com/en-us/fabric/fundamentals/fabric-trial).  
- An Azure subscription for **Microsoft Foundry**. Azure bills you for the models you use, so check the price before you start.  
- **If you don’t see Copilot in Word, Excel, or PowerPoint:** it depends on your Microsoft 365 license. You can paste your text or table into [Copilot Chat](https://copilot.cloud.microsoft) and use the same prompts.  
- Basic familiarity with using browsers and cloud-based dashboards.  

## Hands-On Build

### Step 1 – Verify Access to Copilot  
**What:** Log into Microsoft 365 and confirm that Copilot features appear in Word, Excel, or PowerPoint.  
**Why:** Access verification ensures your institution’s Microsoft license supports AI-enabled tools.  
**Validate:** You can see the Copilot icon in at least one Microsoft 365 application, or you can open Copilot Chat.

### Step 2 – Confirm Access to Microsoft Foundry  
**What:** Visit [ai.azure.com](https://ai.azure.com) and sign in with your work or school account. Make sure the **New Foundry** switch is on.  
**Why:** Microsoft Foundry is where you try out AI models and build with them.  
**Validate:** The Foundry portal loads and you can see **Build** in the top right menu.

### Step 3 – Create a Project and Try a Model  
**What:** Select the project name in the upper-left corner, then **Create new project**. Next, go to **Build → Catalog → Model Catalog**, choose a chat model, and select **Deploy → Default settings**. When the playground opens, send a short question.  
**Why:** A project keeps your models and settings together. There is no free practice mode, so keep your tests short and delete the project when you finish.  
**Validate:** The model answers your question in the playground.

### Step 4 – Access Microsoft Fabric   
**What:** Navigate to [fabric.microsoft.com](https://fabric.microsoft.com) and sign in with the same credentials.  
**Why:** Fabric integrates data management, analytics, and visualization across Microsoft’s AI ecosystem.  
**Validate:** You can open a workspace, select **New item**, and see options such as Lakehouse, Notebook, and Report.

### Step 5 – See How the Tools Fit Together  
**What:** Read the overview of [connecting Foundry to Fabric](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/tools/fabric-iq). You do not need to set it up.  
**Why:** Fabric stores and organizes data, and a Foundry agent can answer questions about it. The connection is still in preview, can add costs, and can send data outside Azure. Ask your IT team before you connect real data.  
**Validate:** You can explain in one or two sentences what each tool does and what you would need to check before linking them.

### Step 6 – Review Safety Settings  
**What:** In Foundry, select **Build**, then **Guardrails**. Find the guardrail assigned to your model and read what it checks for.  
**Why:** Guardrails look for harmful content in what you send and what the model returns. They do not check for bias or factual errors, so you still need to review the results yourself.  
**Validate:** You can name the guardrail your model uses and at least two risks it covers.

### Step 7 – Explore Copilot Responsibly  
**What:** Ask Copilot in Word or Edge to summarize Microsoft’s Responsible AI Standard.  
**Why:** This step demonstrates how Copilot integrates trusted content while modeling ethical AI usage.  
**Validate:** The summary cites Microsoft sources and avoids unverifiable claims or sensitive data.

### Step 8 – Document Your Setup  
**What:** Record each completed validation step and reflection in `/deliverables/REFLECTION.md`.  
**Why:** Documentation supports accountability, reproducibility, and responsible AI practice.  
**Validate:** The file includes notes on verification results, configuration choices, and next steps.

## Responsible AI Checklist
| Principle | Onboarding Question |
|------------|----------------------|
| **Bias** | Are default AI tools using datasets that could reinforce bias? |
| **Consent** | Do all connected data sources comply with institutional policies? |
| **Provenance** | Can you trace where datasets and prompts originate? |
| **Accessibility** | Are platform interfaces and outputs usable for all learners? |
| **Contextual Risk** | Could connecting platforms expose sensitive or restricted data? |

## Validate & Troubleshoot
- **Can’t see Copilot?** Confirm your Microsoft 365 license includes Copilot or request access from your admin.  
- **Can’t create a Foundry project?** You need an Azure subscription and permission to create resources. Ask your IT team.  
- **Fabric workspace missing?** Check whether your organization provides Fabric, or start the free trial.  
- **Menus look different?** Check that the **New Foundry** switch is on.  

## Deliverable Checklist
- [ ] Verified Copilot access in Microsoft 365.  
- [ ] Confirmed Microsoft Foundry and Fabric access.  
- [ ] Reviewed the guardrail settings in Microsoft Foundry.  
- [ ] Recorded setup notes and reflections in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.

# 🔄 n8n CI/CD Pipeline: Multi-Environment Sync Manager

**Role:** DevOps / Automation Architect
**Status:** Internal Beta (WIP)
**Tech Stack:** n8n Public API, JavaScript (Regex), n8n Data Tables

![Status](https://img.shields.io/badge/Focus-DevOps-orange) ![Type](https://img.shields.io/badge/Tool-Internal-blue)

![n8n Workflow Screenshot](../images/SyncWorkflow.png)

## 📋 Executive Summary
**The Problem:**
Managing enterprise n8n instances requires moving workflows across environments (Dev $\rightarrow$ UAT $\rightarrow$ Production). Doing this manually is:
1.  **Time-consuming:** Exporting/Importing JSON files takes hours.
2.  **Error-prone:** Developers often forget to change API endpoints (e.g., `dev-api` to `prod-api`) or update sub-workflow IDs, breaking the production build.

**The Solution:**
I built a "Sync Manager" workflow that acts as a deployment pipeline. With a single click, it migrates selected workflows from the Development environment to the target environment. It programmatically "patches" the JSON code during transit to ensure all links and IDs are correct for the destination.

---

## ⚙️ Architecture & Logic

[Image of n8n deployment pipeline diagram]

### Key Capabilities

#### 1. Smart Dependency Mapping (JavaScript)
The workflow doesn't just copy nodes; it reads the code inside them.
* **API Endpoint Swapping:** Uses Regex to detect URLs like `api.dev.client.com` and automatically swaps them to `api.prod.client.com` based on the target environment.
* **Sub-Workflow ID Remapping:** If a workflow calls a sub-agent (e.g., "Call Legal Agent"), the Sync Manager looks up the Production ID of that agent and updates the node `parameters` automatically.

#### 2. State Management via Data Tables
* Uses n8n Data Tables to maintain a "Map" of workflow IDs across environments.
* *Logic:* "Does this workflow exist in Prod? If Yes $\rightarrow$ **Update**. If No $\rightarrow$ **Create New**."

#### 3. Automated Project & Tag Management
* Automatically moves the new workflow into the correct Project Folder (e.g., "Finance - Prod").
* Tags the workflow with the environment name for easy filtering.

---

## 🛠️ Deployment Logic (Snippet)
This workflow utilizes the n8n Public API to manipulate the JSON structure of other workflows.

```javascript
// Example logic used in the Transformation Node
if (targetEnv === "prod") {
   // Regex replaces dev subdomains with production domains
   node.parameters.url = node.parameters.url.replace(
     /(https?:\/\/)(?:.*?\\.)?(api\\.client\\.com)/g, 
     `$1${prefix}$2`
   );
}
```

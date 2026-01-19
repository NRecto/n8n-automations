# 🧠 Master Orchestrator: Multi-Agent Financial System

**Role:** AI Automation Engineer
**Stack:** n8n, LangChain, OpenAI (GPT-4o/5), Redis, Polymer (CMS)

![Agent Architecture](https://img.shields.io/badge/Architecture-Hub%20%26%20Spoke-blue) ![Memory](https://img.shields.io/badge/Memory-Redis-red)
![n8n Workflow Screenshot](../images/MasterAgent.png)


## 📋 Executive Summary
**The Challenge:**
Financial workflows require high precision. A generic AI agent cannot simultaneously be an expert in Legal Compliance, Credit Underwriting, and Investment Strategy without hallucinating or losing context.

**The Solution:**
I engineered a **Master Orchestrator Agent**. Instead of one AI trying to do everything, this "Master Brain" analyzes the user's intent and routes the query to specific **Specialist Agents** or **Execution Tools**.
* **Result:** Higher accuracy, strict adherence to guardrails, and modular scalability.

---

## ⚙️ System Architecture

The workflow operates on a **Hub-and-Spoke** model. The Master Node acts as the router, maintaining the conversation history in Redis while dispatching tasks.

```mermaid
graph TD
    User[User Input] -->|Webhook| Init{Initialization}
    Init -->|Fetch Dynamic Prompts| CMS[Polymer CMS]
    Init -->|Fetch Safety Rules| Guard[Guardrails Engine]
    Init --> Master[🤖 Master Orchestrator]

    subgraph "The Specialist Team (Tools)"
        Master -->|Legal Queries| Liam[⚖️ Liam: Legal Agent]
        Master -->|Valuation| Val[VH: Valuation Agent]
        Master -->|Credit Analysis| Claire[Cx: Credit Agent]
        Master -->|Risk/LTV| Uma[🛡️ Uma: Risk Agent]
        Master -->|Investments| Paul[wm: Wealth Agent]
        Master -->|Small Talk| Rich[👋 Richard: Generalist]
    end

    subgraph "Execution Tools (Actions)"
        Master -->|Draft PDF| ITS[Generate Term Sheet]
        Master -->|Create Report| SP[Generate Sightings Paper]
        Master -->|Calc Models| EFM[Generate Financial Model]
    end

    Master -->|Response| Output[Final Response]
```
## 🚀 Key Technical Features
### **1. Dynamic Prompt Injection**

Hardcoding system prompts into nodes makes maintenance difficult.

**My Approach:** I implemented a Get Woven Prompts workflow that fetches the latest persona instructions from an external CMS at runtime.

**Benefit:** Non-technical stakeholders can tweak the "Personality" of the agents without touching the n8n codebase.

### **2. Context-Aware Tool Routing**

The Master Agent is engineered with strict descriptions to prevent tool overlap.

**Example:** "Use 'Uma' ONLY for risk/underwriting. Do not use if user mentions 'Richard'."

**Data Handling:** The Orchestrator automatically extracts and passes the DealId and Token to sub-agents, ensuring every sub-agent knows exactly which financial deal is being discussed.

### **3. Enterprise Guardrails**

Before the AI processes any text, it runs through a Guardrail workflow. This ensures that no sensitive financial data is leaked and that the bot refuses to answer out-of-scope questions (e.g., political advice) before they even reach the LLM.

###  **4. Redis Memory Management**

Uses Redis to store session history, allowing for long-running conversations where the AI remembers details mentioned 50 messages ago.

## 🛠️ How to Use This Workflow

**Prerequisites:** An n8n instance with LangChain nodes enabled.

**Environment:** Requires Redis credentials and an OpenAI API key.

**Sub-Workflows:** This is a "Parent" workflow. It requires the sub-workflows (tools) to be present in your instance to function.
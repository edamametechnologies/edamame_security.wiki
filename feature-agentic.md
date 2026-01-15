
AI
==




* [🔐 AI](#-ai)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Agent – Automated Security Management](#1--agent--automated-security-management)
		* [2. 🔧 MCP Server – External AI Integration](#2--mcp-server--external-ai-integration)
	* [📋 Contents](#-contents)

---

![Feature: agentic](https://img.shields.io/badge/Feature%3A%20agentic-blue)

# 🔐 AI


> **Overview**
> Intelligent security automation that analyzes and resolves security issues automatically using Large Language Models. Features two dedicated subtabs: Agent for automated security management with Cloud LLM or your own API keys, and MCP Server for external AI tool integration.

## ⚙️ Sub-Features


### 1. 🔧 Agent – Automated Security Management


**Description:**
Automated security todo processing with two containers: Settings (action controls, Cloud LLM sign-in, own LLM configuration) and History (complete action audit trail). Supports 'Do It For Me' (fully automatic), 'Analyze & Recommend' (review before execution), and scheduled automation with auto-confirm options.


---

<div align="center">

![Agent – Automated Security Management](images/00_agentic_agent.png)

*Screenshot of Agent – Automated Security Management*

</div>

---

#### 📝 UI Elements & Data


- **Settings Container**
  - Main configuration area containing action controls, live status, Cloud LLM sign-in/out, and own LLM provider setup with collapsible API key configuration.

- **Do It For Me**
  - Fully automatic mode where AI analyzes all pending todos, auto-resolves safe actions immediately, and escalates complex/risky issues for manual review.

- **Analyze & Recommend**
  - Review mode where AI makes identical decisions but waits for your approval before executing. Perfect for learning AI behavior and sensitive environments.

- **Scheduled Automation**
  - Auto run toggle with 5 min / 1 h / 1 day intervals plus an Auto confirm switch to choose between unattended runs and manual approvals.

- **Cloud LLM (EDAMAME)**
  - Sign in to EDAMAME's Cloud LLM service for managed AI processing. OAuth-based authentication with subscription management. Automatically disables own LLM configuration when active.

- **Use Your Own LLM**
  - Configure your own LLM provider: Claude (Anthropic), OpenAI (GPT), or Ollama (local). Collapsible inline widget with API key setup and connection testing. Automatically signs out of Cloud LLM when selecting a provider.

- **History Container**
  - Complete audit trail of all AI actions with status tracking, filtering, bulk operations, and navigation to related views.

- **Action History**
  - Complete audit trail with status tracking (Auto-Resolved, Requires Confirmation, Escalated, Failed, Obsolete), filtering capabilities, bulk operations (Confirm All, Undo All), and deep links to related security views.

- **Token Usage Statistics**
  - Real-time LLM token consumption tracking displayed in the settings container. Shows input/output token counts for three time windows: last hour, last 24 hours, and last 30 days. Per-action token usage is also visible in action details. Helps monitor AI usage and costs.


---

### 2. 🔧 MCP Server – External AI Integration


**Description:**
Dedicated subtab for MCP (Model Context Protocol) server management. Start/stop the localhost server, generate PSK authentication keys, and get integration instructions for external AI tools like Claude Desktop.


---

<div align="center">

![MCP Server – External AI Integration](images/00_agentic_mcp_server.png)

*Screenshot of MCP Server – External AI Integration*

</div>

---

#### 📝 UI Elements & Data


- **Server Status**
  - Displays whether the MCP server is running or stopped with real-time status updates.

- **Start/Stop Controls**
  - Buttons to start and stop the MCP server with visual feedback on operation status.

- **PSK Authentication**
  - Generate and copy the Pre-Shared Key required for secure MCP server connections.

- **Integration Instructions**
  - Step-by-step guide for connecting external AI tools (Claude Desktop, MCP Inspector) to the EDAMAME MCP server.

- **Available MCP Tools**
  - Lists the 9 security automation tools accessible via MCP: advisor, score, agentic, and more.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

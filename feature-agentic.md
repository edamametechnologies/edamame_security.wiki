
AI Assistant
============




* [🔐 AI Assistant](#-ai-assistant)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 AI Assistant – Automated Security Management](#1--ai-assistant--automated-security-management)
	* [📋 Contents](#-contents)

---

![Feature: agentic](https://img.shields.io/badge/Feature%3A%20agentic-blue)

# 🔐 AI Assistant


> **Overview**
> Intelligent security automation that analyzes and resolves security issues automatically using Large Language Models. Processes security todos with AI reasoning, provides transparent decision-making, and maintains complete action history with undo capability.

## ⚙️ Sub-Features


### 1. 🔧 AI Assistant – Automated Security Management


**Description:**
Automated security todo processing with three operational modes: 'Do It For Me' (fully automatic), 'Analyze & Recommend' (review before execution), and 'Backend AI Analysis' (deep security scans triggered via Request report ➜ Read latest report). Supports Claude, OpenAI, and Ollama providers with complete transparency and undo capability.

#### 📝 UI Elements & Data


- **Do It For Me**
  - Fully automatic mode where AI analyzes all pending todos, auto-resolves safe actions immediately, and escalates complex/risky issues for manual review.

- **Analyze & Recommend**
  - Review mode where AI makes identical decisions but waits for your approval before executing. Perfect for learning AI behavior and sensitive environments.

- **Immediate Automation Controls**
  - Collapsible panel with Do It For Me, Analyze & Recommend, and Cancel buttons, mirroring the in-app workflow with contextual tooltips.

- **Scheduled Automation**
  - Auto run toggle with 5 min / 1 h / 1 day intervals plus an Auto confirm switch to choose between unattended runs and manual approvals.

- **Backend AI Analysis**
  - Deep security scan that you start with Request report; backend AI analyzes network traffic and system data, then the Read latest report button opens the freshly generated findings and recommendations.

- **Live Workflow Status**
  - Displays streaming phases (Starting, Fetching analysis, Analyzing, Decided, Executing) and completion summaries driven by the Agentic workflow API.

- **Action History**
  - Complete audit trail of all AI actions with status tracking (Auto-Resolved, Requires Confirmation, Escalated, Failed, Obsolete), filtering capabilities, bulk operations (Confirm All, Undo All), and deep links back to Remed, LANscan, Capture, and Pwned views with token/time metrics.

- **LLM Provider Configuration**
  - Supports multiple AI providers: Claude (Anthropic) for detailed reasoning, OpenAI (GPT) for fast responses, and Ollama for privacy-focused local processing. Easy API key setup with connection testing.

- **MCP Server Integration**
  - Streamable HTTP MCP server (localhost-only, port 3000) with PSK authentication. Enables external AI tools like Claude Desktop to securely access 9 security automation tools (advisor, score, agentic). Connect via npx mcp-remote for Claude Desktop or test with MCP Inspector.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

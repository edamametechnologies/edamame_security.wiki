
AI Assistant
============




* [🔐 AI Assistant](#-ai-assistant)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Agent – AI-Powered Security Automation](#1--agent--ai-powered-security-automation)
		* [2. 🔧 MCP Server – External AI Integration](#2--mcp-server--external-ai-integration)
	* [📋 Contents](#-contents)

---

![Feature: agentic](https://img.shields.io/badge/Feature%3A%20agentic-blue)

# 🔐 AI Assistant


> **Overview**
> Intelligent security automation that analyzes and resolves security issues using Large Language Models (LLMs). Features two subtabs: Agent for automated security management with Cloud LLM or your own API keys (Claude, OpenAI, Ollama), and MCP Server for external AI tool integration with Claude Desktop or custom workflows. Every action is transactional and reversible—remediate/rollback, dismiss/undismiss—enabling confident automation with undo capability.

## ⚙️ Sub-Features


### 1. 🔧 Agent – AI-Powered Security Automation


**Description:**
Automated security todo processing powered by LLM analysis. Choose between 'Do It For Me' (fully automatic with safe action execution) or 'Analyze & Recommend' (review before execution). Schedule automated runs at 5-minute, hourly, or daily intervals with optional auto-confirm for unattended operation. Complete audit trail with filterable history, bulk operations, and one-click undo for any action.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Agent – AI-Powered Security Automation - List](images/00_ai_agent.png) | ![Agent – AI-Powered Security Automation - Detail](images/00_ai_agent_selected.png) |

*Screenshot of Agent – AI-Powered Security Automation - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Do It For Me – Fully Automatic Mode**
  - Click once and the AI analyzes all pending security todos, auto-resolves safe actions immediately (like dismissing known-safe network ports), and escalates complex or risky issues for your manual review. Watch AI reasoning in real-time as it processes each item.

- **Analyze & Recommend – Review Before Execution**
  - The AI makes identical decisions but waits for your approval before executing any action. Perfect for learning AI behavior patterns, sensitive environments, or when you want full control over every change. Review reasoning, risk scores, and recommended actions before confirming.

- **Scheduled Automation – Hands-Free Security**
  - Enable 'Auto run' to schedule automatic security processing at regular intervals (5 minutes, 1 hour, or 1 day). Toggle 'Auto confirm' to execute safe actions automatically during scheduled runs, or leave it off to queue items for your review. The interval selector appears after the Auto run toggle.

- **Cloud LLM – EDAMAME Portal AI Service**
  - Sign in to EDAMAME Portal (portal.edamame.tech) for managed AI processing with free and paid tiers. Uses OAuth 2.0 with PKCE for secure authentication. Supports social sign-in via Google, Facebook, Apple, and Amazon. Subscription tiers provide different request limits and features. Automatically disables custom LLM configuration when active.

- **Use Your Own LLM – BYOLLM**
  - Configure your own LLM provider: Claude (Anthropic) for detailed reasoning, OpenAI (GPT) for fast analysis, or Ollama for privacy-focused local processing with no cloud dependency. Enter your API key, test the connection, and start processing. Rate limited to 100 requests/hour for cloud providers; unlimited for local Ollama.

- **Action History – Complete Audit Trail**
  - Complete audit trail of all AI actions with status tracking: Auto-Resolved (safe actions completed), Requires Confirmation (awaiting your approval), Escalated (high-risk items needing manual review), Failed (processing errors), and Obsolete (no longer relevant). Filter by status, use bulk operations (Confirm All, Undo All), and deep-link to related security views. History retained for 30 days.

- **Token Usage – Monitor AI Consumption**
  - Real-time LLM token consumption tracking. View input/output token counts for three time windows: last hour, last 24 hours, and last 30 days. Per-action token usage visible in action details. Helps monitor AI usage and costs across Cloud LLM and BYOLLM providers.

- **Slack Integration – Team Notifications**
  - Optional Slack integration for team visibility. Configure separate channels for routine action summaries (auto-resolved counts) and priority escalation alerts (items needing attention). Requires Slack bot token with chat:write permission. Great for security teams monitoring multiple workstations.


---

### 2. 🔧 MCP Server – External AI Integration


**Description:**
Model Context Protocol (MCP) server for integrating EDAMAME with external AI tools like Claude Desktop or custom LLM workflows. The server exposes 9 security automation tools via a localhost-only HTTP endpoint with PSK authentication. Build your own AI-powered security assistant or connect Claude Desktop for conversational security management.


---

<div align="center">

![MCP Server – External AI Integration](images/00_ai_mcp_server.png)

*Screenshot of MCP Server – External AI Integration*

</div>

---

#### 📝 UI Elements & Data


- **Server Controls – Start/Stop MCP**
  - Start and stop the MCP server with visual status feedback. The server runs on localhost:3000 using Streamable HTTP transport. Only accessible from your local machine—no external network exposure. Desktop only feature.

- **PSK Authentication – Secure Access Keys**
  - Generate and copy the Pre-Shared Key (PSK) required for secure MCP server connections. The PSK acts as a Bearer token for authentication. Regenerate anytime if compromised.

- **Integration Guide – Connect Claude Desktop**
  - Step-by-step instructions for connecting external AI tools: Claude Desktop configuration, MCP Inspector for testing (npx @modelcontextprotocol/inspector), and custom integration development. Copy-ready configuration snippets included.

- **Available Tools – 9 Security APIs**
  - Lists all security automation tools accessible via MCP: advisor_get_todos (security tasks), advisor_get_action_history (audit trail), advisor_undo_action (rollback), agentic_process_todos (AI analysis), agentic_execute_action (run pending action), and more. Each tool includes parameter documentation and example usage.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

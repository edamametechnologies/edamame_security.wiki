
AI
==




* [🔐 AI](#-ai)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Overview – Easy Mode Activation](#1--overview--easy-mode-activation)
		* [2. 🔧 Radar – Visual Action Priority Map](#2--radar--visual-action-priority-map)
		* [3. 🔧 Agent – AI-Powered Security Automation](#3--agent--ai-powered-security-automation)
		* [4. 🔧 MCP Server – External AI Integration](#4--mcp-server--external-ai-integration)
	* [📋 Contents](#-contents)

---

![Feature: agentic](https://img.shields.io/badge/Feature%3A%20agentic-blue)

# 🔐 AI


> **Overview**
> The AI tab provides LLM-powered security automation with four subtabs. Overview is the 'Easy Mode' landing page featuring big activation buttons for 'AI Security Watchdog' (manual confirmation required) and 'AI Security Assistant' (auto-confirm enabled), configuration status indicators for Threats/Traffic/Identity/Network modules, OAuth sign-in to EDAMAME Portal, and a list of escalated items requiring attention. Radar displays an interactive visual priority map of AI actions positioned by priority on concentric rings, with sweep animation, type/status filters, and activation controls. Agent provides detailed LLM configuration, action history with filtering, and advanced automation settings. MCP Server (desktop-only) enables Claude Desktop or custom AI tools to control EDAMAME via the Model Context Protocol.

## ⚙️ Sub-Features


### 1. 🔧 Overview – Easy Mode Activation


**Description:**
The Overview tab is the 'Easy Mode' landing page for quick AI activation. Two large activation buttons dominate the screen: 'AI Security Watchdog' (shield icon) analyzes security todos and recommends actions requiring your manual confirmation, while 'AI Security Assistant' (wand icon) auto-confirms safe actions and only escalates complex issues. Both buttons show a circling glow when active. Below, configuration status icons (Threats, Traffic, Identity, Network) indicate which modules are set up--green when configured, gray when not. Sign in to EDAMAME Portal using OAuth for Cloud LLM access. The 'Items Needing Attention' section lists escalated actions requiring your review, with filter chips for 'Escalated' and 'Pending Confirmation' when in Watchdog mode. On wide screens (>= 1400px), clicking an item opens a detail pane on the right showing full action context, AI reasoning, and action buttons (multi-pane mode). This streamlined interface lets you activate AI protection in seconds without navigating complex settings.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Overview – Easy Mode Activation - List](images/00_ai_overview.png) | ![Overview – Easy Mode Activation - Detail](images/00_ai_overview_selected.png) |

*Screenshot of Overview – Easy Mode Activation - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **AI Security Watchdog – Manual Confirmation**
  - Activate Watchdog mode for supervised AI automation. The AI analyzes security todos, makes decisions, but waits for your approval before executing any action. Shows both 'Escalated' and 'Pending Confirmation' items in the attention list. Perfect for learning AI behavior or sensitive environments.

- **AI Security Assistant – Auto-Confirm**
  - Activate Assistant mode for hands-free security. The AI auto-confirms safe actions immediately and only escalates complex or risky issues for your review. Shows only 'Escalated' items in the attention list. Ideal for set-and-forget protection.

- **Configuration Status – Module Readiness**
  - Four status icons indicate which security modules are configured: Threats (always ready), Traffic (requires capture), Identity (requires emails configured), Network (requires LAN scan). Green icons show configured modules; gray icons indicate modules that need setup for full AI coverage.

- **Items Needing Attention – Action Queue**
  - Scrollable list of AI actions requiring your attention. Filter chips allow toggling between 'Escalated' (high-risk items) and 'Pending Confirmation' (Watchdog mode only). Each item shows type, summary, and click to expand details. Items automatically update as the AI processes new todos.


---

### 2. 🔧 Radar – Visual Action Priority Map


**Description:**
The Radar tab displays an interactive circular visualization of AI security actions positioned by priority on concentric rings (Critical, High, Medium, Low). A rotating sweep animation highlights items as it passes. Each action appears as a colored icon circle with a type badge (shield for threats, fingerprint for identity, wifi for network, swap for traffic, policy for compliance). Process icons, device type icons, and breach logos provide visual identification. Status and type filter chips at the top let you focus on specific categories. Two large activation buttons with glow animation (Watchdog and Assistant) sit at the bottom alongside OAuth connection controls. Click any item to open its detail card in a side pane (multi-pane mode on wide screens) or as an overlay. Items drift slowly within their priority ring with collision avoidance for organic motion.

#### 📝 UI Elements & Data


- **Priority Rings – Spatial Risk Mapping**
  - Four concentric rings position actions by priority: Critical (innermost, red tint), High (orange), Medium (blue), Low (outermost, subtle). Items closer to center require more urgent attention. Cross-hairs and priority labels provide visual reference.

- **Filters – Status and Type Selection**
  - Top-left status filters toggle between All, Escalated, and Pending Confirmation items. Top-right type filters focus on specific categories: Threats, Traffic, Network, Identity, or Policy. Counts appear on each filter badge.

- **Activation Controls – Quick AI Start**
  - Large Watchdog and Assistant buttons at the bottom with glow animation when active. OAuth connection controls in the center provide sign-in, disconnect, and portal access. Matches the Overview tab controls for consistent activation.


---

### 3. 🔧 Agent – AI-Powered Security Automation


**Description:**
The Agent tab displays a 'Settings and Status' panel at the top with 'Do it for me' and 'Recommend' action buttons, Cloud LLM connection status with OAuth sign-in, and a 'Use your own LLM' dropdown for BYOLLM configuration. Toggle 'Auto run' to enable scheduled processing. Below, the Action History section shows all AI decisions with color-coded status badges and counts. Filter actions by status (Resolved in green, Pending confirmation in yellow, Escalated for review in orange, Failed in red, Obsolete in gray) or by type (Threats, Policies, Network, Traffic, Identity breaches). Each action card shows the process name, destination, timestamp, and AI reasoning. Click any action to open a detail pane with session information, token usage, and Undo/Confirm buttons.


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

### 4. 🔧 MCP Server – External AI Integration


**Description:**
The MCP Server tab displays a clean configuration interface for the Model Context Protocol server. At the top, a status indicator shows 'Not running' (red) or 'Running' (green). Configure the server port (default: 3000) in the Port field. Toggle 'Listen on all network interfaces' to expose beyond localhost (use with caution). The Authentication Key (PSK) section provides a 'Generate New Key' button to create a secure pre-shared key that external AI clients like Claude Desktop must use to connect. Click 'Enable MCP Server' to start the server. The PSK acts as a Bearer token for HTTP authentication. This is a desktop-only feature for integrating with Claude Desktop, MCP Inspector, or custom AI workflows.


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

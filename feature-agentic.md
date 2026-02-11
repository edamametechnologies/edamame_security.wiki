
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
> Use this tab to automate security triage and remediation with AI. Start in Overview to choose Watchdog or Assistant mode, then monitor decisions in Radar and Agent, and keep MCP disabled unless external integrations are required.

## ⚙️ Sub-Features


### 1. 🔧 Overview – Easy Mode Activation


**Description:**
Start here for the quickest AI onboarding flow. Choose automation mode, verify module readiness, sign in if needed, then process the attention queue from highest risk to lowest.

#### 📝 UI Elements & Data


- **AI Security Watchdog – Manual Confirmation**
  - Use Watchdog when human validation is required before any change. Review each proposal and approve only actions that match your policy.

- **AI Security Assistant – Auto-Confirm**
  - Use Assistant for autonomous handling of safe actions. Focus your review time on escalated decisions only.

- **Configuration Status – Module Readiness**
  - Check module readiness before relying on automation. Configure any gray module to improve decision quality.

- **Items Needing Attention – Action Queue**
  - Use this queue for daily AI reviews. Open each item, validate evidence, then confirm, undo, or defer explicitly.


---

### 2. 🔧 Radar – Visual Action Priority Map


**Description:**
Use Radar for visual prioritization when many actions are pending. Filter by type/status, open highest-priority points first, then confirm or escalate from details.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Radar – Visual Action Priority Map - List](images/00_ai_radar.png) | ![Radar – Visual Action Priority Map - Detail](images/00_ai_radar_selected.png) |

*Screenshot of Radar – Visual Action Priority Map - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Priority Rings – Spatial Risk Mapping**
  - Resolve inner-ring items first to reduce critical risk fastest. Then work outward by decreasing priority.

- **Filters – Status and Type Selection**
  - Use filters to isolate one workload type at a time. This keeps triage focused and avoids missing urgent items.

- **Activation Controls – Quick AI Start**
  - Switch automation mode from Radar without losing context. Confirm sign-in state before launching cloud-backed runs.


---

### 3. 🔧 Agent – AI-Powered Security Automation


**Description:**
Use Agent for full control of providers, schedules, and action audit. Configure your LLM source, run the right mode, and review outcomes continuously.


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
  - Run this mode for fast automated cleanup. Review escalated leftovers afterward to keep control.

- **Analyze & Recommend – Review Before Execution**
  - Use this mode when every change needs approval. Validate reasoning, then execute selected actions.

- **Scheduled Automation – Hands-Free Security**
  - Schedule recurring runs to maintain baseline hygiene. Start conservatively, then tighten cadence as confidence grows.

- **Cloud LLM – EDAMAME Portal AI Service**
  - Use Cloud LLM for managed setup with minimal friction. Verify account limits and monitor usage regularly.

- **Use Your Own LLM – BYOLLM**
  - Use BYOLLM for policy, privacy, or local-inference requirements. Test connectivity before enabling large runs.

- **Action History – Complete Audit Trail**
  - Use history as your audit trail of AI decisions. Filter by status/type and apply confirm or undo actions safely.

- **Token Usage – Monitor AI Consumption**
  - Track token usage to control cost and detect spikes. Tune schedule or provider when consumption drifts.

- **Slack Integration – Team Notifications**
  - Send routine summaries and critical escalations to team channels. Separate channels to reduce alert fatigue.


---

### 4. 🔧 MCP Server – External AI Integration


**Description:**
Use MCP Server only for external AI integrations. Configure port and PSK securely, validate connectivity, and disable when not actively used.


---

<div align="center">

![MCP Server – External AI Integration](images/00_ai_mcp_server.png)

*Screenshot of MCP Server – External AI Integration*

</div>

---

#### 📝 UI Elements & Data


- **Server Controls – Start/Stop MCP**
  - Start MCP only when external tools need access. Stop it when idle to reduce exposure.

- **PSK Authentication – Secure Access Keys**
  - Generate a strong PSK before first use and rotate it quickly after any suspected leak.

- **Integration Guide – Connect Claude Desktop**
  - Follow the integration checklist step by step. Validate with MCP Inspector before production use.

- **Available Tools – 9 Security APIs**
  - Review available tools to define a safe access scope. Enable only actions approved by your governance model.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

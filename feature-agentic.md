
AI
==




* [🔐 AI](#-ai)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Security – Easy Onboarding and Visual Action Priority Map](#1--security--easy-onboarding-and-visual-action-priority-map)
		* [2. 🔧 Sec. History – AI Actions and Vulnerability Findings](#2--sec-history--ai-actions-and-vulnerability-findings)
		* [3. 🔧 Agent Divergence – Behavioral Intent vs Live Security Reality](#3--agent-divergence--behavioral-intent-vs-live-security-reality)
		* [4. 🔧 Divergence History – Injection and Verdict Timeline](#4--divergence-history--injection-and-verdict-timeline)
		* [5. 🔧 AI Settings – Provider, Delivery, and MCP Configuration](#5--ai-settings--provider-delivery-and-mcp-configuration)
	* [📋 Contents](#-contents)

---

![Feature: agentic](https://img.shields.io/badge/Feature%3A%20agentic-blue)

# 🔐 AI


> **Overview**
> Use this tab to automate security triage and remediation with AI. Start in Security to choose Watchdog or Assistant mode and visualize priorities alongside vulnerability findings, continue in Sec. History for unified action and per-finding vulnerability review with read-status tracking, use Divergence to compare declared intent against live telemetry, review behavioral and divergence timelines in Diverge. History, and manage portal sign-in, engine cadence, delivery channels, custom LLMs, and MCP access from AI Settings.

## ⚙️ Sub-Features


### 1. 🔧 Security – Easy Onboarding and Visual Action Priority Map


**Description:**
Start here for the quickest AI onboarding flow. Choose Watchdog or Assistant mode, set the loop cadence directly on the radar, sign in if needed, then visually prioritize actions from inner rings (critical) to outer rings (low). Filter by type/status and open highest-priority points first.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Security – Easy Onboarding and Visual Action Priority Map - List](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_radar.png) | ![Security – Easy Onboarding and Visual Action Priority Map - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_radar_selected.png) |

*Screenshot of Security – Easy Onboarding and Visual Action Priority Map - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Priority Rings – Spatial Risk Mapping**
  - Resolve inner-ring items first to reduce critical risk fastest. Then work outward by decreasing priority.

- **Filters – Status and Type Selection**
  - Use filters to isolate one workload type at a time. This keeps triage focused and avoids missing urgent items.

- **Activation Controls and Loop Cadence – Quick AI Start**
  - Activate or switch automation mode directly from the radar and tune cadence in place. Confirm sign-in state before launching cloud-backed runs.


---

### 2. 🔧 Sec. History – AI Actions and Vulnerability Findings


**Description:**
Use Sec. History as the single review surface for AI decisions and vulnerability findings. Triage actions by status, type, and read state; review vulnerability findings by severity and dismissed state; use Mark all as read for large batches.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Sec. History – AI Actions and Vulnerability Findings - List](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_history.png) | ![Sec. History – AI Actions and Vulnerability Findings - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_history_selected.png) |

*Screenshot of Sec. History – AI Actions and Vulnerability Findings - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **AI Actions – Complete Audit Trail**
  - Use this section as your audit trail of AI decisions. Filter by status, type, or read state and apply confirm, undo, or mark-as-read actions safely.

- **Token Usage – Monitor AI Consumption**
  - Track token usage to control cost and detect spikes. Tune schedule or provider when consumption drifts.

- **Vulnerability Findings – Unified List Rows**
  - Scan findings in the same list rhythm as actions. Use type and dismissed filters to separate active triage from cleared noise.

- **Finding Detail – Shared AgenticActionDetailsCard**
  - Use one detail pattern for every history entry so operators never switch mental models between actions and findings.


---

### 3. 🔧 Agent Divergence – Behavioral Intent vs Live Security Reality


**Description:**
Use Divergence to compare declared agent intent against live system telemetry. The divergence surface focuses on intent mismatch -- when observed behavior does not match the behavioral model. Check the MCP status badge to confirm external agents can inject intent. Model-independent vulnerability findings also appear in the Security radar.


---

<div align="center">

![Agent Divergence – Behavioral Intent vs Live Security Reality](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_divergence.png)

*Screenshot of Agent Divergence – Behavioral Intent vs Live Security Reality*

</div>

---

#### 📝 UI Elements & Data


- **Behavioral Model – Declared Intent Window**
  - Use this section to confirm which agents contributed to the merged model and what each declared it would do before interpreting any divergence verdict.

- **Divergence Verdict – Correlated Evidence Review**
  - Use this section to determine whether observed behavior still matches the declared behavioral model.

- **Contributing Agents – Per-Source Intent Breakdown**
  - Use this section to confirm which agents contributed to the merged model and verify per-source slice details before interpreting any divergence verdict.


---

### 4. 🔧 Divergence History – Injection and Verdict Timeline


**Description:**
Use Diverge. History to review how the behavioral model evolved over time and how verdicts changed. Inspect intent injection snapshots to confirm which window was active before a verdict appeared. Review individual vulnerability findings in the Sec. History subtab.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Divergence History – Injection and Verdict Timeline - List](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_divergence_history.png) | ![Divergence History – Injection and Verdict Timeline - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_divergence_history_selected.png) |

*Screenshot of Divergence History – Injection and Verdict Timeline - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Behavioral Model Injections – Published Intent Snapshots**
  - Use this history to confirm which intent window was active before a later verdict or detector finding appeared.

- **Divergence Verdicts – Correlated Outcome Timeline**
  - Use this timeline to see when behavior drifted, when it cleared, and which evidence bundle produced each outcome.


---

### 5. 🔧 AI Settings – Provider, Delivery, and MCP Configuration


**Description:**
Use AI Settings as the single admin surface for portal sign-in, custom providers, engine cadence tuning, outbound team delivery, and MCP access. Keep MCP disabled unless external tools need it.


---

<div align="center">

![AI Settings – Provider, Delivery, and MCP Configuration](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_mcp_server.png)

*Screenshot of AI Settings – Provider, Delivery, and MCP Configuration*

</div>

---

#### 📝 UI Elements & Data


- **Cloud LLM – EDAMAME Portal AI Service**
  - Use Cloud LLM for managed setup with minimal friction. Verify account limits and monitor usage regularly.

- **Use Your Own LLM – BYOLLM**
  - Use BYOLLM for policy, privacy, or local-inference requirements. Test connectivity before enabling large runs.

- **Refresh Frequency – Engine Cadence Control**
  - Tune engine frequencies to balance responsiveness and resource usage. Use shorter intervals for active investigation, longer intervals for steady-state monitoring.

- **Slack Delivery – Team Notifications**
  - Send routine summaries and critical escalations to team channels without turning Slack into a control plane.

- **Telegram Delivery – Interactive Predefined Replies**
  - Use Telegram when you need quick mobile triage with tightly scoped predefined replies.

- **Server Controls – Start/Stop MCP**
  - Start MCP only when external tools need access. Stop it when idle to reduce exposure.

- **MCP Authentication – Pairing and PSK**
  - Use app-mediated pairing for desktop clients and shared PSK for CLI/headless tools. Revoke or rotate credentials from the paired clients list.

- **Integration Guide – Cursor, OpenClaw, Claude Desktop**
  - Install EDAMAME for Cursor from the Cursor Marketplace for two-plane divergence detection. Use EDAMAME for OpenClaw for agent runtime monitoring. Connect Claude Desktop or MCP Inspector for ad-hoc testing.

- **Available Tools – 19 Security APIs**
  - Review available tools to define a safe access scope. Enable only actions approved by your governance model.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_security/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

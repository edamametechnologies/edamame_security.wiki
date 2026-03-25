
AI
==




* [🔐 AI](#-ai)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Security Agent – Easy Onboarding and Visual Action Priority Map](#1--security-agent--easy-onboarding-and-visual-action-priority-map)
		* [2. 🔧 Agent History – AI Action Audit Trail](#2--agent-history--ai-action-audit-trail)
		* [3. 🔧 Vulnerabilities – Model-Independent Exposure Monitoring](#3--vulnerabilities--model-independent-exposure-monitoring)
		* [4. 🔧 Vulnerabilities History – Safety-Floor Detector Reports](#4--vulnerabilities-history--safety-floor-detector-reports)
		* [5. 🔧 Agent Divergence – Behavioral Intent vs Live Security Reality](#5--agent-divergence--behavioral-intent-vs-live-security-reality)
		* [6. 🔧 Divergence History – Injection, Verdict, and Safety-Floor Timeline](#6--divergence-history--injection-verdict-and-safety-floor-timeline)
		* [7. 🔧 AI Settings – Provider, Delivery, and MCP Configuration](#7--ai-settings--provider-delivery-and-mcp-configuration)
	* [📋 Contents](#-contents)

---

![Feature: agentic](https://img.shields.io/badge/Feature%3A%20agentic-blue)

# 🔐 AI


> **Overview**
> Use this tab to automate security triage and remediation with AI. Start in Security Agent to choose Watchdog or Assistant mode and visualize priorities, continue in Agent History for audit and review with read-status tracking, use Vulnerabilities to monitor model-independent exposures, use Divergence to compare declared intent against live telemetry, review timelines in their respective History tabs, and manage portal sign-in, engine cadence, delivery channels, custom LLMs, and MCP access from AI Settings.

## ⚙️ Sub-Features


### 1. 🔧 Security Agent – Easy Onboarding and Visual Action Priority Map


**Description:**
Start here for the quickest AI onboarding flow. Choose Watchdog or Assistant mode, set the loop cadence directly on the radar, sign in if needed, then visually prioritize actions from inner rings (critical) to outer rings (low). Filter by type/status and open highest-priority points first.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Security Agent – Easy Onboarding and Visual Action Priority Map - List](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_radar.png) | ![Security Agent – Easy Onboarding and Visual Action Priority Map - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_radar_selected.png) |

*Screenshot of Security Agent – Easy Onboarding and Visual Action Priority Map - Multi-pane layout showing list and detail views*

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

### 2. 🔧 Agent History – AI Action Audit Trail


**Description:**
Use Agent History as your audit trail of AI decisions. Filter by status, type, or read state, inspect reasoning, and confirm or undo actions from the detail pane. Use Mark all as read to triage large batches.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Agent History – AI Action Audit Trail - List](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_agent.png) | ![Agent History – AI Action Audit Trail - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_agent_selected.png) |

*Screenshot of Agent History – AI Action Audit Trail - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Action History – Complete Audit Trail**
  - Use history as your audit trail of AI decisions. Filter by status, type, or read state and apply confirm, undo, or mark-as-read actions safely.

- **Token Usage – Monitor AI Consumption**
  - Track token usage to control cost and detect spikes. Tune schedule or provider when consumption drifts.


---

### 3. 🔧 Vulnerabilities – Model-Independent Exposure Monitoring


**Description:**
Use Vulnerabilities to monitor model-independent exposures and safety-floor findings. The detector runs on its own cadence and raises high-signal findings even when there is no behavioral model. Review the LLM adjudication narrative, then triage individual findings by severity.


---

<div align="center">

![Vulnerabilities – Model-Independent Exposure Monitoring](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_vulnerabilities.png)

*Screenshot of Vulnerabilities – Model-Independent Exposure Monitoring*

</div>

---

#### 📝 UI Elements & Data


- **Vulnerability Monitor – Detector Status and Summary**
  - Check detector status and finding count at a glance. Pause the detector when you need to freeze the state for investigation.

- **Final Adjudication – LLM Reasoning Narrative**
  - Read the adjudication narrative to understand the overall risk picture before drilling into individual findings.

- **Effective Findings – Individual Vulnerability Details**
  - Triage findings from highest severity down. Dismiss expected findings to reduce noise in future runs.


---

### 4. 🔧 Vulnerabilities History – Safety-Floor Detector Reports


**Description:**
Use Vulnerabilities History to review how safety-floor findings evolved across detector runs. Filter by severity, inspect report adjudication narratives, and compare active vs dismissed findings over time.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Vulnerabilities History – Safety-Floor Detector Reports - List](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_vulnerabilities_history.png) | ![Vulnerabilities History – Safety-Floor Detector Reports - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_vulnerabilities_history_selected.png) |

*Screenshot of Vulnerabilities History – Safety-Floor Detector Reports - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Report List – Filtered Timeline of Findings**
  - Filter by severity to focus on critical findings first. Use Active / Dismissed toggle to track triage progress.

- **Report Detail – Full Adjudication and Findings**
  - Review the full adjudication narrative and individual findings to understand the complete risk picture for each detector run.


---

### 5. 🔧 Agent Divergence – Behavioral Intent vs Live Security Reality


**Description:**
Use Divergence to compare declared agent intent against live system telemetry. The divergence surface focuses on intent mismatch -- when observed behavior does not match the behavioral model. Check the MCP status badge to confirm external agents can inject intent. Model-independent vulnerability monitoring lives in the separate Vulnerabilities subtab.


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

### 6. 🔧 Divergence History – Injection, Verdict, and Safety-Floor Timeline


**Description:**
Use Divergence History to review how the behavioral model evolved over time and how verdicts changed. Inspect intent injection snapshots to confirm which window was active before a verdict appeared. Safety-floor detector report history lives in the separate Vulnerabilities History subtab.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Divergence History – Injection, Verdict, and Safety-Floor Timeline - List](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_divergence_history.png) | ![Divergence History – Injection, Verdict, and Safety-Floor Timeline - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_divergence_history_selected.png) |

*Screenshot of Divergence History – Injection, Verdict, and Safety-Floor Timeline - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Behavioral Model Injections – Published Intent Snapshots**
  - Use this history to confirm which intent window was active before a later verdict or detector finding appeared.

- **Divergence Verdicts – Correlated Outcome Timeline**
  - Use this timeline to see when behavior drifted, when it cleared, and which evidence bundle produced each outcome.


---

### 7. 🔧 AI Settings – Provider, Delivery, and MCP Configuration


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

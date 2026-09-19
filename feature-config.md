
Config
======




* [🔐 Config](#-config)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Info – App & System Status](#1--info--app--system-status)
			* [Agent State – Helper & Permissions](#agent-state--helper--permissions)
		* [2. 🔧 Privacy – Your Data, Your Control](#2--privacy--your-data-your-control)
		* [3. 🔧 Notifications – Settings & History](#3--notifications--settings--history)
			* [Category Toggles – Per-Type Control](#category-toggles--per-type-control)
			* [Notification History – Persistent Log](#notification-history--persistent-log)
		* [4. 🔧 Statistics – Network, Files & Agentic Telemetry (Desktop)](#4--statistics--network-files--agentic-telemetry-desktop)
		* [5. 🔧 Debug – Real-Time Logs](#5--debug--real-time-logs)
		* [6. 🔧 AI – Connection, Assistant, Adjudication, Delivery and MCP](#6--ai--connection-assistant-adjudication-delivery-and-mcp)
			* [Cloud LLM – EDAMAME Portal AI Service](#cloud-llm--edamame-portal-ai-service)
			* [Use Your Own LLM – BYOLLM](#use-your-own-llm--byollm)
			* [Refresh Frequency – Engine Cadence Control](#refresh-frequency--engine-cadence-control)
			* [Slack Delivery – Team Notifications](#slack-delivery--team-notifications)
			* [Telegram Delivery – Interactive Predefined Replies](#telegram-delivery--interactive-predefined-replies)
			* [Server Controls – Start/Stop MCP](#server-controls--startstop-mcp)
			* [MCP Authentication – Pairing and PSK](#mcp-authentication--pairing-and-psk)
			* [Integration Guide – MCP Pairing and Optional Packages](#integration-guide--mcp-pairing-and-optional-packages)
			* [Available Tools – MCP Security APIs](#available-tools--mcp-security-apis)
			* [Capture Detail – Agent Context Privacy Tiers](#capture-detail--agent-context-privacy-tiers)
			* [Dismissal Rules – Recurrence-Aware Suppressions](#dismissal-rules--recurrence-aware-suppressions)
			* [Transcript Observer – Per-Agent Controls](#transcript-observer--per-agent-controls)
	* [📋 Contents](#-contents)

---

![Feature: config](https://img.shields.io/badge/Feature%3A%20config-blue)

# 🔐 Config


> **Overview**
> Use Config to verify runtime status, permissions, alerts, and diagnostics. Check helper readiness, tune notification noise, and consult debug tools when troubleshooting.

## ⚙️ Sub-Features


<a id="config_info"></a>

### 1. 🔧 Info – App & System Status


**Description:**
Use Info to confirm environment readiness before deeper troubleshooting. Check version/build metadata and helper runtime status.

#### Agent State – Helper & Permissions

Check helper and permission state before deeper troubleshooting. Resolve prerequisites in order.


---

<a id="config_privacy"></a>

### 2. 🔧 Privacy – Your Data, Your Control


**Description:**
Use Privacy to opt out of anonymous analytics or crash reports and to read an honest, endpoint-by-endpoint catalog of everything that leaves the device. Operator-controlled flows carry a quick-jump arrow to the page that owns the switch; the five 'Always on' flows are the infrastructure calls the app needs to function (GeoIP, public IP, threat-model and app-update fetches, DNS).


---

<a id="config_notifications"></a>

### 3. 🔧 Notifications – Settings & History


**Description:**
Use this section to tune local alert signal-to-noise for your workflow. Keep high-value in-app categories enabled and review history regularly.

#### Category Toggles – Per-Type Control

Enable actionable categories and reduce noise-heavy channels to keep alerts useful.

#### Notification History – Persistent Log

Use history to reconstruct incidents and reopen related content quickly.


---

<a id="config_statistics"></a>

### 4. 🔧 Statistics – Network, Files & Agentic Telemetry (Desktop)


**Description:**
Use this diagnostics panel to monitor the entire telemetry surface — packet pipeline, ML analyzer, vulnerability detector, divergence engine, file integrity monitor, agentic memory, and per-loop LLM token spend. Recheck thresholds and model stats when detection quality shifts.


---

<div align="center">

![Statistics – Network, Files & Agentic Telemetry (Desktop)](https://github.com/edamametechnologies/edamame_security/wiki/images/08_config_statistics.png)

*Screenshot of Statistics – Network, Files & Agentic Telemetry (Desktop)*

</div>

---


---

<a id="config_debug"></a>

### 5. 🔧 Debug – Real-Time Logs


**Description:**
Use Debug logs for root-cause analysis with support or engineering. Filter by severity, search by keyword, and export relevant excerpts.


---

<a id="config_ai"></a>

### 6. 🔧 AI – Connection, Assistant, Adjudication, Delivery and MCP


**Description:**
Use Config > AI to connect the EDAMAME Portal or your own model (Connect AI), set the Assistant level and cadence, pin how each detector’s findings are adjudicated (automatic by default), configure team delivery (Slack, Telegram) and Portal export, tune the capture-detail privacy tier, and enable MCP for external tools. Keep MCP disabled unless external tools need it.


---

#### Cloud LLM – EDAMAME Portal AI Service

<div align="center">

![AI – Connection, Assistant, Adjudication, Delivery and MCP](https://github.com/edamametechnologies/edamame_security/wiki/images/08_config_ai.png)

</div>

Use Cloud LLM for managed setup with minimal friction. Verify account limits and monitor usage regularly.

#### Use Your Own LLM – BYOLLM

Use BYOLLM for policy, privacy, or local-inference requirements. Test connectivity before enabling large runs.

#### Refresh Frequency – Engine Cadence Control

Tune engine frequencies to balance responsiveness and resource usage. Use shorter intervals for active investigation, longer intervals for steady-state monitoring.


---

#### Slack Delivery – Team Notifications

Send routine summaries and critical escalations to team channels without turning Slack into a control plane.

#### Telegram Delivery – Interactive Predefined Replies

Use Telegram when you need quick mobile triage with tightly scoped predefined replies.

#### Server Controls – Start/Stop MCP

Start MCP only when external tools need access. Stop it when idle to reduce exposure.

#### MCP Authentication – Pairing and PSK

Use app-mediated pairing for desktop clients and shared PSK for CLI/headless tools. Revoke or rotate credentials from the paired clients list.

#### Integration Guide – MCP Pairing and Optional Packages

Host-side observation works with no plugin. Use MCP pairing when an external tool needs EDAMAME APIs. Optional marketplace packages remain available for in-agent skills and off-host coverage (especially OpenClaw), but they are not required for monitoring.

#### Available Tools – MCP Security APIs

Review available tools to define a safe access scope. Prefer read-only observation tools; keep mutating advisor workflows under explicit governance.

#### Capture Detail – Agent Context Privacy Tiers

Pick the lowest tier that still supports your investigations. Use Metadata for maximum privacy, Redacted for balanced day-to-day monitoring, and Full content only for active forensic deep-dives.

#### Dismissal Rules – Recurrence-Aware Suppressions

Use dismissal rules to silence a recurring, already-reviewed finding without hiding genuinely new ones. Review the audit log before resetting, and prune expired rules to keep the suppression set honest.

#### Transcript Observer – Per-Agent Controls

Keep observers enabled for every installed or observed agent. A paused observer on an agent that already has transcripts raises its unsecured internal threat until you resume it. An installed agent with no transcripts yet is not unsecured -- it is simply not yet observed.


---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_security/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

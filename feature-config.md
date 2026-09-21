
Config
======




* [🔐 Config](#-config)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Info – App & System Status](#1--info--app--system-status)
			* [Agent State – Helper & Permissions](#agent-state--helper--permissions)
		* [2. 🔧 Privacy – Your Data, Your Control](#2--privacy--your-data-your-control)
		* [3. 🔧 Notifications – Device Toggles, Team Delivery & History](#3--notifications--device-toggles-team-delivery--history)
			* [Notifications on This Device – One Toggle per Section](#notifications-on-this-device--one-toggle-per-section)
			* [Slack Delivery – Team Notifications](#slack-delivery--team-notifications)
			* [Telegram Delivery – Interactive Predefined Replies](#telegram-delivery--interactive-predefined-replies)
			* [Notification History – Persistent Log](#notification-history--persistent-log)
		* [4. 🔧 AI – Portal Connection, Assistant, Own Model, Adjudication and MCP](#4--ai--portal-connection-assistant-own-model-adjudication-and-mcp)
			* [EDAMAME Portal – Sign-in and Token Gauge](#edamame-portal--sign-in-and-token-gauge)
			* [Assistant – Off, Review or Auto](#assistant--off-review-or-auto)
			* [Use Your Own LLM – BYOLLM](#use-your-own-llm--byollm)
			* [Refresh Frequency – Engine Cadence Control](#refresh-frequency--engine-cadence-control)
			* [Server Controls – Start/Stop MCP](#server-controls--startstop-mcp)
			* [MCP Authentication – Pairing and PSK](#mcp-authentication--pairing-and-psk)
			* [Integration Guide – MCP Pairing and Optional Packages](#integration-guide--mcp-pairing-and-optional-packages)
			* [Available Tools – MCP Security APIs](#available-tools--mcp-security-apis)
		* [5. 🔧 Agents – Transcript Observer and Capture Detail](#5--agents--transcript-observer-and-capture-detail)
			* [Transcript Observer – Per-Agent Controls](#transcript-observer--per-agent-controls)
			* [Capture Detail – Agent Context Privacy Tiers](#capture-detail--agent-context-privacy-tiers)
		* [6. 🔧 Statistics – Network, Files & Agentic Telemetry (Desktop)](#6--statistics--network-files--agentic-telemetry-desktop)
		* [7. 🔧 Debug – Real-Time Logs](#7--debug--real-time-logs)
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

### 3. 🔧 Notifications – Device Toggles, Team Delivery & History


**Description:**
Use the device toggles to tune signal-to-noise per section, set up Slack or Telegram when a team should see the findings, and use the history to reopen what a notification pointed at.

#### Notifications on This Device – One Toggle per Section

Keep the sections you act on enabled and mute the ones that only add noise on this device.

#### Slack Delivery – Team Notifications

Send routine summaries and critical escalations to team channels without turning Slack into a control plane.

#### Telegram Delivery – Interactive Predefined Replies

Use Telegram when you need quick mobile triage with tightly scoped predefined replies.

#### Notification History – Persistent Log

Use history to reconstruct incidents and reopen related content quickly.


---

<a id="config_ai"></a>

### 4. 🔧 AI – Portal Connection, Assistant, Own Model, Adjudication and MCP


**Description:**
Use Config > AI to sign in to the EDAMAME Portal or connect your own model, choose how much the Assistant does on its own, pin how each engine's findings are adjudicated (automatic by default), tune the cadences, and enable MCP only when external tools need it.


---

#### EDAMAME Portal – Sign-in and Token Gauge

<div align="center">

![AI – Portal Connection, Assistant, Own Model, Adjudication and MCP](https://github.com/edamametechnologies/edamame_security/wiki/images/08_config_ai.png)

</div>

The Portal is the managed path: one sign-in, adjudication and the Assistant run on the EDAMAME LLM service. Watch the gauge; at the limit the Assistant pauses until the next period.

#### Assistant – Off, Review or Auto

Start with Review to see what the Assistant would do, then move to Auto once its choices match yours.

#### Use Your Own LLM – BYOLLM

Use BYOLLM for policy, privacy, or local-inference requirements. Test connectivity before enabling large runs.

#### Refresh Frequency – Engine Cadence Control

Tune engine frequencies to balance responsiveness and resource usage. Use shorter intervals for active investigation, longer intervals for steady-state monitoring.


---

#### Server Controls – Start/Stop MCP

Start MCP only when external tools need access. Stop it when idle to reduce exposure.

#### MCP Authentication – Pairing and PSK

Use app-mediated pairing for desktop clients and shared PSK for CLI/headless tools. Revoke or rotate credentials from the paired clients list.

#### Integration Guide – MCP Pairing and Optional Packages

Host-side observation works with no plugin. Use MCP pairing when an external tool needs EDAMAME APIs. Optional marketplace packages remain available for in-agent skills and off-host coverage (especially OpenClaw), but they are not required for monitoring.

#### Available Tools – MCP Security APIs

Review available tools to define a safe access scope. Prefer read-only observation tools; keep mutating advisor workflows under explicit governance.


---


---

<a id="config_agents"></a>

### 5. 🔧 Agents – Transcript Observer and Capture Detail


**Description:**
Keep every installed agent observed and pick the lowest capture tier that still supports your investigations.


---

<div align="center">

![Agents – Transcript Observer and Capture Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/08_config_agents.png)

*Screenshot of Agents – Transcript Observer and Capture Detail*

</div>

---

#### Transcript Observer – Per-Agent Controls

Keep observers enabled for every installed or observed agent. A paused observer on an agent that already has transcripts raises its unsecured internal threat until you resume it. An installed agent with no transcripts yet is not unsecured -- it is simply not yet observed.

#### Capture Detail – Agent Context Privacy Tiers

Pick the lowest tier that still supports your investigations. Use Metadata for maximum privacy, Redacted for balanced day-to-day monitoring, and Full content only for active forensic deep-dives.


---

<a id="config_statistics"></a>

### 6. 🔧 Statistics – Network, Files & Agentic Telemetry (Desktop)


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

### 7. 🔧 Debug – Real-Time Logs


**Description:**
Use Debug logs for root-cause analysis with support or engineering. Filter by severity, search by keyword, and export relevant excerpts.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_security/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

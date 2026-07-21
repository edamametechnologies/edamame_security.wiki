
EDAMAME Security - Feature Documentation
========================================

---

<div align="center">

# 🔐 EDAMAME Security
## Feature Documentation

![EDAMAME](https://img.shields.io/badge/EDAMAME-Security-blue?style=for-the-badge)
![Features](https://img.shields.io/badge/Features-9-green?style=for-the-badge)

</div>

---

## 📖 Overview

> This wiki documents every major feature of EDAMAME Security with detailed screenshots,
> comprehensive descriptions, and a complete breakdown of UI elements and functionality.

## 🚀 Quick Navigation

1. [Agents](https://github.com/edamametechnologies/edamame_security/wiki/feature-agents)
2. [AI](https://github.com/edamametechnologies/edamame_security/wiki/feature-agentic)
3. [Security Advisor](https://github.com/edamametechnologies/edamame_security/wiki/feature-advisor)
4. [Threats](https://github.com/edamametechnologies/edamame_security/wiki/feature-posture)
5. [Identity](https://github.com/edamametechnologies/edamame_security/wiki/feature-identity)
6. [Network](https://github.com/edamametechnologies/edamame_security/wiki/feature-lan)
7. [Trust](https://github.com/edamametechnologies/edamame_security/wiki/feature-secured)
8. [System](https://github.com/edamametechnologies/edamame_security/wiki/feature-system)
9. [Config](https://github.com/edamametechnologies/edamame_security/wiki/feature-config)

---

## 📋 Feature Details

### Agents

<div align="center">

![Agents](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents.png)

</div>

**Description:** Use Agents to see which AI agents exist on this machine, which are actively observed, and what each is exposed to. The Enlightenment subtab is the default landing; the Exposure subtab is both the 30-second fleet-health check and the approve/acknowledge surface. In the Easy view, read the host-centered constellation to see which agents reach the host and how far, then use 'Secure my fleet' to resume paused observers and acknowledge newly seen agents in one action; in the Advanced view, start at the fleet health band (work-safety banner, stat cards, ranked agent list, alert feed, repeated failures) and click any agent or alert to open the per-agent detail card with its sessions, failure clusters, skills, and observer controls, then scroll into the structural panels: review host blast radius sorted by danger with confinement remediation for unconfined agents, confirm the inventory shows every on-disk agent as observed and approve or acknowledge per row, inventory MCP endpoints and toggle the capability graph to spot over-provisioned reach, catch critical subprocess usage, and drill into tool errors in the security Flight Recorder. The Firewall subtab is where you gate agent tool calls BEFORE they run: pick the firewall mode (recommend / confirm / block), approve or deny held tool calls in the pending queue, audit the hash-chained receipts, and check which agents are wired for enforcement via hooks or plugins. The Enlightenment subtab answers 'how good am I at augmenting myself?' with a per-workspace 'Path of Enlightenment' -- a glowing progression from Awakening to Enlightened driven by the composite Self-Augmentation Score, capped by attributed gates (security findings, blast radius, divergence, paused observer) guided by a Best next step card, and backed by the Enlightenment Coach for on-demand LLM-processed guidance that folds in the fleet's security posture; the Augmentation subtab is the full Self-Augmentation Score surface with a six-axis quality radar (utilization, diversity, leverage, efficiency, trend, craft) plus a coverage confidence badge, the skill/tool-invocation histograms, the Agent -> Workspace -> Skill usage tree, the used/dormant/dead skill table, and a per-workspace breakdown of the always-on vs on-demand instruction context tax. Enable/disable and run-now observer controls live in AI / Config; behavioral telemetry, divergence verdicts, and drift history live in AI > Divergence and AI > Compliance. Security state is owned by EDAMAME, never by the agent.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_security/wiki/feature-agents)

---

### AI

**Description:** Use this tab to automate security triage and remediation with AI. Start in Security to choose Watchdog or Assistant mode and visualize priorities alongside vulnerability findings, continue in History for unified action and per-finding vulnerability review with read-status tracking, open OWASP to read the GenAI Top 10 scorecard mapping live agent risks onto each OWASP category as covered, at-risk, or not-applicable, open Divergence to see the Divergence monitor in either Easy view (source-centric quadrant map with timeline rewind) or Advanced view (behavioral-model hero card, verdict panel, and history sections) via the Easy / Advanced pill toggle with flip animation, and manage portal sign-in, engine cadence, delivery channels, custom LLMs, and MCP access from Settings. The security guarantee comes from EDAMAME's host-side transcript observer, which monitors any agent the moment it is discovered on disk, with no plugin installed, and that a compromised agent cannot pause or silence; the per-agent plugins are cooperative add-ons that extend coverage off-host (remote, SSH, container, CI, VM) and streamline onboarding, but never adjudicate verdicts.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_security/wiki/feature-agentic)

---

### Security Advisor

**Description:** Use Advisor as your daily starting point. Review score and recommendations, prioritize high-impact items, then open the relevant tab to resolve each risk.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_security/wiki/feature-advisor)

---

### Threats

**Description:** Use Threats to remediate hardening gaps on your workstation. Fix critical findings first, confirm compliance impact, use history for rollback and audit traceability, and consult Elevation to see which privileges each check and fix requires.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_security/wiki/feature-posture)

---

### Identity

**Description:** Use Identity to monitor breach exposure for your email accounts. Add all relevant addresses, follow remediation steps quickly, and mark incidents handled only after verification.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_security/wiki/feature-identity)

---

### Network

**Description:** Use Network to discover devices and detect risky exposure on local environments. Scan regularly, investigate high-critical hosts and unusual ports, and validate findings before dismissal.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_security/wiki/feature-lan)

---

### Trust

**Description:** Use Trust to connect your device to organizational zero-trust controls. Join with your domain identity, track policy status, and share signed compliance evidence when requested.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_security/wiki/feature-secured)

---

### System

**Description:** Use System for real-time network visibility, file-event review, and anomaly investigation on desktop. Start capture during analysis windows, inspect suspicious sessions deeply, and review sensitive file changes before dismissing activity as benign.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_security/wiki/feature-system)

---

### Config

**Description:** Use Config to verify runtime status, permissions, alerts, and diagnostics. Check helper readiness, tune notification noise, and consult debug tools when troubleshooting.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_security/wiki/feature-config)

---


---

## ℹ️ About

- **Repository:** [EDAMAME Security](https://github.com/edamametechnologies/edamame_security)
- **Documentation:** Auto-generated from feature definitions
- **Last Updated:** 2026-07-21 23:38 UTC

---

<div align="center">

*Made with ❤️ by the EDAMAME Team*

</div>

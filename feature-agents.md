
Agents
======




* [🔐 Agents](#-agents)
	* [🖼️ Feature Overview](#-feature-overview)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Agent Visibility – Easy View (Radial Governance Map)](#1--agent-visibility--easy-view-radial-governance-map)
		* [2. 🔧 Agent Visibility – Advanced View (Full Structural Page)](#2--agent-visibility--advanced-view-full-structural-page)
			* [Host Blast Radius and Exposure – Sandboxes Sorted by Danger](#host-blast-radius-and-exposure--sandboxes-sorted-by-danger)
			* [Agent Inventory – Discovered Agents and Approve / Acknowledge](#agent-inventory--discovered-agents-and-approve--acknowledge)
			* [MCP Servers – Discovery, Risk, and Capability Graph](#mcp-servers--discovery-risk-and-capability-graph)
			* [Agent SBOM – Supply Chain Projection and Diff](#agent-sbom--supply-chain-projection-and-diff)
			* [Critical Subprocess Usage – Sensitive Spawns (LLM-Free)](#critical-subprocess-usage--sensitive-spawns-llm-free)
			* [Recursive Delegation – Depth, Cycles, and Privilege](#recursive-delegation--depth-cycles-and-privilege)
			* [Flight Recorder – Structural Session Lifecycle (LLM-Free)](#flight-recorder--structural-session-lifecycle-llm-free)
		* [3. 🔧 Agent History – Metrics Trends and Model Usage](#3--agent-history--metrics-trends-and-model-usage)
	* [📋 Contents](#-contents)

---

![Feature: agents](https://img.shields.io/badge/Feature%3A%20agents-blue)

# 🔐 Agents


> **Overview**
> Use Agents to see which AI agents exist on this machine, which are actively observed, and what each is exposed to -- entirely without any LLM. The Inventory subtab (default) is the approve/acknowledge surface: start at the validate banner, confirm the inventory shows every on-disk agent as observed, and approve or acknowledge per row. Inventory MCP endpoints and toggle the capability graph to spot over-provisioned reach, diff the agent supply chain against an approved baseline, catch recursive-delegation abuse and critical subprocess usage, review host blast radius sorted by danger with confinement remediation for unconfined agents, and drill into tool errors in the structural Flight Recorder. The History subtab is a read-only time-series view over the durable per-agent metrics history and the cross-agent model/provider usage summary -- token and call volume, estimated cost, LLM/MCP calls, network bytes, and file events over a selectable range. Enable/disable and run-now observer controls live in AI / Config; this tab keeps only the LLM-free approve/acknowledge and history surfaces. Security state is owned by EDAMAME, never by the agent.

## 🖼️ Feature Overview


---

<div align="center">

![Agents](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents.png)

*Main interface for Agents*

</div>

---

## ⚙️ Sub-Features


### 1. 🔧 Agent Visibility – Easy View (Radial Governance Map)


**Description:**
Use the Easy view to govern every AI agent on this host at a glance: read the radial map to see which agents reach the host and how far, start at the validate banner, then use 'Secure my fleet' to resume paused observers and acknowledge newly seen agents in a single action. Flip to Advanced for the full structural breakdown of every panel. The concepts the rings encode are detailed below. Security state is owned by EDAMAME, never by the agent.


---

<div align="center">

![Agent Visibility – Easy View (Radial Governance Map)](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents.png)

*Screenshot of Agent Visibility – Easy View (Radial Governance Map)*

</div>

---


---

### 2. 🔧 Agent Visibility – Advanced View (Full Structural Page)


**Description:**
Switch the Agents tab to Advanced to review the full structural surface in one continuous page. Scroll from the inventory at the top down through MCP, SBOM, recursive delegation, critical subprocess usage, host blast radius, and the flight recorder. The wiki renders this view as a multi-part scroll gallery.


---

<div align="center">

![Agent Visibility – Advanced View (Full Structural Page)](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced.png)

*Screenshot of Agent Visibility – Advanced View (Full Structural Page)*

</div>


---

#### Host Blast Radius and Exposure – Sandboxes Sorted by Danger

<div align="center">

![Agent Visibility – Advanced View (Full Structural Page) - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll1.png)

</div>

Use Host Blast Radius to see which agents can reach the most of the host and to confine the unconfined ones first. An unsandboxed agent that also has passwordless sudo or touches critical subprocesses raises a dedicated posture threat so the risk is tracked alongside the system threats. The same panel context covers the AI-SDLC governance gap: if agents are present with no detected harness (AgentField, Rippletide, ...), adopt and install one for the user that launches the agents so policy, identity, budgets, tool allow-lists, and audit trails wrap every agent action and the 'AI agents run without a governance harness' threat clears.


---

#### Agent Inventory – Discovered Agents and Approve / Acknowledge

<div align="center">

![Agent Visibility – Advanced View (Full Structural Page) - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll2.png)

</div>

Use the inventory to confirm coverage at a glance: any agent present on disk should be observed. Approve or acknowledge per row; resume a paused observer from AI / Config to clear its 'unsecured' state.


---

#### MCP Servers – Discovery, Risk, and Capability Graph

<div align="center">

![Agent Visibility – Advanced View (Full Structural Page) - part 4](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll3.png)

</div>

Use MCP Servers to inventory every MCP endpoint an agent can reach, triage the risky ones, and flip to the graph to spot over-provisioned reach.


---

#### Agent SBOM – Supply Chain Projection and Diff

<div align="center">

![Agent Visibility – Advanced View (Full Structural Page) - part 5](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll4.png)

</div>

Use the Agent SBOM to approve a known-good component set and get alerted when the live composition drifts from it.


---

#### Critical Subprocess Usage – Sensitive Spawns (LLM-Free)

<div align="center">

![Agent Visibility – Advanced View (Full Structural Page) - part 6](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll5.png)

</div>

Use Critical Subprocess Usage to catch an agent reaching for a shell or package manager when its task never called for one.


---

#### Recursive Delegation – Depth, Cycles, and Privilege

<div align="center">

![Agent Visibility – Advanced View (Full Structural Page) - part 7](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll6.png)

</div>

Use Recursive Delegation to catch agents that spawn agents in unbounded loops or escalate privilege across the chain.


---

#### Flight Recorder – Structural Session Lifecycle (LLM-Free)

<div align="center">

![Agent Visibility – Advanced View (Full Structural Page) - part 8](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll7.png)

</div>

Use the Flight Recorder to reconstruct exactly what a session did and drill into any tool error -- structurally, without depending on an LLM.


---

<div align="center">

![Agent Visibility – Advanced View (Full Structural Page) - part 9](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll8.png)

</div>


---


---

### 3. 🔧 Agent History – Metrics Trends and Model Usage


**Description:**
Use History to track how much each model and agent has consumed over time without any LLM in the loop: pick a range, read the Model Usage table to see token/call volume and estimated cost per model (measured versus estimated), and scan the Trends charts for tokens, cost, LLM and MCP calls, network bytes, and file events with their top contributors. Refresh to pull the latest projection. The wiki renders this view as a multi-part scroll gallery. Security and usage state is owned by EDAMAME, never by the agent.


---

<div align="center">

![Agent History – Metrics Trends and Model Usage](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_history.png)

*Screenshot of Agent History – Metrics Trends and Model Usage*

</div>

---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_security/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*


Agents
======




* [🔐 Agents](#-agents)
	* [🖼️ Feature Overview](#-feature-overview)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Agents – Inventory (Fleet Command Centre)](#1--agents--inventory-fleet-command-centre)
		* [2. 🔧 Agent Visibility – Easy View (Radial Governance Map)](#2--agent-visibility--easy-view-radial-governance-map)
		* [3. 🔧 Agent Visibility – Advanced View (Full Structural Page)](#3--agent-visibility--advanced-view-full-structural-page)
			* [Host Blast Radius and Exposure – Sandboxes Sorted by Danger](#host-blast-radius-and-exposure--sandboxes-sorted-by-danger)
			* [Agent Inventory – Discovered Agents and Approve / Acknowledge](#agent-inventory--discovered-agents-and-approve--acknowledge)
			* [MCP Servers – Discovery, Risk, and Capability Graph](#mcp-servers--discovery-risk-and-capability-graph)
			* [Agent SBOM – Supply Chain Projection and Diff](#agent-sbom--supply-chain-projection-and-diff)
			* [Critical Subprocess Usage – Sensitive Spawns (LLM-Free)](#critical-subprocess-usage--sensitive-spawns-llm-free)
			* [Recursive Delegation – Depth, Cycles, and Privilege](#recursive-delegation--depth-cycles-and-privilege)
			* [Flight Recorder – Structural Session Lifecycle (LLM-Free)](#flight-recorder--structural-session-lifecycle-llm-free)
		* [4. 🔧 Agent Usage – Metrics Trends and Model Usage](#4--agent-usage--metrics-trends-and-model-usage)
		* [5. 🔧 Agent Behavior – Drift, Data Flows and Memory Stores](#5--agent-behavior--drift-data-flows-and-memory-stores)
		* [6. 🔧 Self-Augmentation Score – Skill Utilization and Context Tax](#6--self-augmentation-score--skill-utilization-and-context-tax)
	* [📋 Contents](#-contents)

---

![Feature: agents](https://img.shields.io/badge/Feature%3A%20agents-blue)

# 🔐 Agents


> **Overview**
> Use Agents to see which AI agents exist on this machine, which are actively observed, and what each is exposed to -- entirely without any LLM. The Inventory subtab is the fleet command centre: read the headline stat cards (spend, sessions in error, repeated failures, waste rate), scan the ranked agent list and alert feed, and click any agent or alert to open the per-agent detail card with its sessions, failure clusters, skills, and observer controls. The Blast Radius subtab is the approve/acknowledge surface: start at the validate banner, confirm the inventory shows every on-disk agent as observed, and approve or acknowledge per row. Inventory MCP endpoints and toggle the capability graph to spot over-provisioned reach, diff the agent supply chain against an approved baseline, catch recursive-delegation abuse and critical subprocess usage, review host blast radius sorted by danger with confinement remediation for unconfined agents, and drill into tool errors in the structural Flight Recorder. The Usage subtab is a read-only time-series view over the durable per-agent metrics history and the cross-agent model/provider usage summary -- token and call volume, estimated cost, LLM/MCP calls, network bytes, and file events over a selectable range. The Behavior subtab watches how each agent's conduct evolves: per-agent behavioral drift timelines, sensitive data flow summaries, and the memory/RAG store inventory, with a compact Open Divergence link to AI > Divergence for the canonical divergence verdicts. The Augmentation subtab answers 'how good am I at augmenting myself?' with a composite Self-Augmentation Score: a six-axis radar (coverage, utilization, diversity, leverage, efficiency, trend), the skill/tool-invocation histograms, the Agent -> Workspace -> Skill usage tree, the used/dormant/dead skill table, and a per-workspace breakdown of the always-on vs on-demand instruction context tax. Enable/disable and run-now observer controls live in AI / Config; this tab keeps only the LLM-free approve/acknowledge, usage, behavior, and augmentation surfaces. Security state is owned by EDAMAME, never by the agent.

## 🖼️ Feature Overview


---

<div align="center">

![Agents](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents.png)

*Main interface for Agents*

</div>

---

## ⚙️ Sub-Features


<a id="agents_overview"></a>

### 1. 🔧 Agents – Inventory (Fleet Command Centre)


**Description:**
Use Inventory as the 30-second fleet check: is spend on trend, are any agents erroring or wasting tokens, and did anything alert since the last look. Click a stat card, agent row, or alert card to drill into the per-agent detail (sessions, failure clusters, skills, observer controls). All numbers are deterministic core projections -- no language model is involved in this view.


---

<div align="center">

![Agents – Inventory (Fleet Command Centre)](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_overview.png)

*Screenshot of Agents – Inventory (Fleet Command Centre)*

</div>

---


---

<a id="agents"></a>

### 2. 🔧 Agent Visibility – Easy View (Radial Governance Map)


**Description:**
Use the Easy view to govern every AI agent on this host at a glance: read the radial map to see which agents reach the host and how far, start at the validate banner, then use 'Secure my fleet' to resume paused observers and acknowledge newly seen agents in a single action. Flip to Advanced for the full structural breakdown of every panel. The concepts the rings encode are detailed below. Security state is owned by EDAMAME, never by the agent.


---

<div align="center">

![Agent Visibility – Easy View (Radial Governance Map)](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents.png)

*Screenshot of Agent Visibility – Easy View (Radial Governance Map)*

</div>

---


---

<a id="agents_advanced"></a>

### 3. 🔧 Agent Visibility – Advanced View (Full Structural Page)


**Description:**
Switch the Blast Radius subtab to Advanced to review the full structural surface in one continuous page. Scroll from the inventory at the top down through MCP, SBOM, recursive delegation, critical subprocess usage, host blast radius, and the flight recorder. The wiki renders this view as a multi-part scroll gallery.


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

<a id="agents_usage"></a>

### 4. 🔧 Agent Usage – Metrics Trends and Model Usage


**Description:**
Use Usage to track how much each model and agent has consumed over time without any LLM in the loop: pick a range, read the Model Usage table to see token/call volume and estimated cost per model (measured versus estimated), and scan the Trends charts for tokens, cost, LLM and MCP calls, network bytes, and file events with their top contributors. Refresh to pull the latest projection. The wiki renders this view as a multi-part scroll gallery. Security and usage state is owned by EDAMAME, never by the agent.


---

<div align="center">

![Agent Usage – Metrics Trends and Model Usage](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_usage.png)

*Screenshot of Agent Usage – Metrics Trends and Model Usage*

</div>

---


---

<div align="center">

**Agent Usage – Metrics Trends and Model Usage — full page (scroll to see every section)**

*Part 2 of 2*

![Agent Usage – Metrics Trends and Model Usage - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_usage_scroll1.png)

</div>

---


---

<a id="agents_behavior"></a>

### 5. 🔧 Agent Behavior – Drift, Data Flows and Memory Stores


**Description:**
Use Behavior to watch how each agent's conduct evolves over time without any LLM in the loop: read the per-agent drift timelines to catch gradual departures from established behavior, scan the sensitive data flow summaries to see which sensitive material moved through which agent toward which destination, and review the memory/RAG store inventory to know what persistent state each agent keeps on disk. For the canonical intent-vs-telemetry divergence verdicts, follow the Open Divergence link to AI > Divergence. The wiki renders this view as a multi-part scroll gallery. Security state is owned by EDAMAME, never by the agent.


---

<div align="center">

![Agent Behavior – Drift, Data Flows and Memory Stores](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_behavior.png)

*Screenshot of Agent Behavior – Drift, Data Flows and Memory Stores*

</div>

---


---

<a id="agents_augmentation"></a>

### 6. 🔧 Self-Augmentation Score – Skill Utilization and Context Tax


**Description:**
Use Augmentation in its Easy 'Path of Enlightenment' view to see, per workspace, how far you are toward fully augmenting yourself: a glowing path driven by the composite score, emotionally labeled from Awakening to Enlightened, capped by attributed gates, and guided by a Best next step card with one CTA. The compact score area explains why the score looks the way it does by showing the weakest two axes and strongest axis among Coverage, Utilization, Diversity, Leverage, Efficiency, and Trend, plus a 'biggest drag' line naming the axis holding the score back the most. A lookback-window selector (24h / 7d / 30d) with a freshness label lets you widen the window and see when data was last refreshed, and stale nodes stay visible with a clock marker rather than blanking. Gates name the affected agent and reason or count -- security findings, blast-radius reasons, paused observer, budget breach type, and current divergence verdict -- and open the surface that resolves them; attributable security and blast gates hard-cap progression while a host-wide divergence signal only softly holds it, and the blind-spot gate can resume its paused observer inline. Next steps raise the score by fixing broken references, saving invoked-but-uncaptured reusable artifacts, consolidating duplicate skills, trimming unused always-on rules, reducing context-tax hotspots, describing hard-to-find skills, reviewing unused skills, improving low-quality skills, and eliminating workspace sprawl where similar skills are repeated across workspaces without a canonical shared artifact. Switch to Advanced for the full scoped score, usage tree, skill explorer, task economics, and context-tax breakdown. The score and every sub-score are owned by EDAMAME, never recomputed by the agent.


---

<div align="center">

![Self-Augmentation Score – Skill Utilization and Context Tax](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_augmentation.png)

*Screenshot of Self-Augmentation Score – Skill Utilization and Context Tax*

</div>

---


---

<div align="center">

**Self-Augmentation Score – Skill Utilization and Context Tax — full page (scroll to see every section)**

*Part 2 of 5*

![Self-Augmentation Score – Skill Utilization and Context Tax - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_augmentation_scroll1.png)

*Part 3 of 5*

![Self-Augmentation Score – Skill Utilization and Context Tax - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_augmentation_scroll2.png)

*Part 4 of 5*

![Self-Augmentation Score – Skill Utilization and Context Tax - part 4](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_augmentation_scroll3.png)

*Part 5 of 5*

![Self-Augmentation Score – Skill Utilization and Context Tax - part 5](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_augmentation_scroll4.png)

</div>

---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_security/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

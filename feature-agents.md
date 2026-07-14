
Agents
======




* [🔐 Agents](#-agents)
	* [🖼️ Feature Overview](#-feature-overview)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Enlightenment – Path of Enlightenment & Coach](#1--enlightenment--path-of-enlightenment--coach)
		* [2. 🔧 Augmentation – Self-Augmentation Score](#2--augmentation--self-augmentation-score)
		* [3. 🔧 Agents – Exposure (Easy View, Radial Governance Map)](#3--agents--exposure-easy-view-radial-governance-map)
		* [4. 🔧 Agents – Exposure (Advanced View, Health Band + Full Structural Page)](#4--agents--exposure-advanced-view-health-band--full-structural-page)
			* [Host Blast Radius and Exposure – Sandboxes Sorted by Danger](#host-blast-radius-and-exposure--sandboxes-sorted-by-danger)
			* [Agent Inventory – Discovered Agents and Approve / Acknowledge](#agent-inventory--discovered-agents-and-approve--acknowledge)
			* [MCP Servers – Discovery, Risk, and Capability Graph](#mcp-servers--discovery-risk-and-capability-graph)
			* [Critical Subprocess Usage – Sensitive Spawns (LLM-Free)](#critical-subprocess-usage--sensitive-spawns-llm-free)
			* [Flight Recorder – Security Evidence (LLM-Free)](#flight-recorder--security-evidence-llm-free)
		* [5. 🔧 Agents – Firewall: Tool-Call Firewall & Enforcement Wiring](#5--agents--firewall-tool-call-firewall--enforcement-wiring)
	* [📋 Contents](#-contents)

---

![Feature: agents](https://img.shields.io/badge/Feature%3A%20agents-blue)

# 🔐 Agents


> **Overview**
> Use Agents to see which AI agents exist on this machine, which are actively observed, and what each is exposed to. The Enlightenment subtab is the default landing; the Exposure subtab is both the 30-second fleet-health check and the approve/acknowledge surface. In the Easy view, read the host-centered constellation to see which agents reach the host and how far, then use 'Secure my fleet' to resume paused observers and acknowledge newly seen agents in one action; in the Advanced view, start at the fleet health band (work-safety banner, stat cards, ranked agent list, alert feed, repeated failures) and click any agent or alert to open the per-agent detail card with its sessions, failure clusters, skills, and observer controls, then scroll into the structural panels: review host blast radius sorted by danger with confinement remediation for unconfined agents, confirm the inventory shows every on-disk agent as observed and approve or acknowledge per row, inventory MCP endpoints and toggle the capability graph to spot over-provisioned reach, catch critical subprocess usage, and drill into tool errors in the security Flight Recorder. The Firewall subtab is where you gate agent tool calls BEFORE they run: pick the firewall mode (recommend / confirm / block), approve or deny held tool calls in the pending queue, audit the hash-chained receipts, and check which agents are wired for enforcement via hooks or plugins. The Enlightenment subtab answers 'how good am I at augmenting myself?' with a per-workspace 'Path of Enlightenment' -- a glowing progression from Awakening to Enlightened driven by the composite Self-Augmentation Score, capped by attributed gates (security findings, blast radius, divergence, paused observer) guided by a Best next step card, and backed by the Enlightenment Coach for on-demand LLM-processed guidance that folds in the fleet's security posture; the Augmentation subtab is the full Self-Augmentation Score surface with a six-axis quality radar (utilization, diversity, leverage, efficiency, trend, craft) plus a coverage confidence badge, the skill/tool-invocation histograms, the Agent -> Workspace -> Skill usage tree, the used/dormant/dead skill table, and a per-workspace breakdown of the always-on vs on-demand instruction context tax. Enable/disable and run-now observer controls live in AI / Config; behavioral telemetry, divergence verdicts, and drift history live in AI > Divergence and AI > Compliance. Security state is owned by EDAMAME, never by the agent.

## 🖼️ Feature Overview


---

<div align="center">

![Agents](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents.png)

*Main interface for Agents*

</div>

---

## ⚙️ Sub-Features


<a id="agents_enlightenment"></a>

### 1. 🔧 Enlightenment – Path of Enlightenment & Coach


**Description:**
Use Enlightenment to see, per workspace, how far you are toward fully augmenting yourself: a glowing path driven by the composite score, emotionally labeled from Awakening to Enlightened, capped by attributed gates, and guided by a Best next step card with one CTA. The compact score area explains why the score looks the way it does by showing the weakest two axes and strongest axis among Coverage, Utilization, Diversity, Leverage, Efficiency, Trend, and Craft, plus a 'biggest drag' line naming the axis holding the score back the most. A lookback-window selector (24h / 7d / 30d) with a freshness label lets you widen the window and see when data was last refreshed, and stale nodes stay visible with a clock marker rather than blanking. Gates name the affected agent and reason or count -- security findings, blast-radius reasons, paused observer, and current divergence verdict -- and open the surface that resolves them; attributable security and blast gates hard-cap progression while a host-wide divergence signal only softly holds it, and the blind-spot gate can resume its paused observer inline. Next steps raise the score by fixing broken references, saving invoked-but-uncaptured reusable artifacts, consolidating duplicate skills, reducing context-tax hotspots, describing hard-to-find skills, reviewing unused skills, improving low-quality skills, eliminating workspace sprawl where similar skills are repeated across workspaces without a canonical shared artifact, authoring skills for recurring tool failures, easing context-compaction pressure, scrubbing secret exposures from agent context, and reviewing prompt-injection bait. Ask the Enlightenment Coach for an LLM-processed reading that folds the fleet's security posture into the guidance. The score and every sub-score are owned by EDAMAME, never recomputed by the agent.


---

<div align="center">

![Enlightenment – Path of Enlightenment & Coach](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_enlightenment.png)

*Screenshot of Enlightenment – Path of Enlightenment & Coach*

</div>

---


---

<div align="center">

**Enlightenment – Path of Enlightenment & Coach — full page (scroll to see every section)**

*Part 2 of 3*

![Enlightenment – Path of Enlightenment & Coach - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_enlightenment_scroll1.png)

*Part 3 of 3*

![Enlightenment – Path of Enlightenment & Coach - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_enlightenment_scroll2.png)

</div>

---


---

<a id="agents_augmentation"></a>

### 2. 🔧 Augmentation – Self-Augmentation Score


**Description:**
Use Augmentation to analyze how effectively you augment yourself with the installed skills and tools: scope by the shared 24h / 7d / 30d lookback window (the same window selection carries across every Agents subtab), agent, or workspace, read the composite score and its six sub-axes on the radar, spot used, dormant, and dead skills in the table, trim always-on context-tax hotspots, and drill into the usage tree, skill explorer, and task economics. The guided flavour of the same signals -- the glowing Path of Enlightenment with its gates, next steps, and Coach -- lives on the Enlightenment subtab. The score and every sub-score are owned by EDAMAME, never recomputed by the agent.


---

<div align="center">

![Augmentation – Self-Augmentation Score](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_augmentation.png)

*Screenshot of Augmentation – Self-Augmentation Score*

</div>

---


---

<div align="center">

**Augmentation – Self-Augmentation Score — full page (scroll to see every section)**

*Part 2 of 5*

![Augmentation – Self-Augmentation Score - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_augmentation_scroll1.png)

*Part 3 of 5*

![Augmentation – Self-Augmentation Score - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_augmentation_scroll2.png)

*Part 4 of 5*

![Augmentation – Self-Augmentation Score - part 4](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_augmentation_scroll3.png)

*Part 5 of 5*

![Augmentation – Self-Augmentation Score - part 5](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_augmentation_scroll4.png)

</div>

---


---

<a id="agents"></a>

### 3. 🔧 Agents – Exposure (Easy View, Radial Governance Map)


**Description:**
Use the Easy view to govern every AI agent on this host at a glance: read the radial map to see which agents reach the host and how far, start at the validate banner, then use 'Secure my fleet' to resume paused observers and acknowledge newly seen agents in a single action. Flip to Advanced for the fleet health band and the full structural breakdown of every panel. The shared 24h / 7d / 30d lookback selector in the header scopes the fleet health band and the critical-subprocess usage -- the same window selection carries across every Agents subtab. The concepts the rings encode are detailed below. Security state is owned by EDAMAME, never by the agent.


---

<div align="center">

![Agents – Exposure (Easy View, Radial Governance Map)](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents.png)

*Screenshot of Agents – Exposure (Easy View, Radial Governance Map)*

</div>

---


---

<a id="agents_advanced"></a>

### 4. 🔧 Agents – Exposure (Advanced View, Health Band + Full Structural Page)


**Description:**
Switch the Exposure subtab to Advanced to review the fleet health band and the full structural surface in one continuous page. Start at the health band for the 30-second 'AI work safety' check -- is anything alerting, erroring, diverging, or wasting tokens -- and click any stat card, agent row, or alert card to drill into the per-agent detail (sessions, failure clusters, skills, observer controls). Then scroll from the host blast radius down through the inventory, MCP servers, critical subprocess usage, and the security flight recorder. The wiki renders this view as a multi-part scroll gallery.


---

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page)](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced.png)

*Screenshot of Agents – Exposure (Advanced View, Health Band + Full Structural Page)*

</div>


---

#### Host Blast Radius and Exposure – Sandboxes Sorted by Danger

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll1.png)

</div>

Use Host Blast Radius to see which agents can reach the most of the host and to confine the unconfined ones first. An unsandboxed agent that also has passwordless sudo or touches critical subprocesses raises a dedicated posture threat so the risk is tracked alongside the system threats. The same panel context covers the AI agent governance gap: if agents are present with no detected harness (AgentField, Rippletide, ...), adopt and install one for the user that launches the agents so policy, identity, budgets, tool allow-lists, and audit trails wrap every agent action and the 'AI agents run without a governance harness' threat clears.


---

#### Agent Inventory – Discovered Agents and Approve / Acknowledge

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll2.png)

</div>

Use the inventory to confirm coverage at a glance: any agent present on disk should be observed. Approve or acknowledge per row; resume a paused observer from AI / Config to clear its 'unsecured' state.


---

#### MCP Servers – Discovery, Risk, and Capability Graph

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 4](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll3.png)

</div>

Use MCP Servers to inventory every MCP endpoint an agent can reach, triage the risky ones, and flip to the graph to spot over-provisioned reach.


---

#### Critical Subprocess Usage – Sensitive Spawns (LLM-Free)

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 5](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll4.png)

</div>

Use Critical Subprocess Usage to catch an agent reaching for a shell or package manager when its task never called for one.


---

#### Flight Recorder – Security Evidence (LLM-Free)

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 6](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll5.png)

</div>

Use the Flight Recorder to reconstruct exactly what a security-relevant session did and drill into any tool error -- structurally, without depending on an LLM.


---

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 7](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll6.png)

</div>


---

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 8](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_advanced_scroll7.png)

</div>


---


---

<a id="agents_firewall"></a>

### 5. 🔧 Agents – Firewall: Tool-Call Firewall & Enforcement Wiring


**Description:**
Use the Firewall subtab to configure the tool-call firewall, approve or deny pending tool calls, audit the hash-chained receipts, and check which agents are wired for enforcement. Start in recommend mode to see what would have been flagged, graduate to confirm to hold risky calls for approval, and use block for hard enforcement on wired agents.


---

<div align="center">

![Agents – Firewall: Tool-Call Firewall & Enforcement Wiring](https://github.com/edamametechnologies/edamame_security/wiki/images/00_agents_firewall.png)

*Screenshot of Agents – Firewall: Tool-Call Firewall & Enforcement Wiring*

</div>

---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_security/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

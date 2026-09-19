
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
			* [Agent Inventory – Installed vs Observed](#agent-inventory--installed-vs-observed)
			* [MCP Servers – Discovery, Risk, and Capability Graph](#mcp-servers--discovery-risk-and-capability-graph)
			* [Critical Subprocess Usage – Sensitive Spawns (LLM-Free)](#critical-subprocess-usage--sensitive-spawns-llm-free)
			* [Flight Recorder – Security Evidence (LLM-Free)](#flight-recorder--security-evidence-llm-free)
		* [5. 🔧 Divergence – Divergence Monitor with Easy / Advanced Views](#5--divergence--divergence-monitor-with-easy--advanced-views)
			* [Easy View – Source Quadrants, Forecast Branches, and Live Activity](#easy-view--source-quadrants-forecast-branches-and-live-activity)
			* [Easy View Rewind – Historical Snapshot Scrubber](#easy-view-rewind--historical-snapshot-scrubber)
			* [Easy View Selection Card – Source, Process, Forecast, Activity](#easy-view-selection-card--source-process-forecast-activity)
			* [Behavioral Model – Declared Intent Window](#behavioral-model--declared-intent-window)
			* [Divergence Verdict – Correlated Evidence Review](#divergence-verdict--correlated-evidence-review)
			* [Contributing Agents – Per-Source Intent Breakdown](#contributing-agents--per-source-intent-breakdown)
			* [Injection History – Published Intent Snapshots](#injection-history--published-intent-snapshots)
			* [Verdict History – Correlated Outcome Timeline](#verdict-history--correlated-outcome-timeline)
		* [6. 🔧 Divergence – Advanced View (Declared Intent vs Live Telemetry)](#6--divergence--advanced-view-declared-intent-vs-live-telemetry)
		* [7. 🔧 Compliance – OWASP Gen AI Scorecard](#7--compliance--owasp-gen-ai-scorecard)
			* [Scorecard Grid – Deterministic Category Grades](#scorecard-grid--deterministic-category-grades)
			* [Category Detail – Contributing Findings and OWASP Reference](#category-detail--contributing-findings-and-owasp-reference)
		* [8. 🔧 Compliance – Trust Controls Scorecard](#8--compliance--trust-controls-scorecard)
		* [9. 🔧 Compliance – MITRE ATLAS Detection Coverage Map](#9--compliance--mitre-atlas-detection-coverage-map)
	* [📋 Contents](#-contents)

---

![Feature: agents](https://img.shields.io/badge/Feature%3A%20agents-blue)

# 🔐 Agents


> **Overview**
> Use Agents for host-side agent visibility: Enlightenment (path + coach), Augmentation (self-augmentation score), Exposure (fleet health, blast radius including nono/srt harnesses, inventory, MCP, recorder). Enable observers in AI / Config. Plugin install and Firewall subtab retired 1.7.0. Since 2.0 the section also hosts Divergence (the monitor with its Easy and Advanced views) and Compliance (the OWASP Gen AI, Trust Controls and MITRE ATLAS scorecards).

## 🖼️ Feature Overview


---

<div align="center">

![Agents](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents.png)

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

![Enlightenment – Path of Enlightenment & Coach](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_enlightenment.png)

*Screenshot of Enlightenment – Path of Enlightenment & Coach*

</div>

---


---

<div align="center">

**Enlightenment – Path of Enlightenment & Coach — full page (scroll to see every section)**

*Part 2 of 2*

![Enlightenment – Path of Enlightenment & Coach - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_enlightenment_scroll1.png)

</div>

---


---

<a id="agents_augmentation"></a>

### 2. 🔧 Augmentation – Self-Augmentation Score


**Description:**
Use Augmentation to analyze how effectively you augment yourself with the installed skills and tools: scope by the shared 24h / 7d / 30d lookback window (the same window selection carries across every Agents subtab), agent, or workspace, read the composite score and its six sub-axes on the radar, spot used, dormant, and dead skills in the table, trim always-on context-tax hotspots, and drill into the usage tree, skill explorer, and task economics. The guided flavour of the same signals -- the glowing Path of Enlightenment with its gates, next steps, and Coach -- lives on the Enlightenment subtab. The score and every sub-score are owned by EDAMAME, never recomputed by the agent.


---

<div align="center">

![Augmentation – Self-Augmentation Score](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_augmentation.png)

*Screenshot of Augmentation – Self-Augmentation Score*

</div>

---


---

<div align="center">

**Augmentation – Self-Augmentation Score — full page (scroll to see every section)**

*Part 2 of 3*

![Augmentation – Self-Augmentation Score - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_augmentation_scroll1.png)

*Part 3 of 3*

![Augmentation – Self-Augmentation Score - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_augmentation_scroll2.png)

</div>

---


---

<a id="agents"></a>

### 3. 🔧 Agents – Exposure (Easy View, Radial Governance Map)


**Description:**
Use the Easy view to govern every AI agent on this host at a glance: read the radial map to see which agents reach the host and how far, start at the validate banner, then use 'Secure my fleet' to resume paused observers and acknowledge newly seen agents in a single action. Flip to Advanced for the fleet health band and the full structural breakdown of every panel. The shared 24h / 7d / 30d lookback selector in the header scopes the fleet health band and the critical-subprocess usage -- the same window selection carries across every Agents subtab. The concepts the rings encode are detailed below. Security state is owned by EDAMAME, never by the agent.


---

<div align="center">

![Agents – Exposure (Easy View, Radial Governance Map)](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents.png)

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

![Agents – Exposure (Advanced View, Health Band + Full Structural Page)](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_advanced.png)

*Screenshot of Agents – Exposure (Advanced View, Health Band + Full Structural Page)*

</div>


---

#### Host Blast Radius and Exposure – Sandboxes Sorted by Danger

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_advanced_scroll1.png)

</div>

Use Host Blast Radius to see which agents can reach the most of the host and to confine the unconfined ones first. An unsandboxed agent that also has passwordless sudo or touches critical subprocesses raises a dedicated posture threat so the risk is tracked alongside the system threats. The same panel context covers the AI agent governance gap: if agents are present with no detected harness (AgentField, Rippletide, ...), adopt and install one for the user that launches the agents so policy, identity, budgets, tool allow-lists, and audit trails wrap every agent action and the 'AI agents run without a governance harness' threat clears.


---

#### Agent Inventory – Installed vs Observed

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_advanced_scroll2.png)

</div>

Use the inventory to confirm coverage at a glance. Installed means the agent product is on this host; observed means EDAMAME is reading its transcripts (or receiving a plugin push). An installed agent that has never run stays 'Installed, not yet observed' until it writes transcripts. Resume a paused observer from AI / Config to clear an 'unsecured' state.


---

#### MCP Servers – Discovery, Risk, and Capability Graph

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 4](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_advanced_scroll3.png)

</div>

Use MCP Servers to inventory every MCP endpoint an agent can reach, triage the risky ones, and flip to the graph to spot over-provisioned reach.


---

#### Critical Subprocess Usage – Sensitive Spawns (LLM-Free)

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 5](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_advanced_scroll4.png)

</div>

Use Critical Subprocess Usage to catch an agent reaching for a shell or package manager when its task never called for one.


---

#### Flight Recorder – Security Evidence (LLM-Free)

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 6](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_advanced_scroll5.png)

</div>

Use the Flight Recorder to reconstruct exactly what a security-relevant session did and drill into any tool error -- structurally, without depending on an LLM.


---

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 7](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_advanced_scroll6.png)

</div>


---

<div align="center">

![Agents – Exposure (Advanced View, Health Band + Full Structural Page) - part 8](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_advanced_scroll7.png)

</div>


---


---

<a id="agents_divergence"></a>

### 5. 🔧 Divergence – Divergence Monitor with Easy / Advanced Views


**Description:**
Use Divergence to watch the Divergence monitor in the view that best fits the question. Start in Easy to see, at a glance, which source predicted which process branch, what that branch actually touched, and how far real activity stayed inside the forecast; rewind through recent detector snapshots on the timeline when one moment is not enough. Flip to Advanced to compare declared agent intent against live system telemetry, review behavioral injection and verdict history, confirm via the MCP status badge that external agents can inject intent, and expand the history sections to inspect per-agent behavioral drift, past injections, and verdict outcomes. Both views share the same 'Divergence monitor' headline and the same actions (View session, View process, Mark process safe, Dismiss, Restore). Model-independent vulnerability findings appear in the Security radar; vulnerability findings timeline lives in the History subtab. The security guarantee here comes from EDAMAME's host-side transcript observer, which monitors any agent discovered on disk even with no plugin installed; optional agent packages remain cooperative contributors for off-host coverage and in-agent action channels, and never adjudicate verdicts.


---

<div align="center">

![Divergence – Divergence Monitor with Easy / Advanced Views](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_divergence.png)

*Screenshot of Divergence – Divergence Monitor with Easy / Advanced Views*

</div>

---

#### Easy View – Source Quadrants, Forecast Branches, and Live Activity

Use the quadrant graph to answer who forecasted what, which process branch ran, and which part of the system that branch touched.

#### Easy View Rewind – Historical Snapshot Scrubber

Use the timeline when a single snapshot is not enough. Scrub backward to see when a branch first drifted, when it returned to plan, and whether the source/process structure changed meaningfully between detector runs.

#### Easy View Selection Card – Source, Process, Forecast, Activity

Use the selected card to turn a visual branch signal into a concrete explanation and the right next action without leaving the Easy view.

#### Behavioral Model – Declared Intent Window

Use this section to confirm which agents contributed to the merged model and what each declared it would do before interpreting any divergence verdict.

#### Divergence Verdict – Correlated Evidence Review

Use this section to determine whether observed behavior still matches the declared behavioral model.

#### Contributing Agents – Per-Source Intent Breakdown

Use this section to confirm which agents contributed to the merged model and verify per-source slice details before interpreting any divergence verdict.

#### Injection History – Published Intent Snapshots

Expand this section to confirm which intent window was active before a later verdict or detector finding appeared.

#### Verdict History – Correlated Outcome Timeline

Expand this section to see when behavior drifted, when it cleared, and which evidence bundle produced each outcome.


---

<a id="agents_divergence_advanced"></a>

### 6. 🔧 Divergence – Advanced View (Declared Intent vs Live Telemetry)


**Description:**
Switch the Divergence subtab to Advanced to compare declared agent intent against live system telemetry on one coordinated page: read the behavioral model snapshot, confirm the latest divergence verdict and its evidence bundle, see which agents contributed intent, and expand the injection and verdict history to inspect past windows and outcomes. Flip back to Easy for the at-a-glance source-centric quadrant map.


---

<div align="center">

![Divergence – Advanced View (Declared Intent vs Live Telemetry)](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_divergence_advanced.png)

*Screenshot of Divergence – Advanced View (Declared Intent vs Live Telemetry)*

</div>

---


---

<a id="agents_compliance_owasp"></a>

### 7. 🔧 Compliance – OWASP Gen AI Scorecard


**Description:**
Use the OWASP Gen AI view to read agent posture against an industry-standard taxonomy at a glance. The scorecard is fully deterministic, so a grade reflects observed structural facts (MCP exposure, capability sprawl, recursive delegation, blast radius, critical subprocess usage), not a model opinion. Start with the at-risk categories, expand a card to read the contributing findings with their severity and alertable status, check the enforcement badge to know whether EDAMAME blocks or only monitors that control today, follow the OWASP reference link for the authoritative category definition, and pivot to the Agents tab for the underlying detail.


---

#### Scorecard Grid – Deterministic Category Grades

<div align="center">

![Compliance – OWASP Gen AI Scorecard](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_owasp.png)

</div>

Scan the grid for at-risk categories first; the grade is computed deterministically with no LLM in the loop.


---

<div align="center">

![Compliance – OWASP Gen AI Scorecard - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_owasp_scroll1.png)

</div>


---

#### Category Detail – Contributing Findings and OWASP Reference

<div align="center">

![Compliance – OWASP Gen AI Scorecard - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_owasp_scroll2.png)

</div>

Open a card to see exactly which findings drove the grade -- their severity and whether they are alertable -- follow the reference link to the authoritative OWASP category definition, and pivot to the named Agents-tab panel for the underlying detail.


---


---

<a id="agents_compliance_trust_controls"></a>

### 8. 🔧 Compliance – Trust Controls Scorecard


**Description:**
Use Trust Controls to read agent posture against the trustcontrols.ai catalog and its ISO cross-mappings. The enforcement badges are the honesty layer: 'monitoring only' means the control expects blocking that EDAMAME does not perform yet, so treat those rows as visibility rather than prevention. Start with domains showing findings, expand rows to read the coverage rationale and contributing findings, and use the out-of-scope section to understand which catalog controls a runtime observer intentionally does not claim.


---

<div align="center">

![Compliance – Trust Controls Scorecard](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_trust_controls.png)

*Screenshot of Compliance – Trust Controls Scorecard*

</div>

---


---

<div align="center">

**Compliance – Trust Controls Scorecard — full page (scroll to see every section)**

*Part 2 of 7*

![Compliance – Trust Controls Scorecard - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_trust_controls_scroll1.png)

*Part 3 of 7*

![Compliance – Trust Controls Scorecard - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_trust_controls_scroll2.png)

*Part 4 of 7*

![Compliance – Trust Controls Scorecard - part 4](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_trust_controls_scroll3.png)

*Part 5 of 7*

![Compliance – Trust Controls Scorecard - part 5](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_trust_controls_scroll4.png)

*Part 6 of 7*

![Compliance – Trust Controls Scorecard - part 6](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_trust_controls_scroll5.png)

*Part 7 of 7*

![Compliance – Trust Controls Scorecard - part 7](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_trust_controls_scroll6.png)

</div>

---


---

<a id="agents_compliance_atlas"></a>

### 9. 🔧 Compliance – MITRE ATLAS Detection Coverage Map


**Description:**
Use MITRE ATLAS to answer a detection-engineering question rather than a compliance one: for a given adversarial-ML technique, would this host see it, and on what evidence. Read the scope note first -- the map covers the runtime-observable subset, so state that denominator rather than the full published matrix when reporting coverage. The per-row coverage rationale is the substance: it names the telemetry behind each claim, so you can tell a shipped detector from an inferred signal. Start with tactics showing findings, expand rows to read the rationale and the contributing findings, and follow the technique link when you need the authoritative ATLAS definition. Unlike Trust Controls, this view does not re-project the OWASP pipeline -- findings carry their own ATLAS technique tags, so a row is independent evidence and the OWASP chip is a cross-reference only.


---

<div align="center">

![Compliance – MITRE ATLAS Detection Coverage Map](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_atlas.png)

*Screenshot of Compliance – MITRE ATLAS Detection Coverage Map*

</div>

---


---

<div align="center">

**Compliance – MITRE ATLAS Detection Coverage Map — full page (scroll to see every section)**

*Part 2 of 5*

![Compliance – MITRE ATLAS Detection Coverage Map - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_atlas_scroll1.png)

*Part 3 of 5*

![Compliance – MITRE ATLAS Detection Coverage Map - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_atlas_scroll2.png)

*Part 4 of 5*

![Compliance – MITRE ATLAS Detection Coverage Map - part 4](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_atlas_scroll3.png)

*Part 5 of 5*

![Compliance – MITRE ATLAS Detection Coverage Map - part 5](https://github.com/edamametechnologies/edamame_security/wiki/images/02_agents_compliance_atlas_scroll4.png)

</div>

---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_security/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

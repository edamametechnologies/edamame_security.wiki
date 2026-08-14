
AI
==




* [🔐 AI](#-ai)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Security – Easy Onboarding and Visual Action Priority Map](#1--security--easy-onboarding-and-visual-action-priority-map)
			* [Priority Rings – Spatial Risk Mapping](#priority-rings--spatial-risk-mapping)
			* [Filters – Status and Type Selection](#filters--status-and-type-selection)
			* [Activation Controls and Loop Cadence – Quick AI Start](#activation-controls-and-loop-cadence--quick-ai-start)
		* [2. 🔧 History – AI Actions and Vulnerability Findings](#2--history--ai-actions-and-vulnerability-findings)
			* [AI Actions – Complete Audit Trail](#ai-actions--complete-audit-trail)
			* [Token Usage – Monitor AI Consumption](#token-usage--monitor-ai-consumption)
			* [Vulnerability Findings – Unified List Rows](#vulnerability-findings--unified-list-rows)
			* [Finding Detail – Shared AgenticActionDetailsCard](#finding-detail--shared-agenticactiondetailscard)
		* [3. 🔧 Compliance – OWASP Gen AI Scorecard](#3--compliance--owasp-gen-ai-scorecard)
			* [Scorecard Grid – Deterministic Category Grades](#scorecard-grid--deterministic-category-grades)
			* [Category Detail – Contributing Findings and OWASP Reference](#category-detail--contributing-findings-and-owasp-reference)
		* [4. 🔧 Compliance – Trust Controls Scorecard](#4--compliance--trust-controls-scorecard)
		* [5. 🔧 Compliance – MITRE ATLAS Detection Coverage Map](#5--compliance--mitre-atlas-detection-coverage-map)
		* [6. 🔧 Divergence – Divergence Monitor with Easy / Advanced Views](#6--divergence--divergence-monitor-with-easy--advanced-views)
			* [Easy View – Source Quadrants, Forecast Branches, and Live Activity](#easy-view--source-quadrants-forecast-branches-and-live-activity)
			* [Easy View Rewind – Historical Snapshot Scrubber](#easy-view-rewind--historical-snapshot-scrubber)
			* [Easy View Selection Card – Source, Process, Forecast, Activity](#easy-view-selection-card--source-process-forecast-activity)
			* [Behavioral Model – Declared Intent Window](#behavioral-model--declared-intent-window)
			* [Divergence Verdict – Correlated Evidence Review](#divergence-verdict--correlated-evidence-review)
			* [Contributing Agents – Per-Source Intent Breakdown](#contributing-agents--per-source-intent-breakdown)
			* [Injection History – Published Intent Snapshots](#injection-history--published-intent-snapshots)
			* [Verdict History – Correlated Outcome Timeline](#verdict-history--correlated-outcome-timeline)
		* [7. 🔧 Divergence – Advanced View (Declared Intent vs Live Telemetry)](#7--divergence--advanced-view-declared-intent-vs-live-telemetry)
		* [8. 🔧 Settings – Provider, Delivery, and MCP Configuration](#8--settings--provider-delivery-and-mcp-configuration)
			* [Cloud LLM – EDAMAME Portal AI Service](#cloud-llm--edamame-portal-ai-service)
			* [Use Your Own LLM – BYOLLM](#use-your-own-llm--byollm)
			* [Refresh Frequency – Engine Cadence Control](#refresh-frequency--engine-cadence-control)
			* [Slack Delivery – Team Notifications](#slack-delivery--team-notifications)
			* [Telegram Delivery – Interactive Predefined Replies](#telegram-delivery--interactive-predefined-replies)
			* [Capture Detail – Agent Context Privacy Tiers](#capture-detail--agent-context-privacy-tiers)
			* [Dismissal Rules – Recurrence-Aware Suppressions](#dismissal-rules--recurrence-aware-suppressions)
			* [Transcript Observer – Per-Agent Controls](#transcript-observer--per-agent-controls)
			* [Server Controls – Start/Stop MCP](#server-controls--startstop-mcp)
			* [MCP Authentication – Pairing and PSK](#mcp-authentication--pairing-and-psk)
			* [Available Tools – MCP Security APIs](#available-tools--mcp-security-apis)
			* [Integration Guide – MCP Pairing and Optional Packages](#integration-guide--mcp-pairing-and-optional-packages)
	* [📋 Contents](#-contents)

---

![Feature: agentic](https://img.shields.io/badge/Feature%3A%20agentic-blue)

# 🔐 AI


> **Overview**
> Use this tab to automate security triage and remediation with AI. Start in Security to choose Watchdog or Assistant mode and visualize priorities alongside vulnerability findings, continue in History for unified action and per-finding vulnerability review with read-status tracking, open OWASP to read the GenAI Top 10 scorecard mapping live agent risks onto each OWASP category as covered, at-risk, or not-applicable, open Divergence to see the Divergence monitor in either Easy view (source-centric quadrant map with timeline rewind) or Advanced view (behavioral-model hero card, verdict panel, and history sections) via the Easy / Advanced pill toggle with flip animation, and manage portal sign-in, engine cadence, delivery channels, custom LLMs, and MCP access from Settings. The security guarantee comes from EDAMAME's host-side transcript observer, which monitors any agent the moment it is discovered on disk, with no plugin installed, and that a compromised agent cannot pause or silence. Workstation prevention is via third-party sandboxes (nono, Anthropic srt) detected as governance harnesses.

## ⚙️ Sub-Features


<a id="ai_radar"></a>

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

#### Priority Rings – Spatial Risk Mapping

Resolve inner-ring items first to reduce critical risk fastest. Then work outward by decreasing priority.

#### Filters – Status and Type Selection

Use filters to isolate one workload type at a time. This keeps triage focused and avoids missing urgent items.

#### Activation Controls and Loop Cadence – Quick AI Start

Activate or switch automation mode directly from the radar and tune cadence in place. Confirm sign-in state before launching cloud-backed runs.


---

<a id="ai_history"></a>

### 2. 🔧 History – AI Actions and Vulnerability Findings


**Description:**
Use History as the single review surface for AI decisions and vulnerability findings. Triage actions by status, type, and read state; review vulnerability findings by severity and dismissed state; use Mark all as read for large batches.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![History – AI Actions and Vulnerability Findings - List](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_history.png) | ![History – AI Actions and Vulnerability Findings - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_history_selected.png) |

*Screenshot of History – AI Actions and Vulnerability Findings - Multi-pane layout showing list and detail views*

</div>

---

#### AI Actions – Complete Audit Trail

Use this section as your audit trail of AI decisions. Filter by status, type, or read state and apply confirm, undo, or mark-as-read actions safely.

#### Token Usage – Monitor AI Consumption

Track token usage to control cost and detect spikes. Tune schedule or provider when consumption drifts.

#### Vulnerability Findings – Unified List Rows

Scan findings in the same list rhythm as actions. Use type and dismissed filters to separate active triage from cleared noise.

#### Finding Detail – Shared AgenticActionDetailsCard

Use one detail pattern for every history entry so operators never switch mental models between actions and findings.


---

<a id="ai_compliance_owasp"></a>

### 3. 🔧 Compliance – OWASP Gen AI Scorecard


**Description:**
Use the OWASP Gen AI view to read agent posture against an industry-standard taxonomy at a glance. The scorecard is fully deterministic, so a grade reflects observed structural facts (MCP exposure, capability sprawl, recursive delegation, blast radius, critical subprocess usage), not a model opinion. Start with the at-risk categories, expand a card to read the contributing findings with their severity and alertable status, check the enforcement badge to know whether EDAMAME blocks or only monitors that control today, follow the OWASP reference link for the authoritative category definition, and pivot to the Agents tab for the underlying detail.


---

#### Scorecard Grid – Deterministic Category Grades

<div align="center">

![Compliance – OWASP Gen AI Scorecard](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_owasp.png)

</div>

Scan the grid for at-risk categories first; the grade is computed deterministically with no LLM in the loop.


---

<div align="center">

![Compliance – OWASP Gen AI Scorecard - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_owasp_scroll1.png)

</div>


---

#### Category Detail – Contributing Findings and OWASP Reference

<div align="center">

![Compliance – OWASP Gen AI Scorecard - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_owasp_scroll2.png)

</div>

Open a card to see exactly which findings drove the grade -- their severity and whether they are alertable -- follow the reference link to the authoritative OWASP category definition, and pivot to the named Agents-tab panel for the underlying detail.


---


---

<a id="ai_compliance_trust_controls"></a>

### 4. 🔧 Compliance – Trust Controls Scorecard


**Description:**
Use Trust Controls to read agent posture against the trustcontrols.ai catalog and its ISO cross-mappings. The enforcement badges are the honesty layer: 'monitoring only' means the control expects blocking that EDAMAME does not perform yet, so treat those rows as visibility rather than prevention. Start with domains showing findings, expand rows to read the coverage rationale and contributing findings, and use the out-of-scope section to understand which catalog controls a runtime observer intentionally does not claim.


---

<div align="center">

![Compliance – Trust Controls Scorecard](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_trust_controls.png)

*Screenshot of Compliance – Trust Controls Scorecard*

</div>

---


---

<div align="center">

**Compliance – Trust Controls Scorecard — full page (scroll to see every section)**

*Part 2 of 7*

![Compliance – Trust Controls Scorecard - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_trust_controls_scroll1.png)

*Part 3 of 7*

![Compliance – Trust Controls Scorecard - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_trust_controls_scroll2.png)

*Part 4 of 7*

![Compliance – Trust Controls Scorecard - part 4](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_trust_controls_scroll3.png)

*Part 5 of 7*

![Compliance – Trust Controls Scorecard - part 5](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_trust_controls_scroll4.png)

*Part 6 of 7*

![Compliance – Trust Controls Scorecard - part 6](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_trust_controls_scroll5.png)

*Part 7 of 7*

![Compliance – Trust Controls Scorecard - part 7](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_trust_controls_scroll6.png)

</div>

---


---

<a id="ai_compliance_atlas"></a>

### 5. 🔧 Compliance – MITRE ATLAS Detection Coverage Map


**Description:**
Use MITRE ATLAS to answer a detection-engineering question rather than a compliance one: for a given adversarial-ML technique, would this host see it, and on what evidence. Read the scope note first -- the map covers the runtime-observable subset, so state that denominator rather than the full published matrix when reporting coverage. The per-row coverage rationale is the substance: it names the telemetry behind each claim, so you can tell a shipped detector from an inferred signal. Start with tactics showing findings, expand rows to read the rationale and the contributing findings, and follow the technique link when you need the authoritative ATLAS definition. Unlike Trust Controls, this view does not re-project the OWASP pipeline -- findings carry their own ATLAS technique tags, so a row is independent evidence and the OWASP chip is a cross-reference only.


---

<div align="center">

![Compliance – MITRE ATLAS Detection Coverage Map](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_atlas.png)

*Screenshot of Compliance – MITRE ATLAS Detection Coverage Map*

</div>

---


---

<div align="center">

**Compliance – MITRE ATLAS Detection Coverage Map — full page (scroll to see every section)**

*Part 2 of 5*

![Compliance – MITRE ATLAS Detection Coverage Map - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_atlas_scroll1.png)

*Part 3 of 5*

![Compliance – MITRE ATLAS Detection Coverage Map - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_atlas_scroll2.png)

*Part 4 of 5*

![Compliance – MITRE ATLAS Detection Coverage Map - part 4](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_atlas_scroll3.png)

*Part 5 of 5*

![Compliance – MITRE ATLAS Detection Coverage Map - part 5](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_compliance_atlas_scroll4.png)

</div>

---


---

<a id="ai_alignment"></a>

### 6. 🔧 Divergence – Divergence Monitor with Easy / Advanced Views


**Description:**
Use Divergence to watch the Divergence monitor in the view that best fits the question. Start in Easy to see, at a glance, which source predicted which process branch, what that branch actually touched, and how far real activity stayed inside the forecast; rewind through recent detector snapshots on the timeline when one moment is not enough. Flip to Advanced to compare declared agent intent against live system telemetry, review behavioral injection and verdict history, confirm via the MCP status badge that external agents can inject intent, and expand the history sections to inspect per-agent behavioral drift, past injections, and verdict outcomes. Both views share the same 'Divergence monitor' headline and the same actions (View session, View process, Mark process safe, Dismiss, Restore). Model-independent vulnerability findings appear in the Security radar; vulnerability findings timeline lives in the History subtab. The security guarantee here comes from EDAMAME's host-side transcript observer, which monitors any agent discovered on disk even with no plugin installed; optional agent packages remain cooperative contributors for off-host coverage and in-agent action channels, and never adjudicate verdicts.


---

<div align="center">

![Divergence – Divergence Monitor with Easy / Advanced Views](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_alignment.png)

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

<a id="ai_alignment_advanced"></a>

### 7. 🔧 Divergence – Advanced View (Declared Intent vs Live Telemetry)


**Description:**
Switch the Divergence subtab to Advanced to compare declared agent intent against live system telemetry on one coordinated page: read the behavioral model snapshot, confirm the latest divergence verdict and its evidence bundle, see which agents contributed intent, and expand the injection and verdict history to inspect past windows and outcomes. Flip back to Easy for the at-a-glance source-centric quadrant map.


---

<div align="center">

![Divergence – Advanced View (Declared Intent vs Live Telemetry)](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_alignment_advanced.png)

*Screenshot of Divergence – Advanced View (Declared Intent vs Live Telemetry)*

</div>

---


---

<a id="ai_mcp_server"></a>

### 8. 🔧 Settings – Provider, Delivery, and MCP Configuration


**Description:**
Use Settings as the single admin surface for portal sign-in, custom LLM providers, per-loop token visibility, engine cadence tuning, outbound team delivery, Portal export, capture-detail privacy, recurrence-aware dismissals, MCP access, and per-agent transcript observer controls. Keep MCP disabled unless external tools need it, and choose the lowest Capture detail tier that still gives you the analysis you need.


---

#### Cloud LLM – EDAMAME Portal AI Service

<div align="center">

![Settings – Provider, Delivery, and MCP Configuration](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_mcp_server.png)

</div>

Use Cloud LLM for managed setup with minimal friction. Verify account limits and monitor usage regularly.

#### Use Your Own LLM – BYOLLM

Use BYOLLM for policy, privacy, or local-inference requirements. Test connectivity before enabling large runs.

#### Refresh Frequency – Engine Cadence Control

Tune engine frequencies to balance responsiveness and resource usage. Use shorter intervals for active investigation, longer intervals for steady-state monitoring.


---

#### Slack Delivery – Team Notifications

<div align="center">

![Settings – Provider, Delivery, and MCP Configuration - part 2](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_mcp_server_scroll1.png)

</div>

Send routine summaries and critical escalations to team channels without turning Slack into a control plane.

#### Telegram Delivery – Interactive Predefined Replies

Use Telegram when you need quick mobile triage with tightly scoped predefined replies.


---

#### Capture Detail – Agent Context Privacy Tiers

<div align="center">

![Settings – Provider, Delivery, and MCP Configuration - part 3](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_mcp_server_scroll2.png)

</div>

Pick the lowest tier that still supports your investigations. Use Metadata for maximum privacy, Redacted for balanced day-to-day monitoring, and Full content only for active forensic deep-dives.

#### Dismissal Rules – Recurrence-Aware Suppressions

Use dismissal rules to silence a recurring, already-reviewed finding without hiding genuinely new ones. Review the audit log before resetting, and prune expired rules to keep the suppression set honest.

#### Transcript Observer – Per-Agent Controls

Keep observers enabled for every installed or observed agent. A paused observer on an agent that already has transcripts raises its unsecured internal threat until you resume it. An installed agent with no transcripts yet is not unsecured -- it is simply not yet observed.


---

#### Server Controls – Start/Stop MCP

<div align="center">

![Settings – Provider, Delivery, and MCP Configuration - part 4](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_mcp_server_scroll3.png)

</div>

Start MCP only when external tools need access. Stop it when idle to reduce exposure.

#### MCP Authentication – Pairing and PSK

Use app-mediated pairing for desktop clients and shared PSK for CLI/headless tools. Revoke or rotate credentials from the paired clients list.

#### Available Tools – MCP Security APIs

Review available tools to define a safe access scope. Prefer read-only observation tools; keep mutating advisor workflows under explicit governance.


---

#### Integration Guide – MCP Pairing and Optional Packages

<div align="center">

![Settings – Provider, Delivery, and MCP Configuration - part 5](https://github.com/edamametechnologies/edamame_security/wiki/images/00_ai_mcp_server_scroll4.png)

</div>

Host-side observation works with no plugin. Use MCP pairing when an external tool needs EDAMAME APIs. Optional marketplace packages remain available for in-agent skills and off-host coverage (especially OpenClaw), but they are not required for monitoring.


---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_security/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

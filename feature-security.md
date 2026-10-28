
Security
========




* [🔐 Security](#-security)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Overview – The Radar: Open Items and Findings by Priority](#1--overview--the-radar-open-items-and-findings-by-priority)
			* [Priority Rings – Spatial Risk Mapping](#priority-rings--spatial-risk-mapping)
			* [Filters – Status and Type Selection](#filters--status-and-type-selection)
		* [2. 🔧 Detections and AI History – Findings and the Assistant's Actions](#2--detections-and-ai-history--findings-and-the-assistants-actions)
			* [AI Actions – Complete Audit Trail](#ai-actions--complete-audit-trail)
			* [Token Usage – Monitor AI Consumption](#token-usage--monitor-ai-consumption)
			* [Detections – Finding Rows](#detections--finding-rows)
			* [Finding Card – Evidence, Verdict and Actions](#finding-card--evidence-verdict-and-actions)
		* [3. 🔧 Detections – Hidden Characters in an Agent Instruction File](#3--detections--hidden-characters-in-an-agent-instruction-file)
		* [4. 🔧 AI History – The Assistant's Actions](#4--ai-history--the-assistants-actions)
		* [5. 🔧 Score – Multi-Dimensional Security Assessment](#5--score--multi-dimensional-security-assessment)
			* [Overall Score – 0 to 5 Stars](#overall-score--0-to-5-stars)
			* [AI Security Axis](#ai-security-axis)
			* [Network Security Score](#network-security-score)
			* [System Integrity Score](#system-integrity-score)
			* [System Services Score](#system-services-score)
			* [Applications Security Score](#applications-security-score)
			* [Credentials Security Score](#credentials-security-score)
	* [📋 Contents](#-contents)

---

![Feature: security](https://img.shields.io/badge/Feature%3A%20security-blue)

# 🔐 Security


> **Overview**
> Use Security as your daily starting point. Protection is off until you turn it on from the capsule under the radar: Connect Portal signs in to the EDAMAME Portal and turns it on, and Turn on protection starts the Assistant, attack pattern detection and intent divergence detection together (on desktop it also starts session capture and file monitoring; turning protection off stops them). Detection runs without a model; a model adds the Assistant and the LLM review of findings. Detections keeps the findings whatever the model connection; AI History keeps the Assistant's actions and is cleared when you disconnect the model, so a reconnection starts fresh. On phones no detector runs: the radar carries the todos and the Assistant.

## ⚙️ Sub-Features


<a id="security_overview"></a>

### 1. 🔧 Overview – The Radar: Open Items and Findings by Priority


**Description:**
Start here. Every open item (threats, policies, breaches, devices, sessions, and the setup of LAN scan, breach and session monitoring) sits on the radar from the inner ring (critical) to the outer ring (low), in the sector of the section it belongs to; while protection is on, the HIGH and CRITICAL findings of both detectors join it. A todo shows the Assistant's verdict only while the Assistant can act (protection on and a model connected); otherwise tap it to open its card and fix it yourself. Work the Next up queue top to bottom, or filter and tap a spot. Protection is off until you turn it on from the capsule: Connect Portal signs in and turns it on, Turn on protection starts it without a model (a phone needs a connected model, since there it runs only the Assistant), and Auto-fix lets the Assistant fix safe issues on its own. If the capsule reads Stalled, detection has not checked for three intervals: open Config > AI or restart EDAMAME.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Overview – The Radar: Open Items and Findings by Priority - List](https://github.com/edamametechnologies/edamame_security/wiki/images/01_security_overview.png) | ![Overview – The Radar: Open Items and Findings by Priority - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/01_security_overview_selected.png) |

*Screenshot of Overview – The Radar: Open Items and Findings by Priority - Multi-pane layout showing list and detail views*

</div>

---

#### Priority Rings – Spatial Risk Mapping

Resolve inner-ring items first to reduce critical risk fastest. Then work outward by decreasing priority.

#### Filters – Status and Type Selection

Use filters to isolate one workload type at a time. This keeps triage focused and avoids missing urgent items.


---

<a id="security_history"></a>

### 2. 🔧 Detections and AI History – Findings and the Assistant's Actions


**Description:**
Use Detections to review what the two detectors found, whatever the model connection: the list never changes when you connect or disconnect a model. Use AI History to follow what the Assistant did and decided. AI History appears only while a model is connected (the EDAMAME Portal or your own); disconnecting the model clears it and a reconnection starts fresh -- the fixes stay applied and can still be undone from their own screens (Threats rollback, the dismissal rules, Network, Identity). Entries are kept 30 days, open attack-pattern findings until dismissed.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Detections and AI History – Findings and the Assistant's Actions - List](https://github.com/edamametechnologies/edamame_security/wiki/images/01_security_history.png) | ![Detections and AI History – Findings and the Assistant's Actions - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/01_security_history_selected.png) |

*Screenshot of Detections and AI History – Findings and the Assistant's Actions - Multi-pane layout showing list and detail views*

</div>

---

#### AI Actions – Complete Audit Trail

Use this section as your audit trail of AI decisions. Filter by status, type, or read state and apply confirm, undo, or mark-as-read actions safely.

#### Token Usage – Monitor AI Consumption

Track token usage to control cost and detect spikes. Tune schedule or provider when consumption drifts.

#### Detections – Finding Rows

Scan the findings of both detectors in one list, whatever the model connection. Use the type and dismissed filters to separate active triage from cleared noise.

#### Finding Card – Evidence, Verdict and Actions

Read the evidence before acting: one card serves every finding and every Assistant action. Kill a process only once the evidence shows it is hostile.


---

<a id="security_hidden_characters"></a>

### 3. 🔧 Detections – Hidden Characters in an Agent Instruction File


**Description:**
An instruction file (rules, CLAUDE.md, AGENTS.md, ...) tells an AI agent how to work. Text hidden in it with invisible Unicode characters passes a human review and still steers the agent. EDAMAME raises such a write as a Critical finding: open it to see which file changed and which process wrote it, then remove the hidden text before the agent reads the file again.


---

<div align="center">

![Detections – Hidden Characters in an Agent Instruction File](https://github.com/edamametechnologies/edamame_security/wiki/images/01_security_hidden_characters.png)

*Screenshot of Detections – Hidden Characters in an Agent Instruction File*

</div>

---


---

<a id="security_ai_history"></a>

### 4. 🔧 AI History – The Assistant's Actions


**Description:**
AI History appears while a model is connected, the EDAMAME Portal or your own. Review the pending actions before you confirm them, follow what was escalated, and retry what failed.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![AI History – The Assistant's Actions - List](https://github.com/edamametechnologies/edamame_security/wiki/images/01_security_ai_history.png) | ![AI History – The Assistant's Actions - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/01_security_ai_history_selected.png) |

*Screenshot of AI History – The Assistant's Actions - Multi-pane layout showing list and detail views*

</div>

---


---

<a id="security_score"></a>

### 5. 🔧 Score – Multi-Dimensional Security Assessment


**Description:**
Use the radar to find the weakest domains quickly. Prioritize remediation on the lowest axes (Threats lists the checks behind each), then recompute to confirm the improvement. On desktop, the AI axis follows the AI agent checks without moving the overall score.


---

<div align="center">

![Score – Multi-Dimensional Security Assessment](https://github.com/edamametechnologies/edamame_security/wiki/images/01_security_score.png)

*Screenshot of Score – Multi-Dimensional Security Assessment*

</div>

---

#### Overall Score – 0 to 5 Stars

Track this overall score weekly to measure durable improvement in posture.

#### AI Security Axis

Use the AI axis to follow how well the agents on this host are governed; fix the failing AI checks from Threats or from Agents > Exposure.

#### Network Security Score

Use this domain score to prioritize firewall, exposure, and segmentation fixes.

#### System Integrity Score

Raise this score by enabling core OS protections and staying current on updates.

#### System Services Score

Lower attack surface by disabling unnecessary privileged and background services.

#### Applications Security Score

Improve this score through patch discipline and removal of risky software.

#### Credentials Security Score

Improve credential resilience with unique passwords, MFA, and breach follow-up.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_security/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

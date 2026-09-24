
Security
========




* [🔐 Security](#-security)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Overview – The Radar: Open Items and Findings by Priority](#1--overview--the-radar-open-items-and-findings-by-priority)
			* [Priority Rings – Spatial Risk Mapping](#priority-rings--spatial-risk-mapping)
			* [Filters – Status and Type Selection](#filters--status-and-type-selection)
		* [2. 🔧 AI History – Assistant Actions and Attack-Pattern Findings](#2--ai-history--assistant-actions-and-attack-pattern-findings)
			* [AI Actions – Complete Audit Trail](#ai-actions--complete-audit-trail)
			* [Token Usage – Monitor AI Consumption](#token-usage--monitor-ai-consumption)
			* [Vulnerability Findings – Unified List Rows](#vulnerability-findings--unified-list-rows)
			* [Finding Detail – Shared AgenticActionDetailsCard](#finding-detail--shared-agenticactiondetailscard)
		* [3. 🔧 Score – Multi-Dimensional Security Assessment](#3--score--multi-dimensional-security-assessment)
			* [Overall Score – 0 to 5 Stars](#overall-score--0-to-5-stars)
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
> Use Security as your daily starting point. Overview is the radar: every open item and every detector finding by priority, with the Assistant’s state on it. Score grades the security domains, and AI History keeps the Assistant’s actions and the attack-pattern findings for review. AI is managed from the overlay behind the radar’s anchored button. On phones the same section is the home; its radar carries the AI chip and the Assistant’s Auto switch but no detection, since phones run no detectors.

## ⚙️ Sub-Features


<a id="security_overview"></a>

### 1. 🔧 Overview – The Radar: Open Items and Findings by Priority


**Description:**
Start here. Every open item (threats, policies, breaches, devices, sessions) and the findings of both detectors sit on the radar from the inner ring (critical) to the outer ring (low), in the sector of the section they belong to, coloured by the Assistant’s state when it reviewed them. Work the Next up queue top to bottom, or filter by status and type and tap a spot to open its card; read the Detection and AI chips to see what runs and connect the EDAMAME Portal from the panel in the corner. Detection is on by default; the Assistant is the only loop that needs a model, and its Auto button sits under the Detection chip.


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

### 2. 🔧 AI History – Assistant Actions and Attack-Pattern Findings


**Description:**
Use AI History as the single review surface for the Assistant’s actions and the attack-pattern findings of both detectors. On a phone, where no detector runs, it holds the Assistant’s actions on open ports and breaches. Triage actions by status, type and read state; review findings by severity and dismissed state; manage the dismissal rules of every domain (findings, sessions) from the same page.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![AI History – Assistant Actions and Attack-Pattern Findings - List](https://github.com/edamametechnologies/edamame_security/wiki/images/01_security_history.png) | ![AI History – Assistant Actions and Attack-Pattern Findings - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/01_security_history_selected.png) |

*Screenshot of AI History – Assistant Actions and Attack-Pattern Findings - Multi-pane layout showing list and detail views*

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

<a id="security_score"></a>

### 3. 🔧 Score – Multi-Dimensional Security Assessment


**Description:**
Use the radar to find weakest security domains quickly. Prioritize remediation on the lowest axes and re-check score improvement.


---

<div align="center">

![Score – Multi-Dimensional Security Assessment](https://github.com/edamametechnologies/edamame_security/wiki/images/01_security_score.png)

*Screenshot of Score – Multi-Dimensional Security Assessment*

</div>

---

#### Overall Score – 0 to 5 Stars

Track this overall score weekly to measure durable improvement in posture.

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

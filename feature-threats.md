
Threats
=======




* [🔐 Threats](#-threats)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Overview - Active Security Issues](#1--overview---active-security-issues)
			* [Threat Details – Technical Information](#threat-details--technical-information)
			* [One-Click Remediation](#one-click-remediation)
			* [Batch Remediation – Fix Multiple Threats](#batch-remediation--fix-multiple-threats)
		* [2. 🔧 Handled – Resolved Threats](#2--handled--resolved-threats)
			* [Rollback – Undo Remediation](#rollback--undo-remediation)
		* [3. 🔧 Compliance – Framework Alignment](#3--compliance--framework-alignment)
			* [Compliance Tags – Framework Filters](#compliance-tags--framework-filters)
			* [AI Governance Tags – OWASP GenAI, MITRE ATLAS, Trust Controls, ISO/IEC 42001](#ai-governance-tags--owasp-genai-mitre-atlas-trust-controls-isoiec-42001)
		* [4. 🔧 Remediations – Action History Timeline](#4--remediations--action-history-timeline)
		* [5. 🔧 Elevation - Privilege Requirements](#5--elevation---privilege-requirements)
			* [Elevation Requirements – Privilege Levels](#elevation-requirements--privilege-levels)
	* [📋 Contents](#-contents)

---

![Feature: threats](https://img.shields.io/badge/Feature%3A%20threats-blue)

# 🔐 Threats


> **Overview**
> Use Threats to remediate hardening gaps on your workstation. Fix critical findings first, confirm compliance impact, use history for rollback and audit traceability, and consult Elevation to see which privileges each check and fix requires.

## ⚙️ Sub-Features


<a id="threats_overview"></a>

### 1. 🔧 Overview - Active Security Issues


**Description:**
Use this view to triage active hardening issues. Open threat details, apply safe one-click fixes, and reassess severity distribution after changes.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Overview - Active Security Issues - List](https://github.com/edamametechnologies/edamame_security/wiki/images/03_threats_overview.png) | ![Overview - Active Security Issues - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/03_threats_overview_selected.png) |

*Screenshot of Overview - Active Security Issues - Multi-pane layout showing list and detail views*

</div>

---

#### Threat Details – Technical Information

Read technical details before remediation to confirm scope, impact, and prerequisites.

#### One-Click Remediation

Use one-click remediation for safe reversible fixes. Validate outcome immediately after execution.

#### Batch Remediation – Fix Multiple Threats

Use batch remediation to fix multiple safe issues quickly. Review planned scope before launch.


---

<a id="threats_inactive"></a>

### 2. 🔧 Handled – Resolved Threats


**Description:**
Use this view to review resolved items and rollback options. Roll back only when business impact requires it, then document compensating controls.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Handled – Resolved Threats - List](https://github.com/edamametechnologies/edamame_security/wiki/images/03_threats_inactive.png) | ![Handled – Resolved Threats - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/03_threats_inactive_selected.png) |

*Screenshot of Handled – Resolved Threats - Multi-pane layout showing list and detail views*

</div>

---

#### Rollback – Undo Remediation

Use rollback only when a fix causes unacceptable business impact, then apply an alternative control.


---

<a id="threats_compliance"></a>

### 3. 🔧 Compliance – Framework Alignment


**Description:**
Use this table to align remediation work with audit priorities. Filter by framework -- classic or AI (OWASP GenAI, MITRE ATLAS, Agentic Trust Controls, ISO/IEC 42001) -- and clear failed controls for your target standards.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Compliance – Framework Alignment - List](https://github.com/edamametechnologies/edamame_security/wiki/images/03_threats_compliance.png) | ![Compliance – Framework Alignment - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/03_threats_compliance_selected.png) |

*Screenshot of Compliance – Framework Alignment - Multi-pane layout showing list and detail views*

</div>

---

#### Compliance Tags – Framework Filters

Filter by framework tags to focus on audit-relevant controls first.

#### AI Governance Tags – OWASP GenAI, MITRE ATLAS, Trust Controls, ISO/IEC 42001

Use the AI framework filters to answer an auditor's question in the framework's own vocabulary: pick OWASP GenAI or MITRE ATLAS to see which AI checks map to it and whether they pass. The deterministic scorecards in Agents > Frameworks remain the place to read a grade per category; this table is the per-check, per-framework view.


---

<a id="threats_history"></a>

### 4. 🔧 Remediations – Action History Timeline


**Description:**
Use remediation history as a security change log: confirm what was fixed, reopen a failed fix from its threat in Overview, and track rollback evidence.


---

<div align="center">

![Remediations – Action History Timeline](https://github.com/edamametechnologies/edamame_security/wiki/images/03_threats_history.png)

*Screenshot of Remediations – Action History Timeline*

</div>

---


---

<a id="threats_elevation"></a>

### 5. 🔧 Elevation - Privilege Requirements


**Description:**
Use Elevation to understand which checks and fixes are unavailable at your current privilege level and grant only the minimum required permissions.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Elevation - Privilege Requirements - List](https://github.com/edamametechnologies/edamame_security/wiki/images/03_threats_elevation.png) | ![Elevation - Privilege Requirements - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/03_threats_elevation_selected.png) |

*Screenshot of Elevation - Privilege Requirements - Multi-pane layout showing list and detail views*

</div>

---

#### Elevation Requirements – Privilege Levels

Use this table to understand unavailable checks/fixes and grant only minimum required privileges.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_security/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

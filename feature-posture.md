
Threats
=======




* [🔐 Threats](#-threats)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Score – Multi-Dimensional Security Assessment](#1--score--multi-dimensional-security-assessment)
		* [2. 🔧 Threats – Active Security Issues](#2--threats--active-security-issues)
		* [3. 🔧 Handled – Resolved Threats](#3--handled--resolved-threats)
		* [4. 🔧 Compliance – Framework Alignment](#4--compliance--framework-alignment)
		* [5. 🔧 Remediations – Action History Timeline](#5--remediations--action-history-timeline)
	* [📋 Contents](#-contents)

---

![Feature: posture](https://img.shields.io/badge/Feature%3A%20posture-blue)

# 🔐 Threats


> **Overview**
> The Threats tab provides comprehensive security assessment with five sub-views. Score displays a radar chart showing your standing across five domains (Credentials, Network, System services, System integrity, Applications) with an overall star rating and 'Show me how to improve!' button. Threats shows an interactive red-toned treemap of active security issues grouped by category - click any threat for remediation details and one-click fix. Handled displays a green treemap of resolved threats with rollback options. Compliance maps each threat to frameworks (CIS Benchmark Level 1, ISO 27001/2, SOC 2, Personal Posture) with pass/fail status - filter by framework to focus on specific requirements. Remediations shows a timeline of all fix/rollback actions with status and timestamps. The 'Automatically manage X threat(s)' button triggers batch remediation.

## ⚙️ Sub-Features


### 1. 🔧 Score – Multi-Dimensional Security Assessment


**Description:**
The Score tab displays a radar/spider chart visualization centered on the screen, with five axes representing security domains: Credentials (top), Network (right), System services (bottom-right), System integrity (bottom-left), and Applications (left). The purple filled area shows your current score in each domain - areas that extend further toward the outer ring indicate stronger security. Concentric circles mark the 25, 50, and 75 percentile levels. Below the chart, your overall star rating is displayed (0-5 stars, with partial stars for fractional scores). A prominent green 'Show me how to improve!' button links directly to the Threats view where you can remediate issues to raise your score.


---

<div align="center">

![Score – Multi-Dimensional Security Assessment](images/02_posture_score.png)

*Screenshot of Score – Multi-Dimensional Security Assessment*

</div>

---

#### 📝 UI Elements & Data


- **Overall Score – 0 to 5 Stars**
  - Your combined security score as a star rating (0-5). Based on weighted averages of all security domains using the EDAMAME threat model. A score of 4+ stars indicates strong security posture; below 3 stars requires attention.

- **Network Security Score**
  - Evaluates firewall configuration, response to ping, open ports exposure, VPN usage, and network-level attack surface. Includes checks for Wi-Fi security and network isolation.

- **System Integrity Score**
  - Assesses OS hardening (SIP, Secure Boot), disk encryption (FileVault, BitLocker), security software status (XProtect, Windows Defender), automatic updates, and critical system configuration. Platform-specific checks for macOS, Windows, and Linux.

- **System Services Score**
  - Analyzes privileged and background services running on your system. Checks for unnecessary services, proper service isolation, and potential security implications of running processes.

- **Applications Security Score**
  - Verifies application patch status, code signing, sandbox restrictions, and browser security settings. Checks for known vulnerable software versions and recommends updates.

- **Credentials Security Score**
  - Evaluates password manager usage, MFA/2FA configuration, credential storage security, and breach exposure status. Integrates with identity breach monitoring to detect compromised credentials.


---

### 2. 🔧 Threats – Active Security Issues


**Description:**
The Threats tab displays an interactive treemap visualization where each rectangle represents an active threat. Rectangles are sized proportionally to threat severity and grouped by category (System integrity, System services, Applications, Credentials, Network). Critical and high-severity threats appear in red/coral, while medium threats show in orange. Each rectangle displays the threat name (e.g., 'Remote login enabled', 'Disk encryption disabled', 'No antivirus enabled'). Small yellow stars indicate new threats. At the bottom, two action buttons appear: 'Go back to my score!' returns to the radar chart, and 'Automatically manage X threat(s)' triggers batch remediation. Click any threat rectangle to open a detail pane on the right showing the threat description, severity badge, remediation command preview, and a 'Push to execute' button to fix the issue with one click.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Threats – Active Security Issues - List](images/02_posture_active.png) | ![Threats – Active Security Issues - Detail](images/02_posture_active_selected.png) |

*Screenshot of Threats – Active Security Issues - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Threat Details – Technical Information**
  - Detailed view of each threat including: technical description, security checks performed, required privileges for detection, compliance framework mappings (CIS, SOC2, ISO27001, PCI-DSS, HIPAA), and platform-specific implementation details.

- **One-Click Remediation**
  - Many threats offer automated remediation—click 'Remediate' to apply the fix automatically. EDAMAME executes platform-specific commands to resolve the issue (e.g., enabling firewall, configuring encryption). All automated fixes can be rolled back.

- **Batch Remediation – Fix Multiple Threats**
  - Automatically remediate all safe, automatable threats at once. EDAMAME identifies which threats can be safely fixed without risking system stability and applies all fixes in sequence.


---

### 3. 🔧 Handled – Resolved Threats


**Description:**
The Handled tab displays a green-tinted treemap of all resolved or inactive threats, with a header message: 'Handled threats and how to roll them back (proceed with caution)'. Rectangles are sized similarly to the Threats view but use green shades to indicate safe/resolved status. Categories are still grouped (System integrity, Applications, Network, Credentials, System services). Threat names like 'Root user enabled', 'Chrome browser not up to date', 'Wake On LAN enabled', and 'Local firewall disabled' show issues that have been addressed. Click any rectangle to view details about when it was resolved and access the rollback option if you need to undo the fix. The 'Go back to my score!' button at the bottom returns you to the Score view.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Handled – Resolved Threats - List](images/02_posture_inactive.png) | ![Handled – Resolved Threats - Detail](images/02_posture_inactive_selected.png) |

*Screenshot of Handled – Resolved Threats - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Rollback – Undo Remediation**
  - Restore the previous state before a remediation was applied. Useful if a security fix impacts productivity or causes compatibility issues. Not all remediations support rollback—the button is only shown when rollback is available.


---

### 4. 🔧 Compliance – Framework Alignment


**Description:**
The Compliance tab displays a table view of all threats mapped to compliance frameworks. At the top, clickable filter buttons let you focus on specific frameworks: 'CIS Benchmark Level 1' (green), 'Personal Posture' (blue), 'ISO 27001/2' (purple), and 'SOC 2' (cyan). The table has three columns: Threat (listing issues like 'EDAMAME helper inactive', 'Remote events enabled', 'Disk encryption disabled'), Tags (showing which frameworks each threat relates to), and Status (green circle for pass, pink circle for fail). Click column headers to sort. This view helps compliance officers quickly identify which security gaps impact specific regulatory requirements and prioritize remediation accordingly.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Compliance – Framework Alignment - List](images/02_posture_compliance.png) | ![Compliance – Framework Alignment - Detail](images/02_posture_compliance_selected.png) |

*Screenshot of Compliance – Framework Alignment - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Compliance Tags – Framework Filters**
  - Filter the threat list by compliance framework tags (CIS, SOC2, ISO27001, PCI-DSS, HIPAA, PRIVACY). See at a glance which controls pass or fail for your specific compliance requirements.


---

### 5. 🔧 Remediations – Action History Timeline


**Description:**
The Remediations tab displays a chronological timeline of all remediation and rollback actions. At the top, filter buttons let you show only 'Remediation' or 'Rollback' actions, plus a search field to find specific threats by name. Each entry shows: a status icon (green checkmark for Passed, orange exclamation for Failed), the threat name, action type badge ('Remediation' in green or 'Rollback' in blue), and timestamp. For successful remediations, a green 'Rollback' button appears on the right to undo the change if needed. Failed remediations show a 'Remediation' button to retry. The list scrolls to show your complete remediation history, making it easy to audit what changes were made and when.


---

<div align="center">

![Remediations – Action History Timeline](images/02_posture_history.png)

*Screenshot of Remediations – Action History Timeline*

</div>

---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

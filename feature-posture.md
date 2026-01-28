
Security Posture & Threats
==========================




* [🔐 Security Posture & Threats](#-security-posture--threats)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Score – Multi-Dimensional Security Assessment](#1--score--multi-dimensional-security-assessment)
		* [2. 🔧 Active – Unresolved Threats](#2--active--unresolved-threats)
		* [3. 🔧 Resolved – Remediation History](#3--resolved--remediation-history)
		* [4. 🔧 Compliance – Framework Alignment](#4--compliance--framework-alignment)
		* [5. 🔧 History – Score & Remediation Timeline](#5--history--score--remediation-timeline)
	* [📋 Contents](#-contents)

---

![Feature: posture](https://img.shields.io/badge/Feature%3A%20posture-blue)

# 🔐 Security Posture & Threats


> **Overview**
> Comprehensive security assessment engine that evaluates your workstation against industry best practices (CIS Benchmarks) and compliance frameworks (SOC 2, ISO 27001, PCI-DSS, HIPAA). Provides real-time threat detection with severity-based prioritization, one-click automated remediation, and complete rollback capability. All 400+ security checks are documented with technical explanations.

## ⚙️ Sub-Features


### 1. 🔧 Score – Multi-Dimensional Security Assessment


**Description:**
Your security score broken down across five critical domains: Network Security (firewall, open ports, traffic), System Integrity (OS hardening, encryption, updates), System Services (privileged processes, background services), Applications (patch status, sandbox restrictions), and Credentials (password strength, MFA, breach exposure). Each domain score contributes to your overall rating based on EDAMAME's threat model weightings.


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

### 2. 🔧 Active – Unresolved Threats


**Description:**
Visual treemap of all currently active threats, color-coded by severity (Critical=red, High=orange, Medium=yellow, Low=blue) and grouped by security domain. Click any threat to see detailed technical information, risk assessment, and remediation options. Newly detected threats are highlighted with a badge.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Active – Unresolved Threats - List](images/02_posture_active.png) | ![Active – Unresolved Threats - Detail](images/02_posture_active_selected.png) |

*Screenshot of Active – Unresolved Threats - Multi-pane layout showing list and detail views*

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

### 3. 🔧 Resolved – Remediation History


**Description:**
Historical list of threats that have been remediated or are no longer active. Each resolved threat shows when it was fixed and provides a rollback option to restore the previous state if the fix caused issues. Safe rollback ensures you can experiment with security settings confidently.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Resolved – Remediation History - List](images/02_posture_inactive.png) | ![Resolved – Remediation History - Detail](images/02_posture_inactive_selected.png) |

*Screenshot of Resolved – Remediation History - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Rollback – Undo Remediation**
  - Restore the previous state before a remediation was applied. Useful if a security fix impacts productivity or causes compatibility issues. Not all remediations support rollback—the button is only shown when rollback is available.


---

### 4. 🔧 Compliance – Framework Alignment


**Description:**
Maps each security check to compliance frameworks: CIS Level 1 Benchmarks, SOC 2 Type II, ISO 27001/27002, PCI-DSS, HIPAA, and privacy requirements. Filter by framework to see only relevant controls. Each check shows pass/fail status with detailed compliance evidence for audits.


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

### 5. 🔧 History – Score & Remediation Timeline


**Description:**
Complete timeline of your security posture evolution. Track when threats appeared and were resolved, view remediation and rollback history, and monitor score changes over time. Searchable by date, threat name, or action type.


---

<div align="center">

![History – Score & Remediation Timeline](images/02_posture_history.png)

*Screenshot of History – Score & Remediation Timeline*

</div>

---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

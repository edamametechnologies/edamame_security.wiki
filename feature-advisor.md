
Security Advisor
================




* [🔐 Security Advisor](#-security-advisor)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Dashboard – Real-Time Security Overview](#1--dashboard--real-time-security-overview)
		* [2. 🔧 Recommendations – Prioritized Action Steps](#2--recommendations--prioritized-action-steps)
	* [📋 Contents](#-contents)

---

![Feature: advisor](https://img.shields.io/badge/Feature%3A%20advisor-blue)

# 🔐 Security Advisor


> **Overview**
> Your personal security advisor that provides a real-time overview of your workstation's security posture. Get prioritized, actionable recommendations to strengthen your system without impacting productivity. The advisor aggregates intelligence from multiple sources—system threats, network anomalies, identity breaches, and policy compliance—into a single, actionable dashboard.

## ⚙️ Sub-Features


### 1. 🔧 Dashboard – Real-Time Security Overview


**Description:**
The central security dashboard displaying your current security score (0-5 stars), active threats requiring attention, compliance status with organizational policies, and prioritized recommendations. All metrics update in real-time as your security posture changes.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Dashboard – Real-Time Security Overview - List](images/01_advisor_main.png) | ![Dashboard – Real-Time Security Overview - Detail](images/01_advisor_main_selected.png) |

*Screenshot of Dashboard – Real-Time Security Overview - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Security Score – Risk Assessment at a Glance**
  - A continuously updated score (0-5 stars) summarizing your overall device security risk. Factors in live threat data, policy compliance, network exposure, and system configuration. The score uses the EDAMAME threat model with category-specific weightings for Network, System Integrity, Services, Applications, and Credentials.

- **Action Items – Tasks Remaining**
  - Shows how many security tasks remain to improve your score. Each todo represents a specific action—remediate a threat, review a network anomaly, address a credential breach, or fix a policy violation. Click any item to see detailed guidance.

- **Active Threats – Issues Requiring Attention**
  - Real-time count of unresolved threats categorized by severity (Critical, High, Medium, Low). Each threat maps to industry frameworks like CIS Benchmarks, SOC 2, and ISO 27001. Click to navigate directly to the threat details.

- **Non-Compliant Policies**
  - Quick list of organizational policies your device currently fails to meet. Policies are defined by your organization via EDAMAME Hub and can include minimum score thresholds, required security checks, and compliance tags.

- **Network Devices – Open Ports Detected**
  - Highlights devices on your local network exposing services that may require hardening. Includes CVE vulnerability lookup for discovered ports and services. Click to view detailed device information.

- **Identity Breaches – Credential Leaks**
  - Displays the number of data breaches affecting your monitored email addresses (via HaveIBeenPwned.com integration). Shows breach severity based on exposed data types—passwords, tokens, personal information.

- **Suspicious Sessions – Network Anomalies**
  - Counts network sessions flagged as suspicious or anomalous by the ML-based Extended Isolation Forest algorithm. Includes sessions matching blacklist rules. Desktop only—requires traffic capture enabled.


---

### 2. 🔧 Recommendations – Prioritized Action Steps


**Description:**
Detailed, prioritized recommendations to improve your security posture. Each recommendation includes a technical explanation of the issue, risk impact assessment, and step-by-step guidance. Many issues offer one-click automated remediation with full rollback capability.


---

<div align="center">

![Recommendations – Prioritized Action Steps](images/01_advisor_advices.png)

*Screenshot of Recommendations – Prioritized Action Steps*

</div>

---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

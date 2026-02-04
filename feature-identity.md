
Identity
========




* [🔐 Identity](#-identity)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Breach Monitoring – Compromised Credentials](#1--breach-monitoring--compromised-credentials)
	* [📋 Contents](#-contents)

---

![Feature: identity](https://img.shields.io/badge/Feature%3A%20identity-blue)

# 🔐 Identity


> **Overview**
> The Identity tab monitors your email addresses for data breaches via HaveIBeenPwned.com. The left panel shows your monitored emails with an '+ Add Email' button and breach counts (e.g., '6 breach(es)' with 'Pwned' badge). The right panel lists detected breaches sorted by date or criticality, with Active/Dismissed filters. Each breach card shows the service name and logo (Canva, Facebook, MyFitnessPal, Adobe, Dropbox), breach date, and colorful badges for exposed data types (Email addresses, Passwords, Names, IP addresses, Geographic locations, Phone numbers). Click any breach to open a detail pane with the full breach narrative, affected account count, data classes, and 'Mark as handled'/'AI report' buttons. An 'Info' button opens additional context. This helps you identify which credentials need immediate rotation.

## ⚙️ Sub-Features


### 1. 🔧 Breach Monitoring – Compromised Credentials


**Description:**
The Identity tab opens with a split-panel layout. On the left, 'Compromised emails?' shows your monitored email addresses with an '+ Add Email' button at the top. Each email displays as a card showing the address, a 'Pwned' badge if compromised, and the breach count (e.g., '6 breach(es)'). A trash icon allows removal. On the right, 'Below are the breaches your email address has been found in' shows breach cards sorted by Date or Criticality with Active/Dismissed filters. Each breach card displays: the service logo and name (Canva, Facebook, MyFitnessPal, Adobe, Dropbox), the breach date, and colored badges for exposed data types (Email addresses in green, Passwords in red, Names in blue, IP addresses in purple, Geographic locations in teal). Click any breach to open a detail pane with the full narrative, total affected accounts, data classes, and 'Mark as handled'/'Close' buttons.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Breach Monitoring – Compromised Credentials - List](images/03_identity_main.png) | ![Breach Monitoring – Compromised Credentials - Detail](images/03_identity_main_selected.png) |

*Screenshot of Breach Monitoring – Compromised Credentials - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Monitored Emails – Watch List**
  - Sortable list of all email addresses under surveillance with breach counters and status badges. Add unlimited professional and personal email addresses. Each email shows total breach count and whether action is needed.

- **Breach List – Detailed Incidents**
  - Expandable cards for each detected breach showing: service name, breach date, disclosure date, number of affected accounts globally, exposed data classes, and severity assessment. Click for full details including breach narrative and remediation checklist.

- **Remediation Guide – AI-Powered Steps**
  - AI-generated remediation steps for each breach: reset passwords on affected service and anywhere you reused it, enable MFA/2FA, revoke active sessions, check for unauthorized access, watch for phishing attempts. Context-aware recommendations based on exposed data types.

- **Dismiss – Mark as Handled**
  - Mark a breach as acknowledged and handled. The breach remains in history but stops contributing to alert counts and security score impact. Undismiss anytime if you need to revisit the breach.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

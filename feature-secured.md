
Trust
=====




* [🔐 Trust](#-trust)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Connect – Domain Connection](#1--connect--domain-connection)
		* [2. 🔧 Certify – Shareable Security Proof](#2--certify--shareable-security-proof)
		* [3. 🔧 Policies – Compliance Status](#3--policies--compliance-status)
	* [📋 Contents](#-contents)

---

![Feature: secured](https://img.shields.io/badge/Feature%3A%20secured-blue)

# 🔐 Trust


> **Overview**
> The Trust tab enables zero-trust enterprise integration with three sub-views. Connect lets you join your organization's EDAMAME domain using your user@domain identity and one-time PIN - once connected, your security posture is continuously reported to enable policy-based access control. Certify generates cryptographically signed compliance reports that third parties (employers, partners, auditors) can verify via EDAMAME Hub without accessing your device. Policies displays your compliance status against organizational policies (e.g., 'github_private_repo_security_policy', 'google_workspace_security_policy'), showing Passed/Failed status and which resource providers (GitHub, GitLab, Google Context Aware Access, Azure Conditional Access) are gated by each policy. When policies fail, access to protected resources is blocked until you remediate the required threats.

## ⚙️ Sub-Features


### 1. 🔧 Connect – Domain Connection


**Description:**
The Connect tab provides enterprise domain connection. When connected, it displays your identity (e.g., 'john@acme.com') in an input field at the top, followed by 'Connected through: [user@domain]' status text and a pink 'Disconnect' button to end the session. Below, informational text explains that 'If configured by the domain administrators, your compliance to their policies will be displayed in this tab shortly after successful connection to the domain.' A link to 'EDAMAME Hub' opens the web dashboard for enterprise management. When disconnected, the view shows input fields for user identity and a one-time PIN to initiate connection. This zero-trust integration lets organizations enforce security policies without full MDM enrollment - your device continuously reports its security posture to gain access to protected resources like GitHub, Google Workspace, or corporate VPNs.


---

<div align="center">

![Connect – Domain Connection](images/05_secured_connect.png)

*Screenshot of Connect – Domain Connection*

</div>

---

#### 📝 UI Elements & Data


- **Connection Status – Live Indicator**
  - Shows whether your device is currently connected to a domain, the authenticated user identity, and the last successful communication with EDAMAME Hub. Connection errors are displayed with troubleshooting guidance.

- **Request PIN – Onboarding**
  - Request a new one-time PIN from your organization's EDAMAME administrator. The PIN is sent to your email and validates your identity when connecting your device to the domain.


---

### 2. 🔧 Certify – Shareable Security Proof


**Description:**
The Certify tab allows you to generate and share cryptographically signed proof of your security posture. At the top, an input field accepts a report signature (with validation text 'Please enter a valid signature of 32 bytes in base64 format'). Below, an email field lets you specify where the compliance report should be sent. The 'Get report from signature' button (disabled until valid signature) triggers report generation. At the bottom, explanatory text states: 'We allow you to certify your security score so that your computer can be recognized as secure. Only your overall score (number of stars), IP addresses, MAC addresses, operating system name and version, the list of threats and their status (active/inactive/unknown) and the history of remediations and rollbacks you performed will be reported.' This enables contractors, remote workers, or partners to prove their security compliance without sharing sensitive data.


---

<div align="center">

![Certify – Shareable Security Proof](images/05_secured_certification.png)

*Screenshot of Certify – Shareable Security Proof*

</div>

---

#### 📝 UI Elements & Data


- **Get Score Signature – Cryptographic Proof**
  - Generate a cryptographically signed hash of your current Security Posture Score. The signature can be verified by third parties via EDAMAME Hub to prove your score at a specific point in time.

- **Request Report – Compliance Evidence**
  - Trigger EDAMAME Hub to generate a detailed compliance report (SOC 2, ISO 27001 format) and send it to a specified email address. Reports include security score, compliance check status, and verification links.


---

### 3. 🔧 Policies – Compliance Status


**Description:**
The Policies tab displays 'Policies status for [domain]' as a header, followed by a list of all organizational policies. Each policy card shows: the policy name (e.g., 'github_private_repo_security_policy', 'gitlab_private_repo_security_policy', 'google_workspace_security_policy', 'office365_security_policy'), a 'Passed' (green checkmark) or 'Failed' (red warning triangle) status indicator, a threat count if applicable (e.g., '1 threat'), and the protected resource provider on the right (GitHub, GitLab, Google Context Aware Access, Azure Conditional Access). Click any policy to see detailed requirements and which specific threats are causing failures. When a policy shows 'Failed', your access to that resource may be blocked until you remediate the required threats. This view gives you immediate visibility into your compliance posture across all enterprise resources.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Policies – Compliance Status - List](images/05_secured_policy.png) | ![Policies – Compliance Status - Detail](images/05_secured_policy_selected.png) |

*Screenshot of Policies – Compliance Status - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Policy List – Requirements Table**
  - Table showing each policy with its name, description, requirements (minimum score, required checks, compliance tags), and current pass/fail status. Click any policy to see detailed compliance evidence and remediation guidance.

- **Resource Providers – Protected Access**
  - Shows which resources each policy protects: GitHub Enterprise, Google Workspace, Azure AD, VPNs (Tailscale, NetBird), firewalls (Fortinet), and custom integrations. Non-compliant policies result in blocked access to these resources.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

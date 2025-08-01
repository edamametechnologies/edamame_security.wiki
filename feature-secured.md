
Zero Trust & Compliance
=======================




* [🔐 Zero Trust & Compliance](#-zero-trust--compliance)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Domain Connection – Decentralised Trust Layer](#1--domain-connection--decentralised-trust-layer)
		* [2. 🔧 Certify – Shareable Security Proof](#2--certify--shareable-security-proof)
		* [3. 🔧 Policies – Compliance Status](#3--policies--compliance-status)
	* [📋 Contents](#-contents)

---

![Feature: secured](https://img.shields.io/badge/Feature%3A%20secured-blue)

# 🔐 Zero Trust & Compliance


> **Overview**
> Zero-trust integration layer that connects your workstation to organizational security policies and compliance frameworks. Enables secure access to corporate resources while maintaining user autonomy. Generates signed compliance reports for ISO27001, SOC2, and other frameworks to prove your device meets security requirements.

## ⚙️ Sub-Features


### 1. 🔧 Domain Connection – Decentralised Trust Layer


**Description:**
Displays connection state, authenticated user and live policy‑compliance indicators.


---

<div align="center">

![Domain Connection – Decentralised Trust Layer](images/05_secured_main.png)

*Screenshot of Domain Connection – Decentralised Trust Layer*

</div>

---

#### 📝 UI Elements & Data


- **Connection Status**
  - Shows whether the device is bound to a domain and the current user identity.

- **User@Domain Input**
  - Field to specify the account that should be linked to a domain as defined in EDAMAME backend.

- **PIN Code Input**
  - Enter the one‑time PIN supplied by EDAMAME backend to confirm your identity.

- **Connect**
  - Initiates continuous reporting of the security score of the device to the EDAMAME backend.

- **Disconnect**
  - Stop the device from reporting its security score to the EDAMAME backend.

- **Request PIN**
  - Sends a request to EDAMAME backend for a new onboarding PIN.

- **Last Network Activity**
  - Timestamp of last network activity.

- **Backend Errors**
  - Displays any server‑side issues preventing connection.


---

### 2. 🔧 Certify – Shareable Security Proof


**Description:**
Generate a signed, tamper‑proof report of your current Security Score for third‑party validation.


---

<div align="center">

![Certify – Shareable Security Proof](images/05_secured_certification.png)

*Screenshot of Certify – Shareable Security Proof*

</div>

---

#### 📝 UI Elements & Data


- **Email Address**
  - Destination address to receive the certification report or verification link.

- **Get Score Signature**
  - One‑click action to request a cryptographically signed hash of your current Security Posture Score.

- **Request Report**
  - Trigger the EDAMAME backend to generate a report of compliance evidence and send it to the specified address.

- **Last Report**
  - Timestamp and status (SUCCESS / FAILED) of the most recent certification request.


---

### 3. 🔧 Policies – Compliance Status


**Description:**
Live summary of every domain policy with pass/fail badge and remediation hints.


---

<div align="center">

![Policies – Compliance Status](images/05_secured_policy.png)

*Screenshot of Policies – Compliance Status*

</div>

---

#### 📝 UI Elements & Data


- **Policy List**
  - Table of organisation‑defined security policies applicable to this device.

- **Compliance Status**
  - Pass (green), Fail (red) or Warning (orange) badge for each policy.

- **Policy Requirements**
  - Human‑readable description of the technical or administrative requirement.

- **Non‑Compliance Reasons**
  - Explains why a policy failed, with links to relevant posture checks.

- **Minimum Score**
  - Displays required Security Posture Score threshold (e.g. ≥ 3.5 ★).

- **Security Checks**
  - Sub‑controls indicating individual pass/fail states.

- **Required Tags**
  - Labels such as ISO, SOC2, CIS, etc. that must be satisfied for the policy.

- **Policy Provider**
  - Resource (GitHub, Google Workspace, Azure AD, etc.) for which the policy is enforced.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

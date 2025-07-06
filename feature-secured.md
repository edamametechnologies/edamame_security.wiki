
Trust
=====

Contents
========

* [Trust](#trust)
	* [Domain Connection – Decentralised Trust Layer](#domain-connection--decentralised-trust-layer)
	* [Certify – Shareable Security Proof](#certify--shareable-security-proof)
	* [Policies – Compliance Status](#policies--compliance-status)

# Trust


Zero‑trust domain connection with policy enforcement and shareable security certification.
## Domain Connection – Decentralised Trust Layer


Displays connection state, authenticated user and live policy‑compliance indicators.
![Domain Connection – Decentralised Trust Layer](images/05_secured_main.png)
### UI Elements & Data

**Connection Status** – Shows whether the device is bound to a domain and the current user identity.

**User@Domain Input** – Field to specify the account that should be linked to the domain.

**PIN Code Input** – Enter the one‑time PIN supplied by your administrator.

**Connect** – Initiates secure onboarding to the trust domain.

**Disconnect** – Removes the device from the domain trust layer.

**Request PIN** – Sends a request to admins for a new onboarding PIN.

**Success Indicators** – Green tick once the trust handshake and policy fetch succeed.

**Last Network Activity** – Timestamp of last secure channel heartbeat.

**Backend Errors** – Displays any server‑side issues preventing connection.

## Certify – Shareable Security Proof


Generate a signed, tamper‑proof report of your current Security Score for third‑party validation.
![Certify – Shareable Security Proof](images/05_secured_certification.png)
### UI Elements & Data

**Email Address** – Destination address to receive the certification report or verification link.

**Get Score Signature** – One‑click action to request a cryptographically signed hash of your current Security Posture Score.

**Signature Field** – Read‑only box where the generated signature string appears (or can be pasted for verification).

**Request Report** – Creates a PDF/JSON report of compliance evidence and emails it to the specified address.

**Process Overview** – Explains how signatures are generated, verified and stored on the decentralised trust ledger.

**Last Report** – Timestamp and status (SUCCESS / FAILED) of the most recent certification request.

**Signature Display** – Base64‑encoded signature string with copy‑to‑clipboard icon.

## Policies – Compliance Status


Live summary of every domain policy with pass/fail badge and remediation hints.
![Policies – Compliance Status](images/05_secured_policy.png)
### UI Elements & Data

**Policy List** – Table of organisation‑defined security policies applicable to this device.

**Compliance Status** – Pass (green), Fail (red) or Warning (orange) badge for each policy.

**Policy Requirements** – Human‑readable description of the technical or administrative requirement.

**Non‑Compliance Reasons** – Explains why a policy failed, with links to relevant posture checks.

**Minimum Score** – Displays required Security Posture Score threshold (e.g. ≥ 3.5 ★).

**Security Checks** – Sub‑controls (disk encryption, UAC, MFA) indicating individual pass/fail states.

**Required Tags** – Labels such as ISO, SOC2, HIPAA that must be satisfied for the policy.

**Policy Provider** – Resource owner (GitHub, Google Workspace, Azure AD) enforcing the rule.

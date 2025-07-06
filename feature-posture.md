
Threats & Posture
=================

Contents
========

* [Threats & Posture](#threats--posture)
	* [Security Score – Real‑Time Risk Assessment](#security-score--realtime-risk-assessment)
	* [Active Threats – Unresolved Issues](#active-threats--unresolved-issues)
	* [Resolved Issues – Rollback Available](#resolved-issues--rollback-available)
	* [Compliance Auditing – Standards Alignment](#compliance-auditing--standards-alignment)
	* [Security History – Score & Remediation Timeline](#security-history--score--remediation-timeline)

# Threats & Posture


Comprehensive, AI‑scored assessment of your device across network, system and credential domains.
## Security Score – Real‑Time Risk Assessment


Radar‑style view of category scores (Network, System Integrity, Services, Applications, Credentials) feeding the overall posture score.
![Security Score – Real‑Time Risk Assessment](images/02_posture_main.png)
### UI Elements & Data

**Overall Security Score** – 0‑100 score combining all categories with weightings from the Edamame threat model.

**Star Rating** – Five‑star visual equivalent of the numeric posture score.

**Network Security Score** – Risk score related to open ports, unusual traffic and device exposure.

**System Integrity Score** – Evaluates OS hardening, encryption, UAC/Defender status and critical configuration.

**System Services Score** – Looks at privileged/background services and their security footprint.

**Applications Security Score** – Checks app patch status, CVEs and sandbox restrictions.

**Credentials Security Score** – Assesses password strength, MFA usage and breach exposure.

**Score Computation Progress** – Real‑time indicator while the scoring engine re‑analyses telemetry.

**Threat Model Version** – Signature, date and engine version used for this assessment.

**Last Score Update** – UTC timestamp of the most recent score calculation.

## Active Threats – Unresolved Issues


Colour‑coded treemap of outstanding threats, ordered by severity and domain.
![Active Threats – Unresolved Issues](images/06_posture_threats.png)
### UI Elements & Data

**Threat List** – Live enumeration of critical, high, medium and low threats.

**Threat Severity Levels** – Critical, Very‑High, High, Medium, Low – each with colour coding.

**Threat Categories** – Network, System Integrity, Services, Applications, Credentials.

**View Remediation** – Opens detailed, step‑by‑step guidance to fix the threat.

**Auto‑Remediate** – Runs a safe, scripted fix where possible.

**Technical Details** – Exploit path, required privileges and verification checks.

**Newly Active Badge** – Highlights threats that surfaced since the last scan.

## Resolved Issues – Rollback Available


Historical list of fixed threats; provides safe rollback where applicable.
![Resolved Issues – Rollback Available](images/06_posture_inactive.png)
### UI Elements & Data

**Inactive Threats List** – Threats that have been remediated or are no longer relevant.

**Rollback** – Restores the previous state before a remediation was applied.

**Resolution Date** – Timestamp of when the threat was marked as resolved.

**Just Resolved Badge** – Highlights threats resolved since the last check.

**Auto‑Rollback** – Automatically reverts multiple remediations if needed.

## Compliance Auditing – Standards Alignment


Maps each security check to frameworks such as CIS L1, ISO 27001/2 or SOC 2, marking pass/fail state.
![Compliance Auditing – Standards Alignment](images/06_posture_compliance.png)
### UI Elements & Data

**Compliance Scores** – Numeric scores per framework, e.g. 85 % CIS, 92 % ISO.

**Compliance Frameworks** – CIS Benchmark, ISO 27001, SOC 2, Personal Posture, Internal Service, etc.

**Tag Prefixes** – Metadata tags (e.g. ISO, SOC2) used for filtering threat lists.

**Threat Compliance Status** – Indicates whether each threat passes (green) or fails (red) a framework.

**Compliance Percentage** – Overall compliance percentage across all evaluated frameworks.

## Security History – Score & Remediation Timeline


Trend view of your score evolution, threats handled and automatic fixes over time.
![Security History – Score & Remediation Timeline](images/06_posture_history.png)
### UI Elements & Data

**Score History Chart** – Line graph of posture score over days/weeks.

**Remediation Log** – Chronological list of fixes applied (manual or auto).

**Rollback Log** – Records of each rollback operation and reason.

**Threat Timeline** – Interactive timeline of threats appearing/resolving.

**Timeline Search** – Filter history by date, threat, or action type.

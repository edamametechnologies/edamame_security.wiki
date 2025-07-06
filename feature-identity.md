
Identity
========

Contents
========

* [Identity](#identity)
	* [Credential Leak Monitoring](#credential-leak-monitoring)

# Identity


Credential‑leak monitoring that tracks breaches across all your developer and personal accounts.
## Credential Leak Monitoring


Continuously checks multiple e‑mail addresses against breach feeds and dark‑web dumps.
![Credential Leak Monitoring](images/03_identity_main.png)
### UI Elements & Data

**Email Address Input** – Field for adding an email address to be monitored for credential leaks.

**Monitored Email Addresses** – Sortable list of every address under surveillance with breach counters and status badges.

**Total Breach Count** – Numeric badge showing how many distinct breach incidents affect all monitored emails.

**Data Breaches List** – Scrollable table of detected breaches with columns for service, breach date and criticality.

**Breach Details Panel** – Expandable card revealing attack narrative, data exposed, and remediation checklist.

**Breach Criticality Level** – Colour badge (red = high, orange = medium, yellow = low) based on data sensitivity and password reuse risk.

**Compromised Data Classes** – Chip list of leaked fields: passwords, tokens, addresses, payment data, etc.

**Breach Date** – Shows both occurrence and public‑disclosure dates when available.

**Affected Accounts** – Number of user records compromised in the breach (rounded if dataset is massive).

**Dismiss Breach** – Marks the incident as acknowledged and hides its alert badge until new evidence appears.

**Breach Remediation Guide** – AI‑generated steps: reset passwords, enable MFA, revoke sessions, watch for phishing.

**Auto‑Detected Emails** – Addresses harvested from OS profiles, browser accounts or Git configs that the user hasn’t added manually.

**Add Email** – Opens a modal to input and subscribe a new address for breach monitoring.

**Remove Email** – Deletes an address from monitoring and clears associated breach alerts.

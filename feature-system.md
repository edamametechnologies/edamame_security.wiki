
System
======




* [🔐 System](#-system)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Sunburst – Live Network Visualization](#1--sunburst--live-network-visualization)
			* [Start/Stop Capture](#startstop-capture)
			* [ML Anomaly Detection – Extended Isolation Forest](#ml-anomaly-detection--extended-isolation-forest)
			* [Whitelist Profiles – Expected Traffic](#whitelist-profiles--expected-traffic)
		* [2. 🔧 Sessions – Connection Details Table](#2--sessions--connection-details-table)
			* [Session Details – Deep Inspection](#session-details--deep-inspection)
			* [Dismiss – Mark Session as Safe](#dismiss--mark-session-as-safe)
		* [3. 🔧 Processes – Per-Application Traffic](#3--processes--per-application-traffic)
		* [4. 🔧 Anomaly history – Flagged Sessions](#4--anomaly-history--flagged-sessions)
		* [5. 🔧 File Events – File Integrity Monitoring](#5--file-events--file-integrity-monitoring)
	* [📋 Contents](#-contents)

---

![Feature: system](https://img.shields.io/badge/Feature%3A%20system-blue)

# 🔐 System


> **Overview**
> Use System for real-time network visibility, file-event review, and anomaly investigation on desktop. Start capture during analysis windows, inspect suspicious sessions deeply, and review sensitive file changes before dismissing activity as benign.

## ⚙️ Sub-Features


<a id="system_sunburst"></a>

### 1. 🔧 Sunburst – Live Network Visualization


**Description:**
Use Sunburst for live macro traffic awareness. Start capture, filter by protocol/status, and drill into suspicious clusters.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Sunburst – Live Network Visualization - List](https://github.com/edamametechnologies/edamame_security/wiki/images/06_system_sunburst.png) | ![Sunburst – Live Network Visualization - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/06_system_sunburst_selected.png) |

*Screenshot of Sunburst – Live Network Visualization - Multi-pane layout showing list and detail views*

</div>

---

#### Start/Stop Capture

Start/stop capture intentionally during investigation windows and confirm prerequisites first.

#### ML Anomaly Detection – Extended Isolation Forest

Treat anomaly scores as triage signals, then validate context before taking action.

#### Whitelist Profiles – Expected Traffic

Use whitelist profiles to encode expected traffic and reduce false positives safely.


---

<a id="system_sessions"></a>

### 2. 🔧 Sessions – Connection Details Table


**Description:**
Use Sessions for forensic-level review of individual connections. Inspect details deeply before deciding to dismiss or escalate.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Sessions – Connection Details Table - List](https://github.com/edamametechnologies/edamame_security/wiki/images/06_system_sessions.png) | ![Sessions – Connection Details Table - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/06_system_sessions_selected.png) |

*Screenshot of Sessions – Connection Details Table - Multi-pane layout showing list and detail views*

</div>

---

#### Session Details – Deep Inspection

Use deep session details to confirm who connected, to what, and why before decisions.

#### Dismiss – Mark Session as Safe

Dismiss only sessions positively verified as legitimate, and prefer narrow dismissal scope.


---

<a id="system_processes"></a>

### 3. 🔧 Processes – Per-Application Traffic


**Description:**
Use this view to baseline network behavior by application. Investigate processes with unusual volume or unexpected destinations.


---

<div align="center">

![Processes – Per-Application Traffic](https://github.com/edamametechnologies/edamame_security/wiki/images/06_system_processes.png)

*Screenshot of Processes – Per-Application Traffic*

</div>

---


---

<a id="system_history"></a>

### 4. 🔧 Anomaly history – Flagged Sessions


**Description:**
Use anomaly history as your investigation queue. Work recent abnormal events first and dismiss only with supporting evidence.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Anomaly history – Flagged Sessions - List](https://github.com/edamametechnologies/edamame_security/wiki/images/06_system_history.png) | ![Anomaly history – Flagged Sessions - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/06_system_history_selected.png) |

*Screenshot of Anomaly history – Flagged Sessions - Multi-pane layout showing list and detail views*

</div>

---


---

<a id="system_file_events"></a>

### 5. 🔧 File Events – File Integrity Monitoring


**Description:**
Use File Events to detect unauthorized file modifications, credential harvesting, and supply chain tampering. Filter for sensitive events to focus on security-critical changes.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![File Events – File Integrity Monitoring - List](https://github.com/edamametechnologies/edamame_security/wiki/images/06_system_file_events.png) | ![File Events – File Integrity Monitoring - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/06_system_file_events_selected.png) |

*Screenshot of File Events – File Integrity Monitoring - Multi-pane layout showing list and detail views*

</div>

---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_security/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

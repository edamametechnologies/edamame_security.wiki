
Traffic
=======




* [🔐 Traffic](#-traffic)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Sunburst – Live Traffic Visualization](#1--sunburst--live-traffic-visualization)
		* [2. 🔧 Sessions – Connection Details Table](#2--sessions--connection-details-table)
		* [3. 🔧 Processes – Per-Application Traffic](#3--processes--per-application-traffic)
		* [4. 🔧 Anomaly history – Flagged Sessions](#4--anomaly-history--flagged-sessions)
		* [5. 🔧 File Events – File Integrity Monitoring](#5--file-events--file-integrity-monitoring)
	* [📋 Contents](#-contents)

---

![Feature: capture](https://img.shields.io/badge/Feature%3A%20capture-blue)

# 🔐 Traffic


> **Overview**
> Use Traffic for real-time network visibility and anomaly investigation on desktop. Start capture during analysis windows, inspect suspicious sessions deeply, and dismiss only validated benign activity.

## ⚙️ Sub-Features


### 1. 🔧 Sunburst – Live Traffic Visualization


**Description:**
Use Sunburst for live macro traffic awareness. Start capture, filter by protocol/status, and drill into suspicious clusters.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Sunburst – Live Traffic Visualization - List](https://github.com/edamametechnologies/edamame_security/wiki/images/06_capture_sunburst.png) | ![Sunburst – Live Traffic Visualization - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/06_capture_sunburst_selected.png) |

*Screenshot of Sunburst – Live Traffic Visualization - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Start/Stop Capture**
  - Start/stop capture intentionally during investigation windows and confirm prerequisites first.

- **ML Anomaly Detection – Extended Isolation Forest**
  - Treat anomaly scores as triage signals, then validate context before taking action.

- **Whitelist Profiles – Expected Traffic**
  - Use whitelist profiles to encode expected traffic and reduce false positives safely.


---

### 2. 🔧 Sessions – Connection Details Table


**Description:**
Use Sessions for forensic-level review of individual connections. Inspect details deeply before deciding to dismiss or escalate.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Sessions – Connection Details Table - List](https://github.com/edamametechnologies/edamame_security/wiki/images/06_capture_sessions.png) | ![Sessions – Connection Details Table - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/06_capture_sessions_selected.png) |

*Screenshot of Sessions – Connection Details Table - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Session Details – Deep Inspection**
  - Use deep session details to confirm who connected, to what, and why before decisions.

- **Dismiss – Mark Session as Safe**
  - Dismiss only sessions positively verified as legitimate, and prefer narrow dismissal scope.


---

### 3. 🔧 Processes – Per-Application Traffic


**Description:**
Use this view to baseline network behavior by application. Investigate processes with unusual volume or unexpected destinations.


---

<div align="center">

![Processes – Per-Application Traffic](https://github.com/edamametechnologies/edamame_security/wiki/images/06_capture_processes.png)

*Screenshot of Processes – Per-Application Traffic*

</div>

---


---

### 4. 🔧 Anomaly history – Flagged Sessions


**Description:**
Use anomaly history as your investigation queue. Work recent abnormal events first and dismiss only with supporting evidence.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Anomaly history – Flagged Sessions - List](https://github.com/edamametechnologies/edamame_security/wiki/images/06_capture_history.png) | ![Anomaly history – Flagged Sessions - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/06_capture_history_selected.png) |

*Screenshot of Anomaly history – Flagged Sessions - Multi-pane layout showing list and detail views*

</div>

---


---

### 5. 🔧 File Events – File Integrity Monitoring


**Description:**
Use File Events to detect unauthorized file modifications, credential harvesting, and supply chain tampering. Filter for sensitive events to focus on security-critical changes.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![File Events – File Integrity Monitoring - List](https://github.com/edamametechnologies/edamame_security/wiki/images/06_capture_file_events.png) | ![File Events – File Integrity Monitoring - Detail](https://github.com/edamametechnologies/edamame_security/wiki/images/06_capture_file_events_selected.png) |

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

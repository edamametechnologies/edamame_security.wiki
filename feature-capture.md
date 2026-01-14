
Network Traffic Analysis
========================




* [🔐 Network Traffic Analysis](#-network-traffic-analysis)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Sunburst – Live Traffic Visualization](#1--sunburst--live-traffic-visualization)
		* [2. 🔧 Sessions – Connection Details Table](#2--sessions--connection-details-table)
		* [3. 🔧 Processes – Per‑App Network Activity](#3--processes--perapp-network-activity)
		* [4. 🔧 History – Session & Anomaly Timeline](#4--history--session--anomaly-timeline)
	* [📋 Contents](#-contents)

---

![Feature: capture](https://img.shields.io/badge/Feature%3A%20capture-blue)

# 🔐 Network Traffic Analysis


> **Overview**
> Real‑time packet capture with ML anomaly detection and process‑level insight. Desktop only feature requiring helper daemon for elevated privileges.

## ⚙️ Sub-Features


### 1. 🔧 Sunburst – Live Traffic Visualization


**Description:**
Animated sunburst diagram showing real-time network connections organized by domain, protocol, and geography. Visual representation of traffic patterns and anomalies.


---

<div align="center">

![Sunburst – Live Traffic Visualization](images/06_capture_sunburst.png)

*Screenshot of Sunburst – Live Traffic Visualization*

</div>

---

#### 📝 UI Elements & Data


- **Start / Stop Capture**
  - Toggles the packet‑capture engine and live visualisation.

- **Capture Status**
  - Indicator showing RUNNING or PAUSED with timestamp.

- **Whitelist Name**
  - Profile against which captured traffic will be compared.

- **ML Anomaly Detection**
  - Extended Isolation Forest AI flagging suspicious sessions in real time.

- **Session Filters**
  - Toggle UDP/TCP, inbound/outbound, Normal/Suspicious/Abnormal criticality levels.

- **Traffic Stats**
  - Totals for inbound, outbound and session count.


---

### 2. 🔧 Sessions – Connection Details Table


**Description:**
Sortable table view of all network sessions with detailed connection information including source/destination, protocol, bytes transferred, and security assessment.


---

<div align="center">

![Sessions – Connection Details Table](images/06_capture_sessions.png)

*Screenshot of Sessions – Connection Details Table*

</div>

---

#### 📝 UI Elements & Data


- **Network Sessions List**
  - Sortable table of every active or recently captured session.

- **Session Details Card**
  - Detailed card exposing DNS, TLS, ASN, geolocation, and process information for a selected session.

- **Session Criticality**
  - Colour badge: green normal, orange suspicious, red abnormal.

- **Dismiss Session**
  - Add dismiss rule by session, port, or process to filter from future alerts.


---

### 3. 🔧 Processes – Per‑App Network Activity


**Description:**
Hierarchical view showing network activity grouped by process. See which applications are generating traffic, their connection counts, and bandwidth usage.


---

<div align="center">

![Processes – Per‑App Network Activity](images/07_capture_processes.png)

*Screenshot of Processes – Per‑App Network Activity*

</div>

---

#### 📝 UI Elements & Data


- **Process Tree**
  - Expandable tree of processes with their child sessions.

- **Process Name**
  - Human‑readable application or binary name.

- **Bandwidth Usage**
  - Total inbound/outbound bytes for each process.

- **Connection Count**
  - How many sessions the process opened during capture.


---

### 4. 🔧 History – Session & Anomaly Timeline


**Description:**
Chronological timeline of all captured sessions and detected anomalies. Review historical network activity and security events.


---

<div align="center">

![History – Session & Anomaly Timeline](images/06_capture_history.png)

*Screenshot of History – Session & Anomaly Timeline*

</div>

---

#### 📝 UI Elements & Data


- **Session Timeline**
  - Scrollable timeline of historical sessions with drill‑down to session details.

- **Anomaly Log**
  - Log of every suspicious/abnormal detection with timestamp and disposition.

- **History Search & Filter**
  - Find specific sessions by domain, ASN, process name, or criticality.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

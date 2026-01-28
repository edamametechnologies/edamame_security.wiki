
Network Traffic Analysis
========================




* [🔐 Network Traffic Analysis](#-network-traffic-analysis)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Sunburst – Live Traffic Visualization](#1--sunburst--live-traffic-visualization)
		* [2. 🔧 Sessions – Connection Details Table](#2--sessions--connection-details-table)
		* [3. 🔧 Processes – Per-Application Traffic](#3--processes--per-application-traffic)
		* [4. 🔧 History – Session Timeline](#4--history--session-timeline)
	* [📋 Contents](#-contents)

---

![Feature: capture](https://img.shields.io/badge/Feature%3A%20capture-blue)

# 🔐 Network Traffic Analysis


> **Overview**
> Real-time packet capture inspired by Wireshark with ML-based anomaly detection (Extended Isolation Forest) and process-level attribution. Desktop-only feature requiring EDAMAME Helper for elevated privileges. Visualize network connections in real-time, identify suspicious traffic patterns, and enforce whitelist/blacklist policies for CI/CD security gates.

## ⚙️ Sub-Features


### 1. 🔧 Sunburst – Live Traffic Visualization


**Description:**
Animated sunburst diagram showing real-time network connections organized by domain, protocol, and destination. Visual representation of traffic patterns with color-coding for normal (green), suspicious (orange), and anomalous (red) connections. Filter by protocol (TCP/UDP) and direction (inbound/outbound).


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Sunburst – Live Traffic Visualization - List](images/06_capture_sunburst.png) | ![Sunburst – Live Traffic Visualization - Detail](images/06_capture_sunburst_selected.png) |

*Screenshot of Sunburst – Live Traffic Visualization - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Start/Stop Capture**
  - Toggle packet capture on/off. Requires EDAMAME Helper daemon for elevated privileges (automatic on macOS/Linux, optional on Windows). On Windows, also requires Npcap installation for traffic capture capability.

- **ML Anomaly Detection – Extended Isolation Forest**
  - Machine learning-based anomaly detection using Extended Isolation Forest algorithm. Analyzes 12 dimensions: process hash, duration, bytes, packets, interarrival timing, traffic ratio, packet size, regularity, rate, missed bytes, segments, and destination port. Flags suspicious (99.5th percentile) and anomalous (99.75th percentile) sessions.

- **Whitelist Profiles – Expected Traffic**
  - Configure whitelist profiles defining expected network traffic. Sessions not matching whitelist rules are flagged as exceptions. Use built-in profiles or create custom whitelists for CI/CD security gates. Whitelist conformance can be checked programmatically via EDAMAME Posture CLI.


---

### 2. 🔧 Sessions – Connection Details Table


**Description:**
Sortable table view of all network sessions with detailed connection information: source/destination IP and port, protocol (TCP/UDP), bytes transferred, ASN/organization, DNS domain, TLS info, and criticality assessment. Click any session for full details including process attribution.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Sessions – Connection Details Table - List](images/06_capture_sessions.png) | ![Sessions – Connection Details Table - Detail](images/06_capture_sessions_selected.png) |

*Screenshot of Sessions – Connection Details Table - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Session Details – Deep Inspection**
  - Detailed card showing full session information: DNS lookup results, TLS certificate details, ASN organization and country, geolocation, and process attribution (PID, process name, path, command line). Available on Linux via eBPF or netstat fallback.

- **Dismiss – Mark Session as Safe**
  - Mark a flagged session as safe. Choose to dismiss by specific session, by port, or by process to create persistent dismissal rules. Dismissed sessions stop contributing to alerts. Undismiss anytime to restore monitoring.


---

### 3. 🔧 Processes – Per-Application Traffic


**Description:**
Hierarchical view of network activity grouped by process. See which applications are generating traffic, their connection counts, and bandwidth usage. Expand each process to see its individual network sessions. Great for identifying unexpected network activity from specific applications.


---

<div align="center">

![Processes – Per-Application Traffic](images/06_capture_processes.png)

*Screenshot of Processes – Per-Application Traffic*

</div>

---


---

### 4. 🔧 History – Session Timeline


**Description:**
Chronological timeline of all captured sessions and detected anomalies. Review historical network activity, search by domain/ASN/process/criticality, and investigate security events. Sessions are retained based on activity and connection retention timeouts.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![History – Session Timeline - List](images/06_capture_history.png) | ![History – Session Timeline - Detail](images/06_capture_history_selected.png) |

*Screenshot of History – Session Timeline - Multi-pane layout showing list and detail views*

</div>

---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

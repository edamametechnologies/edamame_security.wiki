
Config
======




* [🔐 Config](#-config)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Info – App & System Status](#1--info--app--system-status)
		* [2. 🔧 Notifications – Settings & History](#2--notifications--settings--history)
		* [3. 🔧 Traffic – Network Statistics (Desktop)](#3--traffic--network-statistics-desktop)
		* [4. 🔧 Debug – Real-Time Logs](#4--debug--real-time-logs)
	* [📋 Contents](#-contents)

---

![Feature: config](https://img.shields.io/badge/Feature%3A%20config-blue)

# 🔐 Config


> **Overview**
> The Config tab provides system information and settings with four sub-views. Info displays Device ID, IP addresses (IPv4/IPv6), version, threat model date, and an elevation requirements table showing which privileges each threat needs for detection, remediation, and rollback. Notifications lets you toggle alerts per category (Score, Traffic, Network, Advisor, Policy, AI, Identity) and shows a scrollable notification history with timestamps and deep-links. Traffic (desktop-only) shows packet capture statistics, ML analyzer status with training metrics, detection thresholds, and session analysis counts. Debug provides a real-time log viewer with INFO/ERROR/WARN filters, search, and copy functionality for troubleshooting. The elevation table helps you understand which features require the EDAMAME Helper daemon.

## ⚙️ Sub-Features


### 1. 🔧 Info – App & System Status


**Description:**
The Info tab displays comprehensive system information. At the top, a description of EDAMAME Security's purpose, followed by: Device ID (unique identifier), IP addresses (IPv4 and IPv6), Version (e.g., '1.0.1 (Standalone)'), and Threat model version with date. Below, an explanation of the 5 elevation levels on macOS (user, global preferences, admin, system, full disk access). The main content is an elevation requirements table with columns: Threat (name of each security check), Capture (privilege needed to detect - 'user' or 'globalpreferences'), Remediation (privilege to fix - 'user', 'system', 'fulldisk'), Rollback (privilege to undo - 'user', 'system', 'fulldisk'), and Status (green/pink circle showing if currently achievable). This table helps you understand which threats require the EDAMAME Helper daemon or elevated permissions to remediate.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Info – App & System Status - List](images/07_config_info.png) | ![Info – App & System Status - Detail](images/07_config_info_selected.png) |

*Screenshot of Info – App & System Status - Multi-pane layout showing list and detail views*

</div>

---

#### 📝 UI Elements & Data


- **Elevation Requirements – Privilege Levels**
  - Sortable table showing each threat with its implementation, remediation, and rollback elevation requirements (user, admin, system). Color-coded by current privilege availability—shows which threats can be detected and remediated with your current permissions.

- **Agent State – Helper & Permissions**
  - Shows EDAMAME Helper daemon status (running/stopped/version), admin privileges availability, full disk access status (macOS), and global preferences elevation. Guides you through enabling required permissions for full functionality.


---

### 2. 🔧 Notifications – Settings & History


**Description:**
The Notifications tab is divided into two sections. 'Notification Settings' at the top shows a grid of toggle switches for each notification category: Score (security score changes), Traffic (anomalous sessions), Network (new LAN devices), General (rate limits), Advisor (todo updates), Policy (compliance changes), AI (agentic actions), and Identity (breach alerts). Toggle any switch to enable/disable notifications for that category - green means enabled. Below, 'Notification History' shows a scrollable timeline with a pink 'Clear' button to delete all entries. Each notification entry displays: a category icon (home for Advisor, star for Score, shield for Policy), the notification title and description (e.g., 'Security Advisor - 33 security issues detected +22 issues', 'Policy Status - Compliant with 3/4 policies', 'Security Score - Your score increased to 3.0'), and timestamp. Click any notification to navigate directly to its related content.


---

<div align="center">

![Notifications – Settings & History](images/07_config_notifications.png)

*Screenshot of Notifications – Settings & History*

</div>

---

#### 📝 UI Elements & Data


- **Category Toggles – Per-Type Control**
  - Toggle notifications on/off for each category: Score (security score changes), Session (anomalous/blacklisted traffic), LAN Scan (new devices), Advisor (todo updates), Policy (compliance changes), General (rate limits), Agentic (AI actions), Identity (credential breaches).

- **Notification History – Persistent Log**
  - Scrollable history of all past notifications with timestamps and category icons. Click any notification to navigate directly to its related content (threat, session, device, breach, action). Persisted across app restarts.


---

### 3. 🔧 Traffic – Network Statistics (Desktop)


**Description:**
The Traffic tab (desktop-only) displays detailed packet capture and ML analyzer statistics in a two-column layout. Left column 'Packet Statistics' shows Current Interval metrics (Total Processed, TCP, UDP, IPv4, IPv6, New Sessions, Updated Sessions) and Cumulative Totals with the same breakdowns showing lifetime counts (e.g., 14,504,160 total processed). A 'Last Update' timestamp appears at the bottom. Right column 'Analyzer Status' shows operational badges: 'Running' (green), 'Complete' (yellow), 'Trained' (green checkmark). 'Detection Thresholds' displays Suspicious Threshold (0.85), Abnormal Threshold (0.89), and percentile settings. 'Model Statistics' shows Buffer Usage (e.g., 472/800), Unique Samples, Feature Count (12 dimensions), and Downsample Factor. 'Score Distribution' displays min/mean/max values with P50/P90/P95/P99 percentiles. 'Session Analysis' summarizes Total Sessions with Normal (green) and Anomalous (red) counts.


---

<div align="center">

![Traffic – Network Statistics (Desktop)](images/07_config_traffic.png)

*Screenshot of Traffic – Network Statistics (Desktop)*

</div>

---


---

### 4. 🔧 Debug – Real-Time Logs


**Description:**
The Debug tab provides a real-time log viewer for troubleshooting. At the top, a header shows the core version string (e.g., 'Core version is 1.0.1, built on 2026-01-28 with branch main on macOS 26.2 by flyonnet, memory usage: 0.0 MB'). Below, three filter buttons toggle log levels: 'INFO' (green), 'ERROR' (red), 'WARN' (yellow). A search field lets you filter log messages by text. The main area shows scrolling log output in a dark terminal-style view - though often empty during normal operation. A copy button (clipboard icon) on the right copies selected log content. This view is essential for diagnosing connection issues, API errors, or unexpected behavior when working with EDAMAME support. Log messages appear in real-time as the core engine processes security checks, network captures, and AI operations.


---

<div align="center">

![Debug – Real-Time Logs](images/07_config_debug.png)

*Screenshot of Debug – Real-Time Logs*

</div>

---

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

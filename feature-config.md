
Configuration & Settings
========================




* [🔐 Configuration & Settings](#-configuration--settings)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Info – App & System Status](#1--info--app--system-status)
		* [2. 🔧 Notifications – Settings & History](#2--notifications--settings--history)
		* [3. 🔧 Traffic – Network Statistics (Desktop)](#3--traffic--network-statistics-desktop)
		* [4. 🔧 Debug – Real-Time Logs](#4--debug--real-time-logs)
	* [📋 Contents](#-contents)

---

![Feature: config](https://img.shields.io/badge/Feature%3A%20config-blue)

# 🔐 Configuration & Settings


> **Overview**
> Centralized app configuration hub providing access to version info, notification settings with persistent history and deep linking, network traffic statistics (desktop only), and debug logging. Customize notification preferences per category and view complete notification history.

## ⚙️ Sub-Features


### 1. 🔧 Info – App & System Status


**Description:**
Displays app version, build info, device ID, IP addresses (IPv4/IPv6), threat model version, and elevation status. Shows detailed threat elevation requirements table indicating which threats require admin privileges, full disk access, or helper daemon for detection and remediation. On desktop, clicking a threat in the elevation table opens a detail pane showing remediation options.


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
Configure notification preferences per category (Score, Session, LAN Scan, Advisor, Policy, General, Agentic, Identity) and view persistent notification history with timestamps. Click any historical notification to deep-link to its related content. Clear history button to remove all entries.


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
Embedded network traffic statistics showing packet counts (captured, dropped, processed), ML analyzer training status and health, session statistics (active, historical, anomalous), and capture pipeline metrics. Desktop platforms only (macOS, Windows, Linux).


---

<div align="center">

![Traffic – Network Statistics (Desktop)](images/07_config_traffic.png)

*Screenshot of Traffic – Network Statistics (Desktop)*

</div>

---


---

### 4. 🔧 Debug – Real-Time Logs


**Description:**
Real-time debug log viewer with color-coded log levels (Error, Warn, Info, Debug, Trace). Multi-line text selection support for copying log output. Shows core engine logs, API calls, and system events for troubleshooting. Useful for diagnosing issues and reporting bugs.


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

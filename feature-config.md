
Config
======




* [🔐 Config](#-config)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Info – App & System Status](#1--info--app--system-status)
		* [2. 🔧 Notifications – Settings & History](#2--notifications--settings--history)
		* [3. 🔧 Traffic – Network Statistics (Desktop Only)](#3--traffic--network-statistics-desktop-only)
		* [4. 🔧 Debug – Real-Time Logs](#4--debug--real-time-logs)
	* [📋 Contents](#-contents)

---

![Feature: config](https://img.shields.io/badge/Feature%3A%20config-blue)

# 🔐 Config


> **Overview**
> Centralized app configuration and system information hub. Provides access to version info, notification settings with persistent history, network traffic statistics (desktop only), and debug logging.

## ⚙️ Sub-Features


### 1. 🔧 Info – App & System Status


**Description:**
Displays app version, build info, device ID, IP addresses, threat model version, and elevation status. Shows detailed threat elevation requirements table.


---

<div align="center">

![Info – App & System Status](images/07_config_info.png)

*Screenshot of Info – App & System Status*

</div>

---

#### 📝 UI Elements & Data


- **Device Information**
  - Device ID, IPv4/IPv6 addresses, app version, and store/standalone status.

- **Agent State**
  - Shows helper enabled status, admin privileges, full disk access, and global preferences elevation.

- **Threat Elevation Table**
  - Sortable table showing each threat with its implementation, remediation, and rollback elevation requirements. Color-coded by current privilege availability.


---

### 2. 🔧 Notifications – Settings & History


**Description:**
Configure notification preferences per category and view persistent notification history with deep linking support.


---

<div align="center">

![Notifications – Settings & History](images/07_config_notifications.png)

*Screenshot of Notifications – Settings & History*

</div>

---

#### 📝 UI Elements & Data


- **Notification Settings Grid**
  - Toggle notifications on/off for each category: Score, Session, LAN Scan, Advisor, Policy, General, Agentic, and Identity.

- **Notification History**
  - Persistent, scrollable history of all past notifications with timestamps. Click any notification to deep-link to its related content.

- **Clear History**
  - Button to clear all notification history entries.


---

### 3. 🔧 Traffic – Network Statistics (Desktop Only)


**Description:**
Embedded network traffic statistics viewer showing packet counts, analyzer status, session statistics, and anomaly detection metrics. Only available on desktop platforms (macOS, Windows, Linux).


---

<div align="center">

![Traffic – Network Statistics (Desktop Only)](images/07_config_traffic.png)

*Screenshot of Traffic – Network Statistics (Desktop Only)*

</div>

---

#### 📝 UI Elements & Data


- **Packet Statistics**
  - Total packets captured, dropped, and processed counts.

- **Analyzer Status**
  - ML anomaly detector training status, sample counts, and model health.

- **Session Statistics**
  - Active sessions, historical sessions, and anomaly counts.


---

### 4. 🔧 Debug – Real-Time Logs


**Description:**
Real-time debug log viewer with multi-line text selection support. Shows core engine logs, API calls, and system events for troubleshooting.


---

<div align="center">

![Debug – Real-Time Logs](images/07_config_debug.png)

*Screenshot of Debug – Real-Time Logs*

</div>

---

#### 📝 UI Elements & Data


- **Log Viewer**
  - Scrollable log output with auto-scroll and multi-line text selection.

- **Log Levels**
  - Color-coded log levels: Error, Warn, Info, Debug, Trace.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

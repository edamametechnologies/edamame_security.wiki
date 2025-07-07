
Network Security & Discovery
============================




* [🔐 Network Security & Discovery](#-network-security--discovery)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Network Radar – AI Insight](#1--network-radar--ai-insight)
		* [2. 🔧 Devices Table – Detailed Inventory](#2--devices-table--detailed-inventory)
		* [3. 🔧 Device Detail – Port & Vulnerability Analysis](#3--device-detail--port--vulnerability-analysis)
		* [4. 🔧 Known Networks & Scan Profiles](#4--known-networks--scan-profiles)
		* [5. 🔧 Device Management](#5--device-management)
	* [📋 Contents](#-contents)

---

![Feature: lan](https://img.shields.io/badge/Feature%3A%20lan-blue)

# 🔐 Network Security & Discovery


> **Overview**
> Advanced network scanning and device discovery tool that identifies all devices on your development network. Uses NMAP-inspired scanning techniques with AI-powered risk analysis to detect vulnerable IoT devices, open ports, and potential security misconfigurations that could compromise your development environment.

## ⚙️ Sub-Features


### 1. 🔧 Network Radar – AI Insight


**Description:**
Interactive network visualization that displays all discovered devices on your local network using radar-style presentation. Each device is positioned based on network topology and color-coded by security risk level. Provides real-time scanning capabilities to detect new devices, open ports, and potential security vulnerabilities that could impact your development environment.


---

<div align="center">

![Network Radar – AI Insight](images/04_lan_main.png)

*Screenshot of Network Radar – AI Insight*

</div>

---

#### 📝 UI Elements & Data


- **Radar Visual**
  - Circular map showing device proximity and risk level.

- **Device Positioning**
  - Relative distance from centre conveys estimated exposure surface.

- **Device Status Indicators**
  - Shapes / colours denote phones, PCs, cameras, IoT, etc.

- **Criticality Colour Coding**
  - Red = high risk, orange = medium, green = low.

- **Network Interface Info**
  - Gateway, BSSID and last‑scan timestamp displayed above the radar.

- **Network Scan**
  - Manual trigger to run a new discovery scan.

- **Auto‑Scan Toggle**
  - Enable continuous background scanning at defined intervals.

- **Scan Progress Indicator**
  - Shows percentage and animated beam while scanning.

- **Device Counter**
  - Totals by type: computers, phones, cameras, IoT, new/reactivated.


---

### 2. 🔧 Devices Table – Detailed Inventory


**Description:**
Sortable spreadsheet‑style view of every device discovered on the local network with rich security metadata.


---

<div align="center">

![Devices Table – Detailed Inventory](images/04_lan_table.png)

*Screenshot of Devices Table – Detailed Inventory*

</div>

---

#### 📝 UI Elements & Data


- **Device Table**
  - Main grid listing one row per device; supports column re‑order and CSV export.

- **IP Address Column**
  - Shows both IPv4 and IPv6 addresses where available.

- **MAC Address Column**
  - Hardware identifier used for vendor lookup and uniqueness.

- **Device Type**
  - Icon + text (computer, phone, camera, IoT, NAS, printer…).

- **Vendor / Brand**
  - Resolved via MAC OUI or mDNS banners (e.g. Apple Inc.).

- **Open Ports**
  - Comma‑separated list (22, 80, 443) or count if > 10.

- **Risk Badge**
  - Red / orange / green pill reflecting device risk score.

- **Last Seen**
  - Timestamp of most recent successful ping / ARP / banner.

- **Action Buttons**
  - Quick actions: open detailed view, mark trusted, dismiss alert.


---

### 3. 🔧 Device Detail – Port & Vulnerability Analysis


**Description:**
Deep‑dive panel for a selected device, exposing every open service, banner, known CVEs and recommended fixes.


---

<div align="center">

![Device Detail – Port & Vulnerability Analysis](images/04_lan_detailed.png)

*Screenshot of Device Detail – Port & Vulnerability Analysis*

</div>

---

#### 📝 UI Elements & Data


- **Details Header**
  - Shows hostname, IP, MAC, vendor, OS fingerprint and risk score.

- **Open Ports List**
  - Table of ports with state (open/filtered), protocol and banner hash.

- **Service Detection**
  - Identified service name and version (e.g. nginx 1.24).

- **Vulnerability List**
  - Matching CVEs with CVSS score and exploit‑in‑the‑wild flag.

- **Banner Preview**
  - Raw service banners for forensic verification.

- **Dismiss Port**
  - Suppress alerts for a benign but necessary open port.

- **Remediation Guide**
  - Firewall rules, firmware update links and hardening tips.

- **mDNS / SSDP Services**
  - Lists discoverable names and TXT records broadcast by the device.

- **OS Fingerprint**
  - Passive TTL and TCP‑option analysis to guess OS family / version.


---

### 4. 🔧 Known Networks & Scan Profiles


**Description:**
Manage trusted SSIDs, corporate VLANs and custom scan schedules for each network environment.


---

<div align="center">

![Known Networks & Scan Profiles](images/04_lan_networks.png)

*Screenshot of Known Networks & Scan Profiles*

</div>

---

#### 📝 UI Elements & Data


- **Known Networks**
  - Table of Wi‑Fi / wired networks the device has joined, with date first seen.

- **Network Profiles**
  - Per‑network settings: auto‑scan interval, alert level, trusted/untrusted.

- **Wi‑Fi SSID**
  - Human‑readable name broadcast by the access point.

- **Network Type**
  - Home, Work, Public, Corporate VPN, etc.

- **Forget Network**
  - Removes profile and deletes any associated scan history.

- **Network Settings**
  - Opens OS network prefs or advanced profile editor.

- **Scan History**
  - Timeline of past discovery scans run on this network.


---

### 5. 🔧 Device Management


**Description:**
Rename devices, assign trust levels, dismiss false alerts or remove obsolete entries.


---

<div align="center">

![Device Management](images/04_lan_devices.png)

*Screenshot of Device Management*

</div>

---

#### 📝 UI Elements & Data


- **Device List**
  - Management‑focused list with editable name and trust status columns.

- **Custom Names**
  - Friendly alias stored locally and synced to dashboard.

- **Trust Level**
  - Trusted, Guest, Untrusted – drives alert thresholds.

- **Dismiss Device**
  - Suppresses alerts for a specific device until next full scan.

- **Delete Device**
  - Removes the device from inventory (history retained).

- **Device Category**
  - Assigns category for filtering (IoT, Printer, Server…).

- **Sharing Status**
  - Indicates if the device is guest‑shared or corporate‑managed.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

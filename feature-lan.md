
Network Discovery & Security
============================




* [🔐 Network Discovery & Security](#-network-discovery--security)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Radar – Interactive Device Map](#1--radar--interactive-device-map)
		* [2. 🔧 Table – Sortable Device List](#2--table--sortable-device-list)
		* [3. 🔧 Detailed – Comprehensive Device Cards](#3--detailed--comprehensive-device-cards)
		* [4. 🔧 Networks – Connection History](#4--networks--connection-history)
		* [5. 🔧 Events – Device Activity Timeline](#5--events--device-activity-timeline)
		* [6. 🔧 Discovery Features – How Scanning Works](#6--discovery-features--how-scanning-works)
	* [📋 Contents](#-contents)

---

![Feature: lan](https://img.shields.io/badge/Feature%3A%20lan-blue)

# 🔐 Network Discovery & Security


> **Overview**
> Advanced network scanning inspired by Nmap that identifies all devices on your network. Uses multiple discovery techniques (ICMP, ARP, mDNS, TCP/UDP port scanning) with AI-powered risk analysis to detect vulnerable devices, open services, and potential security misconfigurations. Community sharing enables device metadata exchange between EDAMAME users on the same network.

## ⚙️ Sub-Features


### 1. 🔧 Radar – Interactive Device Map


**Description:**
Real-time radar visualization showing all discovered devices positioned by network proximity. Devices are color-coded by risk level (High=red, Medium=orange, Low=green) and sized by number of open ports. Filter by device type (computers, routers, cameras, IoT, etc.) to focus on specific categories.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Radar – Interactive Device Map - List](images/04_lan_radar.png) | ![Radar – Interactive Device Map - Detail](images/04_lan_radar_selected.png) |

*Screenshot of Radar – Interactive Device Map - Multi-pane layout showing list and detail views*

</div>

---


---

### 2. 🔧 Table – Sortable Device List


**Description:**
Sortable table view with columns for IP address, hostname, MAC address (with vendor lookup), device type, open ports count, and risk level. Text search filters across all fields. Click any row to see detailed device information.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Table – Sortable Device List - List](images/04_lan_table.png) | ![Table – Sortable Device List - Detail](images/04_lan_table_selected.png) |

*Screenshot of Table – Sortable Device List - Multi-pane layout showing list and detail views*

</div>

---


---

### 3. 🔧 Detailed – Comprehensive Device Cards


**Description:**
Expanded card view showing comprehensive information for each device: all open ports with service identification, CVE vulnerabilities for discovered services, manufacturer details from OUI database, mDNS advertised services, historical first-seen/last-seen timestamps, and AI-generated security analysis. Dismiss safe ports to reduce noise.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Detailed – Comprehensive Device Cards - List](images/04_lan_detailed.png) | ![Detailed – Comprehensive Device Cards - Detail](images/04_lan_detailed_selected.png) |

*Screenshot of Detailed – Comprehensive Device Cards - Multi-pane layout showing list and detail views*

</div>

---


---

### 4. 🔧 Networks – Connection History


**Description:**
Historical timeline of all networks you've connected to, with device counts, scan history, and security assessments for each. Track which networks you've visited and what was discovered there. Useful for comparing security between home, office, and public networks.


---

<div align="center">

![Networks – Connection History](images/04_lan_networks.png)

*Screenshot of Networks – Connection History*

</div>

---


---

### 5. 🔧 Events – Device Activity Timeline


**Description:**
Historical timeline of all device events across all networks. Track when devices first appeared, when they were last seen, and any changes over time. Delete individual device records from history. Customize device names for easier identification.


---

<div align="center">

| List View | Detail View |
|:---:|:---:|
| ![Events – Device Activity Timeline - List](images/04_lan_events.png) | ![Events – Device Activity Timeline - Detail](images/04_lan_events_selected.png) |

*Screenshot of Events – Device Activity Timeline - Multi-pane layout showing list and detail views*

</div>

---


---

### 6. 🔧 Discovery Features – How Scanning Works


**Description:**
EDAMAME uses multiple discovery techniques: ICMP ping and broadcast ping for host discovery, ARP/NDP for MAC address resolution, TCP/UDP port scanning for service detection, mDNS for smart device discovery, and HTTP banner analysis for version detection. Scans are rate-limited and safe for production networks.

#### 📝 UI Elements & Data


- **Community Sharing – P2P Device Metadata**
  - Share device information securely with other EDAMAME users on your network via encrypted P2P mesh (libp2p). Desktop devices with admin privileges help mobile devices discover MAC addresses and additional network details they can't obtain directly. All shared data is signed and verified.

- **CVE Analysis – Vulnerability Detection**
  - Automatically checks discovered services against MITRE CVE database. Identifies known vulnerabilities for open ports and service versions. Provides severity ratings and remediation guidance for each CVE.

- **Device Profiling – Automatic Classification**
  - Automatically identifies device types (computer, router, printer, camera, IoT, smart TV, etc.) using network ports, service signatures, manufacturer OUI database, and behavior patterns. Customizable device names for easier identification.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*


Network Security & Discovery
============================




* [🔐 Network Security & Discovery](#-network-security--discovery)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Radar – Interactive Device Visualization](#1--radar--interactive-device-visualization)
		* [2. 🔧 Table – Device List View](#2--table--device-list-view)
		* [3. 🔧 Detailed – Expanded Device Cards](#3--detailed--expanded-device-cards)
		* [4. 🔧 Networks – Network History Timeline](#4--networks--network-history-timeline)
		* [5. 🔧 Devices – Device History Timeline](#5--devices--device-history-timeline)
		* [6. 🔧 Network Discovery Features](#6--network-discovery-features)
	* [📋 Contents](#-contents)

---

![Feature: lan](https://img.shields.io/badge/Feature%3A%20lan-blue)

# 🔐 Network Security & Discovery


> **Overview**
> Advanced network scanning and device discovery tool that identifies all devices on your network. Uses NMAP-inspired scanning techniques with AI-powered risk analysis to detect vulnerable devices, open ports, and potential security misconfigurations that could compromise your environment.

## ⚙️ Sub-Features


### 1. 🔧 Radar – Interactive Device Visualization


**Description:**
Real-time radar visualization showing all discovered devices on your network. Devices are positioned and color-coded by risk level, device type, and activity status. Interactive filtering allows focusing on specific device categories.


---

<div align="center">

![Radar – Interactive Device Visualization](images/04_lan_radar.png)

*Screenshot of Radar – Interactive Device Visualization*

</div>

---


---

### 2. 🔧 Table – Device List View


**Description:**
Sortable table view of all network devices with columns for IP address, hostname, MAC address, device type, open ports, and risk level. Supports text search and filtering.


---

<div align="center">

![Table – Device List View](images/04_lan_table.png)

*Screenshot of Table – Device List View*

</div>

---


---

### 3. 🔧 Detailed – Expanded Device Cards


**Description:**
Detailed card view showing comprehensive information for each device including all open ports, services, vulnerabilities, manufacturer details, and historical activity. Supports same filtering as radar view.


---

<div align="center">

![Detailed – Expanded Device Cards](images/04_lan_detailed.png)

*Screenshot of Detailed – Expanded Device Cards*

</div>

---


---

### 4. 🔧 Networks – Network History Timeline


**Description:**
Historical timeline of all networks you've connected to, with device counts, scan history, and security assessments for each network.


---

<div align="center">

![Networks – Network History Timeline](images/04_lan_networks.png)

*Screenshot of Networks – Network History Timeline*

</div>

---


---

### 5. 🔧 Devices – Device History Timeline


**Description:**
Historical timeline of all devices ever seen across networks. Track when devices appeared, disappeared, or changed. Delete individual device records from history.


---

<div align="center">

![Devices – Device History Timeline](images/04_lan_devices.png)

*Screenshot of Devices – Device History Timeline*

</div>

---


---

### 6. 🔧 Network Discovery Features


**Description:**
Core network discovery capabilities available across all LAN subtabs.

#### 📝 UI Elements & Data


- **Community Device Sharing**
  - Share device information securely with other EDAMAME users on your network via P2P mesh. Desktop devices with admin privileges help mobile devices discover MAC addresses and additional network details.

- **Smart Service Discovery**
  - Automatically discovers all network services and smart devices using mDNS. Identifies printers, smart TVs, IoT devices without manual configuration.

- **Service Detection & Analysis**
  - Scans network devices to identify running services, versions, and potential security implications.

- **Vulnerability Assessment**
  - Automatically checks discovered services against known CVEs and provides real-time vulnerability alerts.

- **Intelligent Device Recognition**
  - Automatically identifies device types using network ports, service signatures, manufacturer OUI, and behavior patterns.

- **Security Risk Scoring**
  - Assigns High/Medium/Low risk levels to each device based on vulnerability exposure and service configuration.

## 📋 Contents



---

## 🏠 Navigation

- [← Back to Feature Overview](Home)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_security/wiki)

---
*This page was automatically generated from feature definitions.*

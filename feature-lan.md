
Network
=======

Contents
========

* [Network](#network)
	* [Network Radar – AI Insight](#network-radar--ai-insight)
	* [Devices Table – Detailed Inventory](#devices-table--detailed-inventory)
	* [Device Detail – Port & Vulnerability Analysis](#device-detail--port--vulnerability-analysis)
	* [Known Networks & Scan Profiles](#known-networks--scan-profiles)
	* [Device Management](#device-management)

# Network


AI‑powered local‑network discovery that pinpoints risky devices and misconfigurations.
## Network Radar – AI Insight


Interactive radar plotting every detected device with colour‑coded criticality and real‑time scan beam.
![Network Radar – AI Insight](images/04_lan_main.png)
### UI Elements & Data

**Radar Visual** – Circular map showing device proximity and risk level.

**Device Positioning** – Relative distance from centre conveys estimated exposure surface.

**Device Status Indicators** – Shapes / colours denote phones, PCs, cameras, IoT, etc.

**Criticality Colour Coding** – Red = high risk, orange = medium, green = low.

**Network Interface Info** – Gateway, BSSID and last‑scan timestamp displayed above the radar.

**Network Scan** – Manual trigger to run a new discovery scan.

**Auto‑Scan Toggle** – Enable continuous background scanning at defined intervals.

**Scan Progress Indicator** – Shows percentage and animated beam while scanning.

**Device Counter** – Totals by type: computers, phones, cameras, IoT, new/reactivated.

## Devices Table – Detailed Inventory


Sortable spreadsheet‑style view of every device discovered on the local network with rich security metadata.
![Devices Table – Detailed Inventory](images/04_lan_table.png)
### UI Elements & Data

**Device Table** – Main grid listing one row per device; supports column re‑order and CSV export.

**IP Address Column** – Shows both IPv4 and IPv6 addresses where available.

**MAC Address Column** – Hardware identifier used for vendor lookup and uniqueness.

**Device Type** – Icon + text (computer, phone, camera, IoT, NAS, printer…).

**Vendor / Brand** – Resolved via MAC OUI or mDNS banners (e.g. Apple Inc.).

**Open Ports** – Comma‑separated list (22, 80, 443) or count if > 10.

**Risk Badge** – Red / orange / green pill reflecting device risk score.

**Last Seen** – Timestamp of most recent successful ping / ARP / banner.

**Action Buttons** – Quick actions: open detailed view, mark trusted, dismiss alert.

## Device Detail – Port & Vulnerability Analysis


Deep‑dive panel for a selected device, exposing every open service, banner, known CVEs and recommended fixes.
![Device Detail – Port & Vulnerability Analysis](images/04_lan_detailed.png)
### UI Elements & Data

**Details Header** – Shows hostname, IP, MAC, vendor, OS fingerprint and risk score.

**Open Ports List** – Table of ports with state (open/filtered), protocol and banner hash.

**Service Detection** – Identified service name and version (e.g. nginx 1.24).

**Vulnerability List** – Matching CVEs with CVSS score and exploit‑in‑the‑wild flag.

**Banner Preview** – Raw service banners for forensic verification.

**Dismiss Port** – Suppress alerts for a benign but necessary open port.

**Remediation Guide** – Firewall rules, firmware update links and hardening tips.

**mDNS / SSDP Services** – Lists discoverable names and TXT records broadcast by the device.

**OS Fingerprint** – Passive TTL and TCP‑option analysis to guess OS family / version.

## Known Networks & Scan Profiles


Manage trusted SSIDs, corporate VLANs and custom scan schedules for each network environment.
![Known Networks & Scan Profiles](images/04_lan_networks.png)
### UI Elements & Data

**Known Networks** – Table of Wi‑Fi / wired networks the device has joined, with date first seen.

**Network Profiles** – Per‑network settings: auto‑scan interval, alert level, trusted/untrusted.

**Wi‑Fi SSID** – Human‑readable name broadcast by the access point.

**Network Type** – Home, Work, Public, Corporate VPN, etc.

**Forget Network** – Removes profile and deletes any associated scan history.

**Network Settings** – Opens OS network prefs or advanced profile editor.

**Scan History** – Timeline of past discovery scans run on this network.

## Device Management


Rename devices, assign trust levels, dismiss false alerts or remove obsolete entries.
![Device Management](images/04_lan_devices.png)
### UI Elements & Data

**Device List** – Management‑focused list with editable name and trust status columns.

**Custom Names** – Friendly alias stored locally and synced to dashboard.

**Trust Level** – Trusted, Guest, Untrusted – drives alert thresholds.

**Dismiss Device** – Suppresses alerts for a specific device until next full scan.

**Delete Device** – Removes the device from inventory (history retained).

**Device Category** – Assigns category for filtering (IoT, Printer, Server…).

**Sharing Status** – Indicates if the device is guest‑shared or corporate‑managed.

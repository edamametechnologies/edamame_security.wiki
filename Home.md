
EDAMAME Security - Feature Documentation
========================================

---

<div align="center">

# 🔐 EDAMAME Security
## Feature Documentation

![EDAMAME](https://img.shields.io/badge/EDAMAME-Security-blue?style=for-the-badge)
![Features](https://img.shields.io/badge/Features-8-green?style=for-the-badge)

</div>

---

## 📖 Overview

> This wiki documents every major feature of EDAMAME Security with detailed screenshots,
> comprehensive descriptions, and a complete breakdown of UI elements and functionality.

## 🚀 Quick Navigation

1. [Security Advisor](feature-advisor)
2. [AI](feature-agentic)
3. [Threats](feature-posture)
4. [Identity](feature-identity)
5. [Network](feature-lan)
6. [Trust](feature-secured)
7. [Traffic](feature-capture)
8. [Config](feature-config)

---

## 📋 Feature Details

### Security Advisor

**Description:** The Advisor is your central security command center. At the top, a banner displays your Security Score as stars alongside a summary like 'Critical: 34 security issues need attention'. Five colorful category cards (Policies, Threats, Network, Identity breaches, Traffic) show todo counts with distinctive icons. The Recommendations section below lists all actionable items with priority badges (High/Medium/Low) and type filters. Filter by priority to tackle the most critical issues first, or by type to focus on specific categories. Clicking any recommendation opens a detail pane with full context and action buttons. The Advisor aggregates threats from system security, network anomalies, identity breaches, policy violations, and suspicious traffic into a single actionable dashboard.

**Action:** [📖 View Details](feature-advisor)

---

### AI

**Description:** The AI tab provides LLM-powered security automation with two subtabs. Agent shows 'Settings and Status' with 'Do it for me'/'Recommend' buttons, Cloud LLM OAuth connection (or 'Use your own LLM' dropdown for Claude/OpenAI/Ollama), and 'Auto run' toggle for scheduled processing. The Action History section displays all AI decisions with color-coded status badges (Resolved/Pending confirmation/Escalated/Failed/Obsolete), filterable by type (Threats, Policies, Network, Traffic, Identity breaches). Click any action to see reasoning, token usage, and Undo/Confirm buttons. MCP Server (desktop-only) shows server status, port configuration (default 3000), 'Listen on all interfaces' toggle, PSK generation for authentication, and 'Enable MCP Server' button. This enables Claude Desktop or custom AI tools to control EDAMAME via the Model Context Protocol.

**Action:** [📖 View Details](feature-agentic)

---

### Threats

**Description:** The Threats tab provides comprehensive security assessment with five sub-views. Score displays a radar chart showing your standing across five domains (Credentials, Network, System services, System integrity, Applications) with an overall star rating and 'Show me how to improve!' button. Threats shows an interactive red-toned treemap of active security issues grouped by category - click any threat for remediation details and one-click fix. Handled displays a green treemap of resolved threats with rollback options. Compliance maps each threat to frameworks (CIS Benchmark Level 1, ISO 27001/2, SOC 2, Personal Posture) with pass/fail status - filter by framework to focus on specific requirements. Remediations shows a timeline of all fix/rollback actions with status and timestamps. The 'Automatically manage X threat(s)' button triggers batch remediation.

**Action:** [📖 View Details](feature-posture)

---

### Identity

**Description:** The Identity tab monitors your email addresses for data breaches via HaveIBeenPwned.com. The left panel shows your monitored emails with an '+ Add Email' button and breach counts (e.g., '6 breach(es)' with 'Pwned' badge). The right panel lists detected breaches sorted by date or criticality, with Active/Dismissed filters. Each breach card shows the service name and logo (Canva, Facebook, MyFitnessPal, Adobe, Dropbox), breach date, and colorful badges for exposed data types (Email addresses, Passwords, Names, IP addresses, Geographic locations, Phone numbers). Click any breach to open a detail pane with the full breach narrative, affected account count, data classes, and 'Mark as handled'/'AI report' buttons. An 'Info' button opens additional context. This helps you identify which credentials need immediate rotation.

**Action:** [📖 View Details](feature-identity)

---

### Network

**Description:** The Network tab provides Nmap-style LAN discovery with five sub-views. Radar displays an interactive circular map with devices positioned by proximity, color-coded by criticality (red for high-risk, green for safe). Table shows a sortable spreadsheet with IP, hostname, MAC, vendor, and criticality columns. Detailed presents rich device cards with icons, names, and status indicators. Networks logs your Wi-Fi connection history with network details. Events tracks device activity timeline (new devices, reactivations, inactivations). Each device card reveals open ports, CVE vulnerabilities, vendor info, and 'AI report' for LLM analysis. Toggle 'Auto scan' for continuous discovery, or click 'Scan' for manual refresh. The legend shows counts by criticality level and device type (computers, phones, cameras, routers, IoT). 'Forget' clears the network history.

**Action:** [📖 View Details](feature-lan)

---

### Trust

**Description:** The Trust tab enables zero-trust enterprise integration with three sub-views. Connect lets you join your organization's EDAMAME domain using your user@domain identity and one-time PIN - once connected, your security posture is continuously reported to enable policy-based access control. Certify generates cryptographically signed compliance reports that third parties (employers, partners, auditors) can verify via EDAMAME Hub without accessing your device. Policies displays your compliance status against organizational policies (e.g., 'github_private_repo_security_policy', 'google_workspace_security_policy'), showing Passed/Failed status and which resource providers (GitHub, GitLab, Google Context Aware Access, Azure Conditional Access) are gated by each policy. When policies fail, access to protected resources is blocked until you remediate the required threats.

**Action:** [📖 View Details](feature-secured)

---

### Traffic

**Description:** The Traffic tab (desktop-only, requires EDAMAME Helper) provides real-time network monitoring with four sub-views. The Sunburst displays an animated circular visualization of connections organized by country, organization, and domain. Sessions shows a sortable table with destination, protocol, throughput, and duration for each connection. Processes groups traffic by application (Safari, Mail, Terminal, etc.) with session counts and bandwidth. Anomaly history lists sessions flagged by the Extended Isolation Forest ML algorithm as Suspicious or Abnormal (e.g., tor connections to darkweb, netcat to fake-paypal, python to trojan-dropper). Filter toggles let you focus on TCP/UDP, Normal/Suspicious/Abnormal traffic. Click any session to see full details including ASN, country, process path, and PID. The Start button initiates packet capture.

**Action:** [📖 View Details](feature-capture)

---

### Config

**Description:** The Config tab provides system information and settings with four sub-views. Info displays Device ID, IP addresses (IPv4/IPv6), version, threat model date, and an elevation requirements table showing which privileges each threat needs for detection, remediation, and rollback. Notifications lets you toggle alerts per category (Score, Traffic, Network, Advisor, Policy, AI, Identity) and shows a scrollable notification history with timestamps and deep-links. Traffic (desktop-only) shows packet capture statistics, ML analyzer status with training metrics, detection thresholds, and session analysis counts. Debug provides a real-time log viewer with INFO/ERROR/WARN filters, search, and copy functionality for troubleshooting. The elevation table helps you understand which features require the EDAMAME Helper daemon.

**Action:** [📖 View Details](feature-config)

---


---

## ℹ️ About

- **Repository:** [EDAMAME Security](https://github.com/edamametechnologies/edamame_security)
- **Documentation:** Auto-generated from feature definitions
- **Last Updated:** 1770229597.7569041

---

<div align="center">

*Made with ❤️ by the EDAMAME Team*

</div>

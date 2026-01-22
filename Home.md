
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
2. [AI Assistant](feature-agentic)
3. [Security Posture & Threats](feature-posture)
4. [Identity & Credential Security](feature-identity)
5. [Network Discovery & Security](feature-lan)
6. [Zero Trust & Compliance](feature-secured)
7. [Network Traffic Analysis](feature-capture)
8. [Configuration & Settings](feature-config)

---

## 📋 Feature Details

### Security Advisor

**Description:** Your personal security advisor that provides a real-time overview of your workstation's security posture. Get prioritized, actionable recommendations to strengthen your system without impacting productivity. The advisor aggregates intelligence from multiple sources—system threats, network anomalies, identity breaches, and policy compliance—into a single, actionable dashboard.

**Action:** [📖 View Details](feature-advisor)

---

### AI Assistant

**Description:** Intelligent security automation that analyzes and resolves security issues using Large Language Models (LLMs). Features two subtabs: Agent for automated security management with Cloud LLM or your own API keys (Claude, OpenAI, Ollama), and MCP Server for external AI tool integration with Claude Desktop or custom workflows. Every action is transactional and reversible—remediate/rollback, dismiss/undismiss—enabling confident automation with undo capability.

**Action:** [📖 View Details](feature-agentic)

---

### Security Posture & Threats

**Description:** Comprehensive security assessment engine that evaluates your workstation against industry best practices (CIS Benchmarks) and compliance frameworks (SOC 2, ISO 27001, PCI-DSS, HIPAA). Provides real-time threat detection with severity-based prioritization, one-click automated remediation, and complete rollback capability. All 400+ security checks are documented with technical explanations.

**Action:** [📖 View Details](feature-posture)

---

### Identity & Credential Security

**Description:** Credential leak monitoring powered by HaveIBeenPwned.com integration. Continuously monitors your professional and personal email addresses against known data breaches and dark web credential dumps. Automatically detects compromised accounts and provides AI-driven remediation guidance to secure your credentials before attackers exploit them.

**Action:** [📖 View Details](feature-identity)

---

### Network Discovery & Security

**Description:** Advanced network scanning inspired by Nmap that identifies all devices on your network. Uses multiple discovery techniques (ICMP, ARP, mDNS, TCP/UDP port scanning) with AI-powered risk analysis to detect vulnerable devices, open services, and potential security misconfigurations. Community sharing enables device metadata exchange between EDAMAME users on the same network.

**Action:** [📖 View Details](feature-lan)

---

### Zero Trust & Compliance

**Description:** Zero-trust integration layer connecting your workstation to organizational security policies via EDAMAME Hub (hub.edamame.tech). Continuously report your security posture without compromising privacy to gain access to protected resources (GitHub, Google Workspace, Azure AD, VPNs, firewalls). Generate cryptographically signed compliance reports for third-party validation (employers, partners, auditors).

**Action:** [📖 View Details](feature-secured)

---

### Network Traffic Analysis

**Description:** Real-time packet capture inspired by Wireshark with ML-based anomaly detection (Extended Isolation Forest) and process-level attribution. Desktop-only feature requiring EDAMAME Helper for elevated privileges. Visualize network connections in real-time, identify suspicious traffic patterns, and enforce whitelist/blacklist policies for CI/CD security gates.

**Action:** [📖 View Details](feature-capture)

---

### Configuration & Settings

**Description:** Centralized app configuration hub providing access to version info, notification settings with persistent history and deep linking, network traffic statistics (desktop only), and debug logging. Customize notification preferences per category and view complete notification history.

**Action:** [📖 View Details](feature-config)

---


---

## ℹ️ About

- **Repository:** [EDAMAME Security](https://github.com/edamametechnologies/edamame_security)
- **Documentation:** Auto-generated from feature definitions
- **Last Updated:** 1769112300.7684824

---

<div align="center">

*Made with ❤️ by the EDAMAME Team*

</div>

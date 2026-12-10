# SOC Analyst L1 — Security Operations Home Lab

A practical cybersecurity portfolio documenting hands-on work with SIEM monitoring, Windows and Linux log collection, authentication-event analysis, alert creation, and guided SOC investigation training.

**Author:** Shaikh A Shoaib  
**Focus:** SOC Analyst L1 | SIEM | Security Monitoring | Incident Investigation

---

## Project overview

This home lab uses **Splunk Enterprise on Windows** and **Ubuntu Server** in Oracle VirtualBox to practise foundational Security Operations Center (SOC) workflows.

The project demonstrates:

- Collecting and searching Windows Security Event Logs.
- Forwarding Linux authentication logs to Splunk.
- Reviewing successful and failed authentication events.
- Creating a threshold-based detection for repeated SSH login failures.
- Configuring and validating a scheduled Splunk alert.
- Recording configuration, investigation steps, and observed results.

This is a personal learning environment, not a production SOC deployment or professional SOC employment.

## Training progress and credentials

### TryHackMe — SOC Level 1

**Status:** In progress  
**Subscription:** Premium active (November 2026)  
**Target:** Complete the SOC Level 1 learning path through guided labs and capstone investigations.

**Progress snapshot (10 December 2026):** 70% of the path; 9 of 14 modules completed. Linux Security Monitoring in progress; Linux Logging for SOC and Linux Threat Detection 1 completed. Next room: Linux Threat Detection 2. Windows room names follow the previously recorded curriculum.

Completed related rooms (47):

- Junior Security Analyst Intro
- SOC Role in Blue Team
- Humans as Attack Vectors
- Systems as Attack Vectors
- SOC L1 Alert Triage
- SOC L1 Alert Reporting
- SOC Workbooks and Lookups
- SOC Metrics and Objectives
- Introduction to EDR
- Introduction to SIEM
- Splunk: The Basics
- Elastic Stack: The Basics
- Introduction to SOAR
- Pyramid of Pain
- Cyber Kill Chain
- Unified Kill Chain
- MITRE
- Summit
- Eviction
- Phishing Analysis Fundamentals
- Phishing Analysis Tools
- Phishing Prevention
- Phishing Emails in Action
- ParrotPost: Phishing Analysis
- The Greenholt Phish
- Snapped Phish-ing Line
- Network Traffic Basics
- Wireshark: The Basics
- Wireshark: Packet Operations
- Wireshark: Traffic Analysis
- NetworkMiner
- Network Security Essentials
- Network Discovery Detection
- Data Exfiltration Detection
- Man-in-the-Middle Detection
- IDS Fundamentals
- Snort
- Web Security Essentials
- Detecting Web Attacks
- Detecting Web Shells
- Detecting Web DDoS
- Windows Logging for SOC
- Windows Threat Detection 1
- Windows Threat Detection 2
- Windows Threat Detection 3
- Linux Logging for SOC
- Linux Threat Detection 1

Learning areas practised through these rooms include SOC and blue-team roles, introductory security operations, human-focused and systems-focused attack vectors, SOC L1 alert triage, alert reporting, escalation procedures and SOC communication, use of asset-inventory and network-map lookups, SOC workbooks, SOC performance metrics including MTTD, MTTA and MTTR, false-positive and threat-detection rates, EDR architecture and telemetry, endpoint detection and response capabilities, simulated EDR alert investigation, SIEM purpose and capabilities, centralised log visibility, Splunk core components and interface, data upload and foundational Splunk SIEM operation, Elastic Stack (ELK) components, log collection and parsing, log searching, VPN-log investigation, and dashboard visualisation, phishing-email investigation, phishing analysis fundamentals, phishing-analysis tools, and phishing analysis and phishing-prevention controls, foundational network traffic concepts, Wireshark operation, traffic-capture investigation, packet statistics, display filters, operators and functions, SOAR orchestration, automation and response concepts, SOC playbooks, a threat-intelligence automation workflow, and the Pyramid of Pain framework, including the relative difficulty of changing hashes, IP addresses, domains, network/host artifacts, tools, and TTPs, and the seven stages of the Cyber Kill Chain from reconnaissance through actions on objectives, the broader Unified Kill Chain model for reconstructing intrusion activity, identifying risks, and finding mitigation opportunities, and the MITRE ATT&CK framework for categorising adversary tactics and techniques.

The full SOC Level 1 learning path contains 14 sections covering SOC operations, SIEM, EDR/SOAR, security frameworks, phishing, network and web monitoring, Windows/Linux threat detection, malware concepts, threat intelligence, SIEM triage, and capstone investigations. These are learning-path objectives; they are **not** all claimed as completed.

**TryHackMe SOC Level 1 path certificate:** Not yet earned. It will be listed here after the complete path requirements are finished.

### LetsDefend — SOC Analyst Learning Path

**Status:** Completed  
**Completion:** November 2026  
**Credential:** Course completion certificate earned.

Skills covered:

- Security Operations Center (SOC) fundamentals
- SIEM concepts
- Incident investigation
- Threat detection
- Network security

### Additional coursework

**SOC Analyst Level 1 & 2 Masterclass — Splunk, Wazuh and investigations (Udemy)**  
**Status:** Course completed.

Course completion is recorded as training; no separate professional certification is claimed here.

### Additional completed training areas

- Network security monitoring: network discovery, data exfiltration and man-in-the-middle detection, IDS fundamentals and Snort.
- Web security essentials: common web security risks and protections.

- Web attack detection through log and network traffic analysis.
- Web shell detection through logs, file systems and network traffic.
- Web DDoS detection and protection strategies.

- Completed Windows Security Monitoring, covering Windows logging and guided threat detection.
- Completed Linux Logging for SOC and Linux Threat Detection 1, covering Linux log sources, SOC triage and detection of initial compromise indicators.

## Practical home-lab skills

- Splunk Enterprise and foundational SPL searches
- Windows Event Log collection and review
- Linux authentication log monitoring
- Splunk Universal Forwarder configuration
- SSH authentication-event analysis
- Threshold-based detection logic
- Scheduled alert configuration and validation
- VirtualBox networking and Linux command-line fundamentals
- Basic incident evidence review and documentation

## Lab architecture

| Component | Configuration |
|---|---|
| Host operating system | Windows 10 Pro 64-bit |
| Host hardware | HP ProDesk 400 G1 SFF, Intel Core i3-4160, 8 GB RAM |
| Virtualisation | Oracle VirtualBox |
| Linux virtual machine | Ubuntu Server 24.04.5 LTS |
| SIEM | Splunk Enterprise 10.6.1.1 on Windows |
| Linux log forwarder | Splunk Universal Forwarder 10.4.3 |
| Splunk receiving port | TCP 9997 |
| Linux log source | `/var/log/auth.log` |
| Windows telemetry | Windows Event Logs, including Security |

**Resource note:** The host has 8 GB RAM and a dual-core processor. The lab is intentionally kept lightweight; a local Wazuh all-in-one deployment has been deferred.

## Completed practical exercises

### 1. Windows Security Event Log monitoring

- Configured Splunk Local Event Logs input on the Windows host.
- Collected Security, System, and Application event channels.
- Verified that Windows Security events were searchable in Splunk.
- Practised searches for:
  - Event ID `4624` — successful logon
  - Event ID `4625` — failed logon

Detailed documentation: [Windows Security Log Investigation](Reports/windows-security-log-investigation.md).

### 2. Ubuntu authentication log forwarding

- Installed Splunk Universal Forwarder on Ubuntu Server.
- Configured monitoring of `/var/log/auth.log`.
- Verified that Linux authentication events were forwarded to Splunk on the Windows host.
- Reviewed SSH authentication events in the SIEM.

### 3. SSH failed-login detection and alert validation

- Generated controlled failed SSH login attempts in the authorised home lab.
- Created an SPL search to extract username and source IP and count repeated failures.
- Configured a threshold of three or more failed attempts within a five-minute search window.
- Created a scheduled alert that runs every five minutes.
- Verified that the alert fired and its Log Event action wrote an event to the Splunk `main` index.

The test events were deliberately generated for this lab and should not be represented as a real external attack. The Splunk trial environment displayed a warning that scheduled searches would stop after the trial licence expires.

Detailed documentation: [Ubuntu SSH Failed-Login Detection](Reports/ubuntu-ssh-failed-login-detection.md).

## Tools and technologies

| Category | Tools / technologies |
|---|---|
| SIEM | Splunk Enterprise |
| Log collection | Splunk Universal Forwarder |
| Operating systems | Windows 10, Ubuntu Server |
| Virtualisation | Oracle VirtualBox |
| Query language | Splunk Processing Language (SPL) |
| Telemetry | Windows Event Logs, Linux `auth.log` |
| Guided SOC training | TryHackMe, LetsDefend |
| Network traffic analysis | Wireshark, NetworkMiner, Snort (guided training) |

Tools such as Wazuh, Suricata, YARA, and threat-intelligence platforms are potential future learning areas unless documented as completed exercises elsewhere in this repository.

## Learning roadmap

- [x] Build the VirtualBox lab environment.
- [x] Install and configure Ubuntu Server.
- [x] Configure SSH access between the Windows host and Ubuntu VM.
- [x] Install Splunk Enterprise on Windows.
- [x] Configure Windows Event Log collection.
- [x] Search and review Windows authentication events.
- [x] Install Splunk Universal Forwarder on Ubuntu.
- [x] Forward and search Linux authentication logs.
- [x] Create an SSH failed-login threshold detection.
- [x] Configure and validate a scheduled Splunk alert.
- [x] Complete the LetsDefend SOC Analyst Learning Path and earn its completion certificate.
- [x] Complete forty-seven related TryHackMe rooms listed above.
- [ ] Complete all required rooms and capstone challenges in the TryHackMe SOC Level 1 learning path.
- [ ] Earn the TryHackMe SOC Level 1 learning-path completion certificate.

## Safety and scope

All testing documented here was performed in a personal lab or on systems under the author's control. No third-party systems were targeted. Sensitive credentials, tokens, and private keys must never be committed to this repository. Screenshots and logs should be reviewed and redacted before publication.

---

*This repository is a learning portfolio demonstrating foundational SOC Analyst L1 practice through documented home-lab exercises and completed training. Lab work is not represented as professional employment experience.*

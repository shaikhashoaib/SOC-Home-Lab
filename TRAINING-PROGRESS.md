# SOC Analyst L1 — Training & Progress Log

This file tracks completed training and practical exercises. Only completed activities are marked as completed. The TryHackMe SOC Level 1 path is currently in progress.

## Credentials and courses

| Platform | Course / learning path | Status | Credential |
|---|---|---|---|
| LetsDefend | SOC Analyst Learning Path | Completed — November 2026 | Completion certificate earned |
| Udemy | SOC Analyst Level 1 & 2 Masterclass — Splunk, Wazuh and investigations | Course completed | No separate professional certification claimed |
| TryHackMe | SOC Level 1 | In progress — Premium active November 2026 | Path certificate not yet earned |

## TryHackMe rooms completed

**Progress snapshot (10 December 2026):** 70% of the path; 9 of 14 modules completed. Linux Security Monitoring in progress; Linux Logging for SOC and Linux Threat Detection 1 completed. Next room: Linux Threat Detection 2. Windows room names follow the previously recorded curriculum.

- [x] Junior Security Analyst Intro
- [x] SOC Role in Blue Team
- [x] Humans as Attack Vectors
- [x] Systems as Attack Vectors
- [x] SOC L1 Alert Triage
- [x] SOC L1 Alert Reporting
- [x] SOC Workbooks and Lookups
- [x] SOC Metrics and Objectives
- [x] Introduction to EDR
- [x] Introduction to SIEM
- [x] Splunk: The Basics
- [x] Elastic Stack: The Basics
- [x] Introduction to SOAR
- [x] Pyramid of Pain
- [x] Cyber Kill Chain
- [x] Unified Kill Chain
- [x] MITRE
- [x] Summit
- [x] Eviction
- [x] Phishing Analysis Fundamentals
- [x] Phishing Analysis Tools
- [x] Phishing Prevention
- [x] Phishing Emails in Action
- [x] ParrotPost: Phishing Analysis
- [x] The Greenholt Phish
- [x] Snapped Phish-ing Line
- [x] Network Traffic Basics
- [x] Wireshark: The Basics
- [x] Wireshark: Packet Operations
- [x] Wireshark: Traffic Analysis
- [x] NetworkMiner
- [x] Network Security Essentials
- [x] Network Discovery Detection
- [x] Data Exfiltration Detection
- [x] Man-in-the-Middle Detection
- [x] IDS Fundamentals
- [x] Snort
- [x] Web Security Essentials
- [x] Detecting Web Attacks
- [x] Detecting Web Shells
- [x] Detecting Web DDoS
- [x] Windows Logging for SOC
- [x] Windows Threat Detection 1
- [x] Windows Threat Detection 2
- [x] Windows Threat Detection 3
- [x] Linux Logging for SOC
- [x] Linux Threat Detection 1

The completed 47 related rooms provide guided practice in SOC and blue-team roles, human-focused and systems-focused attack vectors, SOC L1 alert triage, alert reporting, escalation procedures and SOC communication, use of asset-inventory and network-map lookups, SOC workbooks, SOC performance metrics including MTTD, MTTA and MTTR, false-positive and threat-detection rates, EDR architecture and telemetry, endpoint detection and response capabilities, simulated EDR alert investigation, SIEM purpose and capabilities, centralised log visibility, Splunk core components and interface, data upload and foundational Splunk SIEM operation, Elastic Stack (ELK) components, log collection and parsing, log searching, VPN-log investigation, dashboard visualisation, foundational network traffic concepts, Wireshark operation, traffic-capture investigation, packet statistics, display filters, operators and functions, phishing-email investigation, and phishing analysis. The full SOC Level 1 path contains 14 sections. Completion of individual rooms does not mean the full path is complete. The MITRE room introduced the MITRE ATT&CK framework for describing and mapping adversary tactics and techniques.

## Latest rooms completed

### Windows and Linux Security Monitoring

- Completed Windows Security Monitoring, covering Windows logging and guided threat detection.
- Completed Linux Logging for SOC and Linux Threat Detection 1, covering Linux log sources, SOC triage and detection of initial compromise indicators.

### Web Security Monitoring

- Web attack detection through log and network traffic analysis.
- Web shell detection through logs, file systems and network traffic.
- Web DDoS detection and protection strategies.

### Network Security Monitoring and Web Security Essentials

- Completed Network Security Monitoring, covering network discovery, data exfiltration, man-in-the-middle detection, IDS fundamentals and Snort.
- Completed Web Security Essentials, covering foundational web security risks and protections.

### NetworkMiner

- Completed the room introducing NetworkMiner for network traffic and packet-capture analysis.
- Practised using a network-forensics tool to inspect captured traffic and identify useful investigative information.

### Wireshark: Traffic Analysis

- Completed the TryHackMe room focused on analysing network traffic with Wireshark.

### Wireshark: Packet Operations

- Completed the room covering Wireshark statistics, filters, operators and functions.
- Practised using these features to examine and narrow down packet-capture data during network traffic analysis.

### Wireshark: The Basics

- Completed the room covering what Wireshark is and how it operates.
- Practised using Wireshark to investigate network traffic captures.

### Network Traffic Basics

- Completed the introductory room covering foundational concepts used to understand network traffic during security monitoring and analysis.

### Snapped Phish-ing Line

- Completed the room focused on recognising and investigating phishing activity through a guided scenario.

### The Greenholt Phish

- Completed the room focused on analysing a phishing email sample and identifying evidence that helps determine whether the message is malicious.

### Phishing Prevention

- Completed the room covering measures used to reduce phishing risk, including user awareness and technical protections.

### Phishing Analysis Tools

- Completed the room focused on tools used to investigate and analyse suspected phishing emails.

### Phishing Analysis Fundamentals and Phishing Emails in Action

- Completed the phishing-analysis fundamentals room, covering core concepts for recognising and analysing suspicious email messages.
- Completed Phishing Emails in Action, practising the identification and investigation of phishing indicators in email samples.

### MITRE

- Studied the MITRE ATT&CK framework as a structured knowledge base of adversary tactics and techniques.
- Learned how ATT&CK can help SOC analysts map observed behaviours to attacker techniques, support threat hunting, and improve detection coverage.

### Unified Kill Chain

- Studied the Unified Kill Chain as a broader extension of attack-chain thinking.
- Learned how reconstructing attacker activities can help identify risks, security gaps, detection opportunities, and mitigations across an intrusion.

### Cyber Kill Chain

- Studied the seven stages: Reconnaissance, Weaponisation, Delivery, Exploitation, Installation, Command and Control (C2), and Actions on Objectives.
- Learned how defenders can use detections at different stages to disrupt an attack before the adversary achieves its objective.

### Pyramid of Pain

- Studied the Pyramid of Pain framework and how different indicators vary in the difficulty they cause an adversary to change.
- Reviewed the progression from hashes and IP addresses through domains, network/host artifacts, tools, and TTPs.
- Connected the framework to threat intelligence and detection strategy, recognising why behaviour- and TTP-based detections can be more durable than relying only on easily changed indicators.

### Introduction to SOAR

- Reviewed traditional SOC processes and their operational challenges.
- Learned how SOAR uses orchestration, automation and response to streamline SOC workflows.
- Examined SOC playbooks and developed a threat-intelligence workflow for automation.

## Practical experience — personal home lab

### Splunk and Windows security monitoring

- Installed and accessed Splunk Enterprise on a Windows 10 host.
- Configured Windows Event Log collection.
- Queried and reviewed Windows authentication events:
  - Event ID 4624 — successful logon
  - Event ID 4625 — failed logon

### Linux authentication monitoring

- Set up an Ubuntu Server virtual machine using Oracle VirtualBox.
- Installed and configured Splunk Universal Forwarder.
- Forwarded Linux `/var/log/auth.log` events to Splunk.
- Reviewed SSH authentication events.

### Detection engineering fundamentals

- Generated controlled failed SSH login attempts in the personal lab.
- Wrote an SPL search to extract usernames and source IP addresses and count repeated failures.
- Configured a threshold-based detection for three or more failures within a five-minute search window.
- Scheduled and validated a Splunk alert.

All activity above is simulated home-lab practice, not production SOC employment or investigation of a real external incident.

## Topics practised

- SOC and blue-team roles
- Human-focused attack vectors
- Introductory security operations
- Phishing email analysis and phishing indicators
- Phishing prevention concepts and defensive controls
- Familiarity with tools used in phishing-email analysis
- Splunk search fundamentals
- Windows authentication logs
- Linux authentication logs
- SSH failed-login detection
- Basic alert configuration and validation
- Alert triage and true-positive classification in a guided SOC simulation
- Writing alert comments and case reports for L2 handoff
- Understanding escalation procedures and cross-team communication
- Using existing asset-inventory and network-map lookups to add context during alert investigations
- Understanding how SOC workbooks standardise and streamline analyst procedures
- Understanding SOC internal metrics: false-positive rate and threat-detection rate
- Understanding SOC performance metrics: Mean Time to Detect (MTTD), Mean Time to Acknowledge (MTTA), and Mean Time to Respond (MTTR), including their relevance to SLAs
- Learning how SOC metrics can be tracked and improved
- Understanding EDR architecture and how EDR extends beyond traditional antivirus
- Understanding SIEM purpose, core capabilities, and the visibility it provides across security events
- Learning Splunk core components and interface, uploading data, and foundational Splunk SIEM operation
- Understanding Elastic Stack (ELK) components and its use in SOC log monitoring and investigation
- Practising log collection, parsing, searching, VPN-log investigation, and dashboard visualisation in ELK
- Understanding SOAR orchestration, automation and response
- Reviewing SOC playbooks and designing a threat-intelligence automation workflow
- Understanding the Pyramid of Pain and the relative value of indicators for threat intelligence and detection
- Understanding the seven stages of the Cyber Kill Chain and opportunities for early detection and disruption
- Understanding the Unified Kill Chain as a broader model for reconstructing intrusion activity and identifying mitigation opportunities
- Reviewing endpoint telemetry and EDR detection and response capabilities
- Practising investigation of detections in a simulated EDR environment
- Incident evidence documentation

## SOC Level 1 learning path — module status

Module completion is recorded from the progress screenshot. Individual room names for module 7 follow the previously recorded curriculum.

- [x] Blue Team Introduction
- [x] SOC Team Internals
- [x] Core SOC Solutions: EDR, SIEM, Splunk, Elastic and SOAR
- [x] Cyber Defence Frameworks
- [x] Phishing Analysis
- [x] Network Traffic Analysis
- [x] Network Security Monitoring
- [x] Web Security Monitoring
- [x] Windows Security Monitoring
- [ ] Linux Security Monitoring — two rooms completed
11. Malware Concepts for SOC
12. Threat Analysis Tools and Cyber Threat Intelligence
13. SIEM Triage for SOC
14. SOC Level 1 Capstone Challenges

## Next milestones

- [ ] Complete remaining SOC Level 1 rooms.
- [ ] Practise alert triage and incident reporting.
- [ ] Complete network, Windows and Linux monitoring exercises.
- [ ] Complete SIEM triage exercises using Splunk and Elastic.
- [ ] Complete Tempest and Boogeyman capstone challenges.
- [ ] Earn the TryHackMe SOC Level 1 learning-path completion certificate.
- [ ] Add evidence-backed investigation reports and redacted screenshots to this repository.

---

**Integrity note:** This portfolio distinguishes training, simulated lab practice, and earned course-completion certificates from professional employment and vendor-issued professional certifications.

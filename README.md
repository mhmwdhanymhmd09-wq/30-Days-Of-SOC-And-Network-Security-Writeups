# 30-Days-Of-SOC-And-Network-Security-Writeups

A structured 30-day repository documenting hands-on network traffic analysis, intrusion detection rules, log investigation, and SOC incident response write-ups using Wireshark, Snort, Security Onion, and TryHackMe labs.

## Repository Objectives

- Build a consistent, methodical approach to analyzing network captures (PCAPs) and host logs.
- Document investigation steps, display filters, custom IDS signatures, and Indicators of Compromise (IOCs).
- Maintain a clean portfolio of reproducible Blue Team and SOC Level 1 technical reports.

## Lab Environment and Toolset

- **Virtualization and Platforms:** VMware / VirtualBox (Kali Linux, Security Onion, Cisco CyberOps Workstation) and TryHackMe.
- **Packet and Traffic Analysis:** Wireshark, TShark, NetworkMiner.
- **Intrusion Detection and Logs:** Snort, Linux CLI utilities (`grep`, `awk`, `cut`, `strings`, `sha256sum`).
- **Documentation and Reporting:** Flameshot / ShareX for annotated packet captures and Markdown for structured reporting.

## 30-Day Curriculum and Progress Tracker

### Phase 1: Packet Capture Fundamentals and Protocol Analysis (Days 01 - 07)

| Day | Topic | Focus Areas | Status |
| :--- | :--- | :--- | :--- |
| 01 | Wireshark Basics | Interface layout, capture setup, packet details, and basic display filters | Planned |
| 02 | Layer 2 and Layer 3 Traffic | ARP resolution, ICMP diagnostics, and identifying basic network anomalies | Planned |
| 03 | HTTP Traffic Inspection | Analyzing GET/POST requests, response codes, headers, and HTTP streams | Planned |
| 04 | DNS Traffic Analysis | Inspecting DNS queries/responses, record types, and suspicious domain lookups | Planned |
| 05 | File Carving and Extraction | Exporting HTTP objects and reconstructing transferred files from PCAPs | Planned |
| 06 | TCP Stream Reconstruction | Following TCP streams, analyzing session flows, and inspecting plaintext payloads | Planned |
| 07 | Phase 1 Consolidation | Weekly review, reusable Wireshark filter cheat sheet, and key notes | Planned |

### Phase 2: Attack Detection in Network Traffic (Days 08 - 14)

| Day | Topic | Focus Areas | Status |
| :--- | :--- | :--- | :--- |
| 08 | Network Reconnaissance | Detecting TCP SYN scans, port sweeps, and Nmap scan signatures | Planned |
| 09 | Spoofing and MitM | Identifying ARP spoofing/poisoning and duplicate MAC indicators | Planned |
| 10 | Authentication Attacks | Spotting brute-force login attempts and high-frequency credential requests | Planned |
| 11 | Web Attacks (SQL Injection) | Detecting SQLi payloads and anomalies within HTTP URI and POST parameters | Planned |
| 12 | Web Attacks (XSS and Traversal) | Identifying Cross-Site Scripting and directory traversal attempts in traffic | Planned |
| 13 | Malware and C2 Traffic | Analyzing periodic beaconing, unusual User-Agents, and suspicious outbound flows | Planned |
| 14 | Phase 2 Consolidation | Weekly review and attack-to-indicator reference table | Planned |

### Phase 3: Intrusion Detection Systems and Log Analysis (Days 15 - 21)

| Day | Topic | Focus Areas | Status |
| :--- | :--- | :--- | :--- |
| 15 | Snort Fundamentals | Snort operation modes, rule header anatomy, and running rules against PCAPs | Planned |
| 16 | Snort Content Matching | Writing rules using `content`, `nocase`, `offset`, `depth`, and `distance` | Planned |
| 17 | Snort Advanced Signatures | Implementing `pcre` regular expressions and rule metadata (`msg`, `sid`, `rev`) | Planned |
| 18 | Alert Triage Methodology | Evaluating IDS alerts and distinguishing True Positives from False Positives | Planned |
| 19 | Linux Log Investigation | Analyzing `/var/log/auth.log` and `syslog` for unauthorized access attempts | Planned |
| 20 | Windows Security Logs | Reviewing critical Windows Event IDs for logon activity and privilege use | Planned |
| 21 | Phase 3 Consolidation | Weekly review and custom Snort rules repository | Planned |

### Phase 4: End-to-End SOC Investigations (Days 22 - 30)

| Day | Topic | Focus Areas | Status |
| :--- | :--- | :--- | :--- |
| 22 | Log and PCAP Correlation | Cross-referencing network traffic captures with system and web server logs | Planned |
| 23 | Phishing Traffic Analysis | Tracing malicious URLs, HTTP redirects, and payload delivery stages | Planned |
| 24 | Data Exfiltration Detection | Spotting abnormal outbound data transfers and DNS/ICMP tunneling indicators | Planned |
| 25 | Internal Lateral Movement | Identifying unusual internal host-to-host SMB, RDP, or SSH connections | Planned |
| 26 | Full SOC Case Study 01 | End-to-end TryHackMe investigation write-up with timeline and IOC table | Planned |
| 27 | Full SOC Case Study 02 | End-to-end alert triage, root-cause analysis, and containment plan | Planned |
| 28 | Full SOC Case Study 03 | Multi-protocol PCAP investigation with custom Snort detection rule | Planned |
| 29 | Detection Tuning | Refining noisy signatures to minimize false positives in production environments | Planned |
| 30 | Final Capstone Review | 30-day retrospective, lessons learned, and complete portfolio index | Planned |

## Repository Structure

```text
30-Days-Of-SOC-And-Network-Security-Writeups/
├── README.md
├── day-01-wireshark-basics/
│   ├── README.md
│   └── screenshots/
├── day-02-layer2-layer3-traffic/
│   ├── README.md
│   └── screenshots/
└── ...
```

## Standard Write-Up Template

Every daily report follows a consistent SOC reporting format:

```markdown
# Day XX: Investigation Title

## Executive Summary
Brief overview of the scenario, alert, or lab objective.

## Environment and Tools
- **Platform / Source:** TryHackMe / Local Lab PCAP
- **Tools Used:** Wireshark, Snort, Linux CLI
- **Key Filters / Rules:** `http.request.method == "POST"`

## Investigation Steps
1. Initial triage and traffic overview (with annotated screenshot).
2. Deep-dive packet or log analysis.
3. Root-cause determination (True Positive vs. False Positive).

## Indicators of Compromise (IOCs)

| Indicator Type | Defanged Value | Context / Role |
| :--- | :--- | :--- |
| IP Address | `198.51.100[.]45` | Attacker source IP |
| Domain | `malicious-domain[.]invalid` | C2 callback domain |
| File Hash (SHA256) | `e3b0c44298fc1c149afbf4c8996fb924...` | Extracted payload |

## Mitigation and Recommendations
Actionable steps for containment, firewall/IDS blocking, and hardening.
```

## Author

**Mahmoud Hany Mohamed**  
Computer Science Student (Software Industry and Multimedia) - Faculty of Science, Alexandria University  
GitHub: [mhmwdhanymhmd09-wq](https://github.com/mhmwdhanymhmd09-wq)

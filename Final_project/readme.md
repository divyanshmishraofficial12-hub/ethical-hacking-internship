# Final Project: Operation DarkLeaf — End-to-End Security Investigation

## 🎯 Project Overview
**Operation DarkLeaf** is the solo, end-to-end capstone investigation for the **Cybersecurity and Ethical Hacking Internship**. Acting as an incoming security analyst for **BrightLeaf Organics**, this project reconstructs a multi-stage intrusion attributed to the threat group **DarkLeaf** by analysing raw forensic artefacts, correlating evidence into a unified attack timeline, mapping adversary behaviour to industry frameworks, and delivering actionable defensive controls.

---

## 📦 Evidence Analysed
The investigation correlated findings across three primary forensic evidence sources:
1. **Network Packet Capture (`.pcap`):** Recorded network traffic capturing reconnaissance, plaintext protocol activity, and outbound Command-and-Control (C2) communications.
2. **Authentication & System Logs (`SSH` & `CRON` Logs):** Host telemetry capturing authentication attacks, unauthorized access, privilege escalation, and scheduled persistence.
3. **Disk Image (`FAT12` Filesystem Image):** Bit-for-bit storage image examined for integrity verification, deleted-file recovery, and attacker-staged payloads.

---

## 🔍 Investigation Phases & Methodology

### Phase 1 — Network Forensics (25 Points)
* **Attacker & Port Enumeration:** Isolated malicious scanning traffic and identified exposed network services on the target host.
* **Plaintext Credential Extraction:** Reassembled unencrypted TCP streams to uncover exposed plaintext **FTP** login credentials.
* **C2 Beacon Analysis & Decoding:** Identified periodic outbound Command-and-Control (C2) beaconing traffic and decoded the hidden C2 domain.

### Phase 2 — Log Analysis (20 Points)
* **Password-Spray Detection:** Analysed `SSH` authentication logs to identify distributed login attempts and pinpoint the compromised user account.
* **Privilege Escalation & Persistence:** Traced post-compromise privilege elevation and identified persistence mechanisms established via `CRON` jobs.

### Phase 3 — Disk Forensics (20 Points)
* **Evidence Integrity Verification:** Computed and verified cryptographic hashes of the forensic disk image prior to analysis to preserve chain of custody.
* **Deleted File & Payload Recovery:** Examined the `FAT12` disk image to recover deleted artefacts, extract staged malicious files, and retrieve the investigation flag.

### Phase 4 — Attack Reconstruction & Framework Mapping (20 Points)
* **Unified Timeline:** Linked network, host log, and disk artefacts chronologically to reconstruct the complete end-to-end breach narrative.
* **Adversary Mapping:** Mapped every stage of the intrusion to the **Cyber Kill Chain** and **MITRE ATT&CK** tactics and techniques.

### Phase 5 — Executive Reporting & Defense (15 Points)
* **Executive Summary:** Translated technical forensic findings and business impact into a clear, non-technical leadership briefing.
* **Prioritised Risk Register:** Scored identified vulnerabilities by likelihood and impact with assigned owners and remediation treatments.
* **Primary Defensive Control:** Identified and justified the single highest-impact control to prevent recurrence of the intrusion vector.

### Bonus Deliverables (+10 Points)
* **Decoding Methodology:** Step-by-step documentation of the C2 domain encoding scheme and decoding workflow.
* **Custom Detection Rule:** Authored a working SIEM/alert rule to detect the observed attack pattern.
* **Incident Response Playbook:** Built a structured response runbook covering Containment, Eradication, and Recovery for similar intrusions.

---

## 🛠️ Tools & Frameworks Used
* **Network & Protocol Analysis:** Wireshark, `tcpdump`, CyberChef
* **Log & CLI Forensics:** Linux CLI (`grep`, `awk`, `sed`, `sort`, `uniq`)
* **Disk Forensics & Hashing:** Autopsy / The Sleuth Kit, `sha256sum` / `md5sum`
* **Threat & Risk Frameworks:** MITRE ATT&CK, Cyber Kill Chain, GRC Risk Register

---

## 📄 Deliverable Summary
* **Report:** *Operation DarkLeaf Investigation Report* — Complete forensic investigation report featuring step-by-step evidentiary screenshots, timeline correlation across PCAP, SSH/CRON logs, and FAT12 disk artefacts, MITRE ATT&CK mapping, scored risk register, custom detection rules, and an incident response playbook.

---

## ⚖️ Ethical & Legal Compliance
All forensic analysis and virtual lab testing were performed strictly offline on provided challenge evidence files within isolated local virtual machines, adhering to responsible cybersecurity ethics and scope boundaries.

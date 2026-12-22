# Hi, I'm Bilal Adil 👋

**Cybersecurity Intern @ Inara Technologies | Aspiring SOC Analyst | SOC Automation | Threat Detection**

📍 Abbottabad, Pakistan
🔗 [LinkedIn](https://www.linkedin.com/in/bilaladil736) · 📧 bilaladil7360@gmail.com

Computer Science graduate (Abbottabad University of Science and Technology) and Cybersecurity Intern at Inara Technologies. I build hands-on security labs and document investigations the way they'd be written up in a real SOC — evidence first, MITRE ATT&CK mapping, and clear recommendations.

## 🔭 Featured Projects

### 📡 [NDR Lab — Understanding What Happens Behind the Platform](https://www.linkedin.com/posts/bilaladil736_cybersecurity-ndr-networksecurity-activity-7526146661992259585-8zhE)
Built a practical Network Detection & Response (NDR) lab layer by layer, instead of starting with a finished platform like Security Onion or FortiNDR — to understand what happens underneath:
- **tcpdump** — raw packet capture
- **Zeek** — network activity and behaviour logs (DNS, HTTP, SSL)
- **Suricata** — rule-based detection of suspicious traffic
- **Arkime** — session and packet-evidence investigation
- **Wazuh** — centralised alerts for monitoring and threat hunting

Tested the complete workflow with controlled DNS traffic, following the activity from packet → network context → detection → investigation → centralised alert.

### 🤖 [AI-Powered Wazuh Alert Triage Pipeline](https://www.linkedin.com/posts/bilaladil736_cybersecurity-soc-automation-activity-7523442432751853569-r95y)
Built with my teammate Abdur Rafay during our internship at Inara Technologies to combat alert fatigue: raw SIEM logs → AI analysis → actionable email.
- Intercepts high-severity Wazuh alerts (Level 5+) via a custom Python integration
- An AI agent (Groq, orchestrated with n8n) generates a 5-step incident report: what happened, severity, root cause, remediation, and verification
- Report is emailed to the analyst and logged in Google Sheets for tracking
- **Human-in-the-loop by design:** the AI has no execution tools — it cannot run commands or block IPs, it only analyses. If the AI fails, a fallback email is still sent

Built with: Kali Linux, Wazuh Manager, custom Python integration, n8n, and Groq AI.

### 🛡️ [SOC Incident Report — Wazuh Lab](https://github.com/bilaladil736/soc-incident-report)
Built a complete Wazuh SIEM environment (Manager, Indexer, Dashboard) with a Kali Linux endpoint, simulated a local privilege-escalation attempt, and investigated it end to end.
- 30 authentication-failure alerts triaged, 3 correlated Wazuh rules per attempt (5301, 5503, 5557)
- Mapped to MITRE ATT&CK **T1110.001 — Brute Force: Password Guessing**
- Classified as a true positive with severity, source, and target documented

### 🦠 [Malware Analysis Report — EICAR Triage](https://github.com/bilaladil736/Malware-Analysis-Report)
Ran a full sample-triage workflow on the EICAR test file: hash verification, VirusTotal lookup (64/67 detections), IOC extraction, sandbox cross-checks, and ATT&CK mapping — including why the sandbox network traffic was *not* treated as IOCs.

## 🧰 Skills & Tools

- **SIEM / SOC:** Wazuh, alert triage, log analysis, incident reporting
- **Network detection:** Suricata, Zeek, Arkime, tcpdump, NDR workflows, threat hunting
- **SOC automation:** n8n, Groq AI, Python integrations, human-in-the-loop AI triage
- **Threat detection:** MITRE ATT&CK mapping, IOC analysis, VirusTotal, sandbox analysis
- **Systems:** Linux security, Kali Linux, VMware Workstation
- **Focus areas:** SOC automation, threat detection, Linux hardening

## 🎓 Certifications

- Cisco — Introduction to Cybersecurity (issued Jun 2026)

## 🌱 Currently

- Practicing end-to-end SOC investigation workflows in home labs
- Moving from the NDR lab foundations toward Security Onion and FortiNDR
- Moving from test samples to live malware triage for comparison
- Open to SOC Analyst / security analyst opportunities and collaboration

---

*Evidence over assumptions — every project here shows the work, not just the conclusion.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/v2-hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/v2-hero-light.svg">
  <img src="assets/v2-hero-light.svg" alt="Bilal Adil, Cybersecurity Intern at Inara Technologies and aspiring SOC Analyst in Abbottabad, Pakistan. I detect the traffic, triage the alert, and document the evidence." width="100%">
</picture>

[LinkedIn](https://www.linkedin.com/in/bilaladil736) &nbsp; [bilaladil7360@gmail.com](mailto:bilaladil7360@gmail.com) &nbsp; [Experience](#experience) &nbsp; [Projects](#projects) &nbsp; [Toolbox](#toolbox) &nbsp; [Education](#education)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/v2-marquee-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v2-marquee-light.svg"><img src="assets/v2-marquee-light.svg" alt="Scrolling index of work: NDR lab, AI alert triage, SOC incident report and malware triage" width="100%"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/v2-ticker-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v2-ticker-light.svg"><img src="assets/v2-ticker-light.svg" alt="Measured results: 30 auth alerts triaged, Level 5+ AI triage gate, 64 of 67 VirusTotal detections, 5-step incident reports" width="100%"></picture>

## Experience

**Cybersecurity Intern — Inara Technologies** · 2026 – Present

Building SOC detection and automation workflows with Wazuh: network detection labs, AI-assisted alert triage with human-in-the-loop controls, and incident reporting mapped to MITRE ATT&CK. Computer Science graduate of Abbottabad University of Science and Technology (AUST).

## Projects

<table>
<tr>
<td width="63%" valign="top"><a href="https://github.com/bilaladil736/ndr-lab-wazuh-suricata"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v2-ndr-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v2-ndr-light.svg"><img src="assets/v2-ndr-light.svg" alt="NDR Lab: tcpdump, Zeek, Suricata, Arkime and Wazuh in one packet-to-alert workflow" width="100%"></picture></a></td>
<td width="37%" valign="top">

Built a **Network Detection & Response lab layer by layer** — tcpdump for raw packets, Zeek for behaviour logs, Suricata for rule-based detection, Arkime for session investigation, Wazuh for centralised alerts.

Tested with controlled DNS traffic, following activity from packet to central alert. The point was understanding what happens underneath platforms like Security Onion and FortiNDR before adopting them.

[Repository](https://github.com/bilaladil736/ndr-lab-wazuh-suricata)

</td>
</tr>
</table>

<a href="https://github.com/bilaladil736/ai-wazuh-alert-triage-pipeline"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v2-ai-triage-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v2-ai-triage-light.svg"><img src="assets/v2-ai-triage-light.svg" alt="AI-Powered Wazuh Alert Triage Pipeline: Level 5+ alerts through Python, n8n and Groq AI to a 5-step incident report by email" width="100%"></picture></a>

Built with **Abdur Rafay** during our internship at Inara Technologies to combat alert fatigue. High-severity Wazuh alerts (**Level 5+**) are intercepted by a custom Python integration; an AI agent (Groq, orchestrated with n8n) produces a **5-step incident report** — what happened, severity, root cause, remediation, verification — emailed to the analyst and logged in Google Sheets. The AI is **read-only by design**: no execution tools, no IP blocking, human-in-the-loop, with a fallback email if the AI fails. [Repository](https://github.com/bilaladil736/ai-wazuh-alert-triage-pipeline)

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/bilaladil736/soc-incident-report"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v2-soc-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v2-soc-light.svg"><img src="assets/v2-soc-light.svg" alt="SOC Incident Report: 30 authentication-failure alerts across Wazuh rules 5301, 5503 and 5557, mapped to MITRE ATT&CK T1110.001" width="100%"></picture></a>

Complete Wazuh SIEM lab (Manager, Indexer, Dashboard) with a Kali Linux endpoint. Simulated a local privilege-escalation attempt, triaged **30 authentication-failure alerts** across three correlated rules, and documented a true-positive verdict with severity, source and target. [Repository](https://github.com/bilaladil736/soc-incident-report)</td>
<td width="50%" valign="top"><a href="https://github.com/bilaladil736/Malware-Analysis-Report"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/v2-malware-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/v2-malware-light.svg"><img src="assets/v2-malware-light.svg" alt="Malware Analysis Report: EICAR test file with 64 of 67 VirusTotal detections, hash IOCs and sandbox cross-checks" width="100%"></picture></a>

Full sample-triage workflow on the EICAR test file: hash verification, VirusTotal lookup (**64/67 detections**), IOC extraction and sandbox cross-checks — including why sandbox network traffic was *not* treated as IOCs. [Repository](https://github.com/bilaladil736/Malware-Analysis-Report)</td>
</tr>
</table>

## Toolbox

| Detect | Automate | Investigate & report |
|---|---|---|
| Wazuh, Suricata | Python integrations | Log analysis, alert triage |
| Zeek, Arkime, tcpdump | n8n workflows | MITRE ATT&CK mapping |
| Network detection & response | Groq AI, read-only agents | IOC analysis, VirusTotal |
| Linux security, Kali Linux | Severity gates, fallback paths | Incident reporting |
| Networking, VMware labs | Google Sheets tracking | Sandbox analysis |

## Education

**BS Computer Science** — Abbottabad University of Science and Technology (AUST)

**Google** — Foundations of Cybersecurity *(issued Dec 2026)*

**Cisco** — Introduction to Cybersecurity *(issued Jun 2026)*

## Contact

Open to SOC Analyst and security analyst opportunities. Abbottabad, Pakistan.

[LinkedIn](https://www.linkedin.com/in/bilaladil736) &nbsp; [bilaladil7360@gmail.com](mailto:bilaladil7360@gmail.com)

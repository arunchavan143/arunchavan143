[![Arun Chavan — Penetration testing and security operations, Pune, India](./assets/arun-security-header.svg)](https://arunchavan-portfolio.netlify.app/)

**[View my portfolio ↗](https://arunchavan-portfolio.netlify.app/)**　·　[LinkedIn](https://www.linkedin.com/in/arun-chavan-4a3356362/)　·　[TryHackMe](https://tryhackme.com/p/arunchavan077)　·　[Email](mailto:arun.chavan0777@gmail.com)　·　[All repositories](https://github.com/arunchavan143?tab=repositories)

I’m **Arun**, a cybersecurity graduate based in Pune. I test how web applications and APIs handle identity, permissions, and business rules. On the SOC side, I investigate Windows telemetry and build tools that show analysts the evidence behind a suspicious URL or indicator.

**Open to** junior penetration tester, VAPT analyst, and SOC L1 roles or internships · Pune, Hyderabad, Bengaluru, or remote.

[CTF field notes](#ctf-field-notes)　/　[Penetration testing](#penetration-testing)　/　[Projects](#projects)　/　[SOC lab](#soc-lab)　/　[Background](#background)

## CTF field notes

**[My TryHackMe profile ↗](https://tryhackme.com/p/arunchavan077)** · Recorded milestone: 24 rooms, Level 6, top 15%.

**Linux and network enumeration**  
Across my lab sessions, I encountered a filtered SSH port, a working web service, and an FTP session that connected but stalled when listing files. The interesting part was separating three observations that initially looked like one connectivity issue.

| What I saw | What I took away |
| --- | --- |
| SSH on port 22 timed out. I later identified OpenSSH on port 2222. | A timeout describes one port from one vantage point. It leaves the rest of the host an open question. |
| FTP accepted an anonymous login, then the directory listing hung. | Login and file listing use separate connections. A successful control connection tells me only part of the story. |

**Where I practice** · [TryHackMe CTFs](https://tryhackme.com/) · [Hack The Box](https://www.hackthebox.com/) · [PortSwigger Web Security Academy](https://portswigger.net/web-security) · [Pwned Labs](https://pwnedlabs.io/)

## Penetration testing

My web and API internship at **ASDN Cybernetics** involved manual testing for access-control failures, authentication flaws, injection, and misconfiguration. In my own assessments, I record the intended behavior, what I observed, the impact, and how to verify a fix.

| Surface | What I investigate | Tools and labs |
| --- | --- | --- |
| **Web applications** | Login and reset flows, sessions, access control, XSS, SQL injection, SSRF, file handling, and business logic | Burp Suite · [DVWA](https://github.com/digininja/DVWA) · [Juice Shop](https://owasp.org/www-project-juice-shop/) |
| **APIs** | Object and function authorization, JWT and OAuth flows, excessive data exposure, mass assignment, and rate limiting | Postman · Burp Suite · [crAPI](https://owasp.org/www-project-crapi/) |
| **Networks** | Host reachability, service identification, nonstandard ports, and packet-level troubleshooting | Nmap · Wireshark · Kali Linux · VMware |
| **Android** | In InsecureShop, I reviewed exported components, permissions, and WebView certificate handling, then inspected emulator traffic | JADX · APKTool · MobSF · ADB · Android Studio |
| **AWS** | IAM role assumptions, EC2 visibility, S3 access, VPC boundaries, and EBS snapshot sharing | AWS CLI · JMESPath · [IAM lab notes](https://github.com/arunchavan143/cloud-pentesting-journey/blob/main/episodes/03-iam-practical.md) |

## Projects

### [PhishShield ↗](https://github.com/arunchavan143/phishshield)
**Phishing triage · Python**  
Why did a URL get flagged? The console brings together redirects, DNS observations, and reputation checks. An analyst can see which signals contributed to the score and which sources were unavailable.

### [ThreatIntelWorkbench ↗](https://github.com/arunchavan143/ThreatIntelWorkbench)
**Threat intelligence · Node.js · PostgreSQL · Docker**  
An investigation workspace for IPs, domains, and file hashes. It brings feeds such as VirusTotal, AbuseIPDB, and OTX into one view and connects observations to MITRE ATT&CK.

### [AIRecon ↗](https://github.com/arunchavan143/AIRecon)
**Asset discovery · FastAPI · React · PostgreSQL · In development**  
A dashboard for reviewing discovered hosts and services. The backend saves observations so I can revisit what the tools found after a run.

### [Cloud Pentesting Journey ↗](https://github.com/arunchavan143/cloud-pentesting-journey)
**AWS · Practical lab notebook**  
I document which identity made a request, what its policy allowed, and what the service returned. Start with the [IAM practical](https://github.com/arunchavan143/cloud-pentesting-journey/blob/main/episodes/03-iam-practical.md) or explore the [EC2 and JMESPath examples](https://github.com/arunchavan143/cloud-pentesting-journey/blob/main/episodes/04-ec2-enumeration-part-1.md).

<details>
<summary><strong>More builds · AI security, VAPT workflows, and apps</strong></summary>

- **NeuralBreak** — LLM security evaluation with Python, Streamlit, Garak, and Ollama.
- **VAPT Workbench** — Scope, finding triage, CVSS scoring, reporting, and retest tracking.
- **Cloud Recon Extension** — A browser extension for identifying cloud storage references during page review.
- **VAPT Command Center** — A testing reference organized by assessment phase.
- [Cyber Career Agent](https://github.com/arunchavan143/ai-agent) · [Personal Ops Dashboard](https://github.com/arunchavan143/astro_note_tool) · [Teaching Portal](https://github.com/arunchavan143/teaching-portal)

</details>

## SOC lab

**Windows endpoint → event collection → investigation**

I forward Windows logs to Splunk using Universal Forwarder and collect endpoint events through a Wazuh agent. For one failed-logon investigation, I filtered Security Event ID **4625** and grouped events by source address to identify repeated attempts. For process investigations, I use Sysmon process creation, network connection, and DNS events to connect an executable to activity on the host.

**Investigation toolkit** · Splunk SPL · Wazuh · Microsoft Sentinel and KQL fundamentals · Sysmon · Wireshark · IOC enrichment · MITRE ATT&CK

## Background

**B.Tech in Cybersecurity** · Ajeenkya D Y Patil University, Pune  
**VAPT internship** · ASDN Cybernetics · Validated 12+ findings across three client applications during a 45-day internship.  
**Networking internship** · AICTE EduSkills × Zscaler · Ten weeks, graded Outstanding.  
**Responsible disclosure** · Reported a publicly listable Alibaba Cloud OSS bucket through Bugcrowd.  
**Training and credentials** · CTIGA · CCEP · Oracle Cloud Infrastructure Foundations Associate · Cisco Junior Cybersecurity Analyst Career Path · Wallarm API Security course · Microsoft Sentinel learning path · SOC L1 and L2 coursework on Udemy

<details>
<summary><strong>Engineering, data analytics, and IT support</strong></summary>

- **Development and automation** — Python, Bash, JavaScript, Node.js, Git, Docker, Linux, and WSL2.
- **Analytics** — SQL joins and window functions, Excel cleanup, Python analysis, and Power BI. My retail dashboard tracks revenue, profit, and margin across products and regions.
- **IT support** — Active Directory, Group Policy, Microsoft 365, DNS, DHCP, endpoint troubleshooting, and ticket documentation.

</details>

**On my workbench** · Writing up DVWA and crAPI assessments, studying AWS IAM and networking, and expanding my Android runtime analysis skills.

# Arun Chavan

**Security operations · Web & API security · Pune, India**

[**Portfolio ↗**](https://arunchavan-portfolio.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/arun-chawan-4a3356362/) · [All repositories](https://github.com/arunchavan143?tab=repositories)

I’m a B.Tech Cybersecurity graduate from Ajeenkya D Y Patil University, Pune. During my internship at **ASD Cybernetics**, I manually tested web applications and APIs for access-control flaws, authentication issues, injection, and misconfiguration. In my home lab, I work on the other side of an investigation too, tracing activity through Windows logs and building tools that help explain why an indicator deserves a closer look.

**Open to SOC Analyst L1, Cybersecurity Analyst, and junior VAPT roles** in Pune, Hyderabad, Bengaluru, or remote.

## Featured work

| Project | What you can explore |
| --- | --- |
| [PhishShield](https://github.com/arunchavan143/phishshield) | A URL investigation console for phishing triage. Follow the redirects, inspect DNS and reputation evidence, and see which checks contributed to a risk score or could not run. |
| [ThreatIntelWorkbench](https://github.com/arunchavan143/ThreatIntelWorkbench) | An investigation workspace for IPs, domains, and file hashes. Compare intelligence from sources including VirusTotal, AbuseIPDB, and OTX, then explore related MITRE ATT&CK techniques. |
| [Cloud Pentesting Journey](https://github.com/arunchavan143/cloud-pentesting-journey) | My AWS lab notebook. Start with the [IAM practical](https://github.com/arunchavan143/cloud-pentesting-journey/blob/main/episodes/03-iam-practical.md) to follow a role assumption, or open my [EC2 and JMESPath notes](https://github.com/arunchavan143/cloud-pentesting-journey/blob/main/episodes/04-ec2-enumeration-part-1.md) for CLI examples. |
| [AIRecon](https://github.com/arunchavan143/AIRecon) | A work-in-progress asset discovery dashboard. A Python/FastAPI backend stores observations in PostgreSQL so I can review discovered assets in React. |

## Inside my lab

- **Windows investigations** — I forward Windows events to Splunk and Wazuh. In one Wazuh exercise, I filtered failed logons using Event ID 4625, then grouped the results by source address to see where repeated attempts originated.
- **Web and API assessments** — I use DVWA, Juice Shop, and crAPI to practice testing and reporting. My focus is authentication, session handling, object- and function-level authorization, and business logic. I document the expected behavior, observed result, impact, and fix.
- **Android security** — In the InsecureShop lab, I reviewed exported components and permissions in the manifest, inspected WebView certificate-error handling in JADX, and intercepted emulator traffic with Burp Suite.
- **AWS permissions** — I use the AWS CLI to trace which actions an IAM identity can perform. In an EBS lab, I inspected a snapshot’s sharing permissions and compared them with the same user’s denied request to list volumes.

## Skills and tools

| Area | Hands-on experience |
| --- | --- |
| SOC and network analysis | Splunk SPL, Wazuh, Microsoft Sentinel and KQL fundamentals, Windows Security logs, Sysmon, Wireshark, phishing triage, IOC enrichment, MITRE ATT&CK |
| Web and API security | Burp Suite, Postman, Nmap, OWASP Web and API Top 10, JWT, OAuth, IDOR/BOLA, injection, CSRF, SSRF, file uploads, race conditions |
| Mobile and cloud | JADX, APKTool, MobSF, ADB, Android Studio, AWS IAM, EC2, EBS, S3, VPC, security groups, JMESPath |
| Development and lab platforms | Python, Bash, JavaScript, Node.js, Git, Docker, Kali Linux, Ubuntu/WSL2, Windows, VMware |
| Data analytics | SQL joins and window functions, Excel cleanup, Python analysis, Power BI star schemas and dashboards. My retail project tracks revenue, profit, and margin by product and region. |
| IT support and networking | Active Directory, Group Policy, DNS, DHCP, TCP/IP, Microsoft 365, endpoint and connectivity troubleshooting, ticket documentation |

**Training and credentials** · CTIGA · CCEP · Oracle Foundations Associate · SOC L1 and L2 coursework (Udemy) · EduSkills × Zscaler Networking Virtual Internship

**Practice platforms** · [PortSwigger Web Security Academy](https://portswigger.net/web-security) · [TryHackMe](https://tryhackme.com/) · [Hack The Box](https://www.hackthebox.com/) · [Pwned Labs](https://pwnedlabs.io/) · [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) · [OWASP crAPI](https://owasp.org/www-project-crapi/) · [DVWA](https://github.com/digininja/DVWA)

**Currently working on** · Documenting web and API assessments, studying AWS IAM and networking, and expanding my Android testing from static review into runtime analysis.

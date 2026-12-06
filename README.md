[![Arun Chavan — Penetration testing and security operations, Pune, India](./assets/arun-security-header.svg)](https://arunchavan-portfolio.netlify.app/)

<p align="center"><strong><a href="https://arunchavan-portfolio.netlify.app/">Portfolio ↗</a>　 ·　 <a href="https://tryhackme.com/p/arunchavan077">TryHackMe</a>　 ·　 <a href="https://www.linkedin.com/in/arun-chavan-4a3356362/">LinkedIn</a>　 ·　 <a href="mailto:arun.chavan0777@gmail.com">Email</a></strong></p>

I’m a cybersecurity graduate in Pune. I test web and API access controls, investigate suspicious infrastructure, and build tools for the parts of an investigation I want to be able to explain afterward.

**Open to junior penetration testing, VAPT, and SOC L1 roles or internships** in Pune, Hyderabad, Bengaluru, or remotely.

## OSINT investigation desk

**Where does a suspicious link actually lead?** A URL can tell a different story at each hop. I start with the submitted address, follow the redirect chain, and record which hostname serves the landing page. Then I compare DNS observations and public reputation reports for the relevant hosts.

| Evidence | How I read it |
| :--- | :--- |
| **Redirect chain** | I keep the submitted URL and final destination separate so a report about one domain doesn’t get attributed to another. |
| **IP and domain intelligence** | I compare VirusTotal, AbuseIPDB, OTX, and URLScan observations, checking the indicator type and date. Multiple domains can share one IP. |
| **Investigation notes** | I distinguish what I observed from what a feed reported. If a lookup failed, I record the gap so someone else can judge the conclusion. |

## Selected projects

<table>
<tr>
<td width="50%" valign="top"><h3><a href="https://github.com/arunchavan143/phishshield">PhishShield ↗</a></h3><p>Inspect a suspicious URL hop by hop. See the DNS evidence, reputation results, and individual signals behind its risk score.</p><p><code>Python</code> <code>Streamlit</code> <code>NetworkX</code></p></td>
<td width="50%" valign="top"><h3><a href="https://github.com/arunchavan143/ThreatIntelWorkbench">ThreatIntelWorkbench ↗</a></h3><p>Investigate an IP, domain, or file hash across public intelligence feeds and review related MITRE ATT&amp;CK techniques.</p><p><code>Node.js</code> <code>PostgreSQL</code> <code>Docker</code></p></td>
</tr>
<tr>
<td valign="top"><h3><a href="https://github.com/arunchavan143/AIRecon">AIRecon ↗</a></h3><p>A work-in-progress asset inventory. I store discovered hosts and services so I can revisit the observations after a run.</p><p><code>FastAPI</code> <code>React</code> <code>PostgreSQL</code></p></td>
<td valign="top"><h3><a href="https://github.com/arunchavan143/cloud-pentesting-journey">Cloud Pentesting Journey ↗</a></h3><p>My AWS lab notebook. Follow an IAM role assumption or see how I use JMESPath to pull useful fields from EC2 responses.</p><p><code>AWS CLI</code> <code>IAM</code> <code>JMESPath</code></p></td>
</tr>
</table>

[Browse all repositories ↗](https://github.com/arunchavan143?tab=repositories)

## Field notebook

**CTFs · [Top 9% on TryHackMe ↗](https://tryhackme.com/p/arunchavan077)**  
In one Linux lab, port 22 timed out, but OpenSSH was listening on 2222. In another session, FTP accepted my login and stalled on the directory listing. The second case sent me back to the distinction between FTP’s control and data connections.

**SOC · Windows logon investigation**  
I collected Windows Security events in Wazuh and grouped failed logons (event 4625) by source address. In Splunk, I work with Sysmon process, DNS, and network events to trace what a process did after it started.

<details>
<summary><strong>Penetration testing labs and tools</strong> · Web, API, network, Android, AWS</summary>

| Surface | What I work on |
| --- | --- |
| Web | Login and reset flows, session handling, injection, file handling, and business logic with Burp Suite, [DVWA](https://github.com/digininja/DVWA), and [Juice Shop](https://owasp.org/www-project-juice-shop/). |
| API | Object- and function-level authorization, JWT, OAuth, mass assignment, and rate limits with Postman and [crAPI](https://owasp.org/www-project-crapi/). |
| Network | Service identification and connection troubleshooting with Nmap and Wireshark in my Kali and VMware lab. |
| Android | InsecureShop manifest permissions, exported components, WebView certificate handling, and emulator traffic using JADX, APKTool, MobSF, ADB, and Burp. |
| AWS | IAM permissions, VPC boundaries, S3 access, and EBS snapshot sharing. Read my [IAM practical](https://github.com/arunchavan143/cloud-pentesting-journey/blob/main/episodes/03-iam-practical.md) and [EC2 notes](https://github.com/arunchavan143/cloud-pentesting-journey/blob/main/episodes/04-ec2-enumeration-part-1.md). |

**Other practice platforms** · [PortSwigger Academy](https://portswigger.net/web-security) · [Hack The Box](https://www.hackthebox.com/) · [Pwned Labs](https://pwnedlabs.io/)

</details>

## Experience

- **VAPT intern · ASDN Cybernetics** — Validated 12+ findings across three client applications during a 45-day web and API security internship.
- **Networking virtual intern · AICTE EduSkills × Zscaler** — Completed the ten-week internship with an Outstanding grade.
- **Responsible disclosure · Bugcrowd** — Reported a publicly listable Alibaba Cloud OSS bucket.
- **B.Tech in Cybersecurity** · Ajeenkya D Y Patil University, Pune.

<details>
<summary><strong>Training, additional builds, and supporting skills</strong></summary>

**Training and credentials** · CTIGA, CCEP, Oracle Cloud Infrastructure Foundations Associate, Cisco Junior Cybersecurity Analyst Career Path, Wallarm API Security, Microsoft Sentinel learning path, and SOC L1/L2 coursework on Udemy.

**Other security projects** · NeuralBreak for local LLM security evaluation, VAPT Workbench for finding and retest tracking, Cloud Recon Extension for identifying cloud storage references, and VAPT Command Center for lab reference.

**Engineering and analytics** · Python, Bash, JavaScript, Git, Docker, Linux, and WSL2. My retail analytics project uses SQL, Excel, Python, and Power BI to track revenue, profit, and margin.

**IT support** · Active Directory, Group Policy, Microsoft 365, DNS, DHCP, endpoint troubleshooting, and ticket documentation.

</details>

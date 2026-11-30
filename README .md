<h1 align="center">Hi, I'm Nachiket 👋</h1>

<h3 align="center">SOC Analyst in the Making — I build detection systems, then attack them to prove they work</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to-SOC%20internships-2EA44F?style=flat" alt="Open to SOC internships"/>
  <img src="https://img.shields.io/badge/Based%20in-Mumbai%2C%20India-555555?style=flat" alt="Based in Mumbai, India"/>
  <!-- LinkedIn badge: replace YOUR-LINKEDIN-ID, then delete the comment markers around the next line -->
  <!-- <a href="https://www.linkedin.com/in/YOUR-LINKEDIN-ID/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/></a> -->
</p>

---

## 🧑‍💻 About Me

I'm a final-year B.Tech Computer Science (Cyber Security) student at Ramrao Adik Institute of Technology, Navi Mumbai. The side of security I care about is **defence — spotting an attack on the wire or on a host, and responding before it spreads.**

The best way I've found to understand a detection tool is to rebuild it. For my major project, my mentor took away Zeek, Suricata, Slips and ELK, so we wrote our own IDS/IPS instead: packet capture, signature and anomaly engines, alert correlation, automatic blocking, and the dashboard.

My lab work is tested the same way every time: an isolated VM network, Kali on one side, the system under test on the other, and **real attack traffic in between** — not just reading about it.

---

## 🛠️ Tech Stack

#### Detection & Monitoring

![Snort](https://img.shields.io/badge/Snort-E2231A?style=flat&logo=snort&logoColor=white) ![Suricata](https://img.shields.io/badge/Suricata-EF7A2B?style=flat) ![Wazuh](https://img.shields.io/badge/Wazuh-3595F9?style=flat&logo=wazuh&logoColor=white) ![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat&logo=splunk&logoColor=white)

#### Attack Simulation & Analysis

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat&logo=kalilinux&logoColor=white) ![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=flat) ![tcpdump](https://img.shields.io/badge/tcpdump-2F4F4F?style=flat) ![Maltego](https://img.shields.io/badge/Maltego-1F2E51?style=flat)

#### Platforms & Infrastructure

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black) ![Ubuntu Server](https://img.shields.io/badge/Ubuntu%20Server-E95420?style=flat&logo=ubuntu&logoColor=white) ![VMware](https://img.shields.io/badge/VMware-607078?style=flat&logo=vmware&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![AWS EC2](https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat&logoColor=white) ![iptables](https://img.shields.io/badge/iptables-6E4C9E?style=flat) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

#### Security Concepts

`IDS / IPS` `Signature Detection` `Anomaly Detection` `Alert Correlation` `Threat Scoring` `Automated Response` `File Integrity Monitoring` `Rootkit Detection` `Threat Intelligence` `OSINT` `Threat Modeling`

---

## 🚀 Featured Projects

### 🛡️ Network Detection & Threat Analysis System

**An intrusion detection and prevention system built from scratch — no off-the-shelf engine**

Six modules, all written by us, each replacing a tool we weren't allowed to use: a packet capture and flow logger (instead of Zeek), a signature engine (instead of Suricata), an anomaly engine (instead of Slips), an alert-correlation layer that gives every source IP a **threat score**, an **auto-response** layer that blocks the attacker with iptables once the score crosses a threshold and unblocks as it decays, and our own live dashboard (instead of ELK).

Demoed end to end in the lab: Kali attacks, the system detects, scores, blocks and later releases the attacker — all visible live on the dashboard.

`Linux` `Packet Capture` `Threat Scoring` `iptables` `Kali Linux` `VMware`

Based on: [Ensemble Defense System — Alharbi & Khan (arXiv:2401.03491)](https://arxiv.org/abs/2401.03491) · 🔒 Code private until final evaluation
<!-- When you make the repo public, replace "🔒 Code private until final evaluation" with: [Repo](https://github.com/nachiketsg5535-star/cn-idps-ti-linux) -->

*Lab builds and team work:*

<table>
<tr>
<td width="50%" valign="top">

### 🧱 Wazuh + Snort IDPS

**Layered network + host defence lab**

Three VMs (Windows, Ubuntu, Kali) on an isolated network. Snort catches pings, SYN/XMAS scans and ping sweeps with custom rules, then switches to inline IPS through NFQUEUE and drops the attacker's traffic. Wazuh adds file integrity monitoring, rootkit checks and Windows event logs under one manager.

`Snort` `Wazuh` `NFQUEUE` `iptables` `Bash`

[Repo](https://github.com/nachiketsg5535-star/wazuh-snort-idps)

</td>
<td width="50%" valign="top">

### 🔐 FFT Image Encryption

**Team project · frequency-domain encryption**

Encrypts an image by scrambling the magnitude and phase spectra of its Fast Fourier Transform, then reverses the process to recover the original.

`Python` `FFT` `Image Processing`

[Repo](https://github.com/gracesonjogy-del/Image-Encryption-and-Decryption-using-FFT) (teammate's account)

</td>
</tr>
</table>

<!--
## 📄 Publications
Uncomment this section and fill it in:
- **PAPER TITLE** — Journal / Conference name, Year · [Link](https://example.com)
-->

---

## 🌱 Currently Exploring

- SOC analyst workflows — alert triage and investigation
- SIEM and log analysis with Splunk
- Networking fundamentals — OSI model, TCP/IP, packet-level analysis
- The Linux command line, from the ground up (TryHackMe)

---

## 🎯 Current Goals

- Land a SOC analyst internship
- Present the IDS/IPS at its final review, then open-source it
- Turn my Snort, Wazuh, Splunk and threat-intel lab work into public write-ups
- Keep testing every detection against real attack traffic

<!--
---

## 📫 Connect with Me

Uncomment this section once you've added your links:
- 💼 [LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN-ID/)
- 🎯 [TryHackMe](https://tryhackme.com/p/YOUR-THM-USERNAME)
-->

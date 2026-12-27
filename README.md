# Hi, I'm Arrush 👋

**B.Tech Information Technology** student (AKGEC Ghaziabad, 2025–2029) focused on **Cybersecurity (VAPT & SOC)**, with **applied AI (LLM agents)** and **backend/cloud systems** on the side.

I've built things that actually run (complaint-monitoring dashboards, multi-agent LLM pipelines, an AI recon agent), and now I break them too: my first authorized black-box web pentest found **4 vulnerabilities, 2 of them Critical**.

🎯 **Looking for:** a remote cybersecurity internship in VAPT, SOC, information security or GRC.

---

## 🚀 What I'm Building Right Now

| Project | What it is | Stack |
|---|---|---|
| **LLM Recon Agent** | Automates pentest phases 1–2 (recon + scanning) with an LLM agent that calls real tools through tool-calling and picks its next scan from earlier findings. Runs end to end on lab targets; showcased at Project Showcase 3.0 (Bennett University × Xebia, Global AI Summit 2026) | Python, Gemini API, `nuclei` |
| **LinkSentinel** (HackDefend'26) | "Check before you click": a mobile link and QR checker that gives a SAFE / SUSPICIOUS / HIGH RISK verdict, built around common phishing warning signs. National mobile-security hackathon by ISEA / MeitY; finale Feb 2027 | Phishing analysis, mobile security |
| [**Recon Automation Dashboard**](https://github.com/iamarrushvirsingh-ops/Recon-automation-dashboard) | A dashboard that automates my recon steps and helps me through PortSwigger Academy labs | Python |
| [**Security Writeups**](https://github.com/iamarrushvirsingh-ops/Security-Writeups) | Writeups for TryHackMe rooms (Pre-Security, Advent of Cyber 2026), CTFs and challenges | Markdown |
| [**Security Blog**](https://github.com/iamarrushvirsingh-ops/blog-post-website) | Dynamic blog for weekly AI-and-security updates, pentest writeups and research notes, with an admin publishing portal | Python, Flask |

## ✅ Completed

| Project | What it is | Stack |
|---|---|---|
| [**MediRoza Black-Box Web Pentest**](https://github.com/iamarrushvirsingh-ops/NETWORKWALKS-B084-WK4-Real-pentest-report) | Authorized, VDP-style pentest of a hospital website: SQL-injection login bypass, database backup exposed via `robots.txt`, weak passwords on patient PDF reports, patient login over plain HTTP. Each scored with CVSS v3.1 (9.8, 9.1, 7.5, 6.5) in a public report | Burp Suite, Nmap, Subfinder, httpx, WhatWeb, wafw00f |
| **Complaint Hub** (Smart India Hackathon) | AICTE complaint-monitoring dashboard: case lifecycle, overlap detection, deadline alerts, CSV reporting | Flask, SQLite, Flask-Login, Chart.js, pandas, APScheduler |
| **PreClass** | Just-in-Time Learning Engine: turns a dense lecture PDF into a 3-card prep brief in ~1.5s using 3 parallel AI agents | Python, Streamlit, pypdf, Gemini API, ThreadPoolExecutor |
| [**Portfolio Site**](https://iamarrushvirsingh-ops.github.io/Portfolio-site/) | Interactive pixel-art portfolio: click around my room. Live on GitHub Pages | HTML, CSS, JavaScript |

**NetworkWalks lab reports:**
[Lab setup](https://github.com/iamarrushvirsingh-ops/NETWORKWALKS-B084-WK1-PM1-CYBERSECURITY-LAB-SETUP) ·
[Pentesting report](https://github.com/iamarrushvirsingh-ops/NETWORKWALKS-B084-WK2-Pentesting-report) ·
[Password cracking with John the Ripper](https://github.com/iamarrushvirsingh-ops/NETWORKWALKS-B084-WK3-Password-cracking-using-JTR) ·
[Black-box web pentest](https://github.com/iamarrushvirsingh-ops/NETWORKWALKS-B084-WK4-Real-pentest-report)

---

## 💼 Experience

| Role | Where | When |
|---|---|---|
| **Founder & Cybersecurity Analyst** | [Software on Service](https://soslab.tech/), AKGEC's technical society | Aug 2026 – present |
| **Cybersecurity Analyst Intern** | NetworkWalks (remote) | Oct 2026 – Dec 2026 |
| **Training Associate, Cybersecurity** | Tech Unique Academy (remote) | Sep 2026 – Dec 2026 |

---

## 🧰 Tech Stack

### Languages & Backend (vibe-coder)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

| Skill | Level | Notes |
|---|---|---|
| **Python** | Intermediate | Primary language: security automation, backends, data handling |
| **Flask** | Intermediate | Full apps: auth, ORM models, templating, scheduled jobs, reporting |
| **SQLite / SQL** | Working | Relational schema design for a multi-entity case-tracking system |
| **Bash scripting** | Basic | Automating recon and lab tasks |
| **Jinja2 + Bootstrap** | Working | Server-rendered UI, custom theming |
| **FastAPI** | Learning | Chosen backend for the PreClass scale-up |
| **JavaScript / Next.js** | Learning | Comfortable consuming libraries like Chart.js; building out from there |

### AI & LLM Engineering

![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

- **Tool-calling security agents:** an LLM recon agent that runs real tools like `nuclei` and re-plans from each result
- **Multi-agent orchestration:** parallel agents via `ThreadPoolExecutor`, cutting end-to-end latency from >60s to ~1.5s
- **Prompt-injection testing:** basic hands-on attacks on LLM apps
- **Local & hosted inference:** Ollama (llama3.2), Hugging Face Inference, Google Gemini SDK
- **Practical constraints I've hit and solved:** context truncation, token-cost caching, latency-driven architecture, secrets handling from day one

### Cloud & Infrastructure

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

| Skill | Level | Notes |
|---|---|---|
| **AWS IoT Core, Greengrass, Lambda, DynamoDB** | Practical | Applied in building drone backend systems |
| **Docker** | Basic | |
| **Git & GitHub** | Basic | |
| **Deployment platforms** (GitHub Pages, Vercel, Render, Supabase) | Learning | Portfolio live on GitHub Pages; free-tier stack for current projects |

---

## 🔐 Cybersecurity

![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)

**Recently completed:** Cybersecurity Analyst internship at **NetworkWalks** (weekly hands-on offensive-security modules, ending in an authorized black-box web pentest) and Training Associate, Cybersecurity at **Tech Unique Academy** (an open webinar on phishing and account takeover with live demos, plus DVWA and OWASP Juice Shop labs for learners).

### Established

| Skill | Level |
|---|---|
| **Black-box web pentesting** | Hands-on: 4 findings (2 Critical) in an authorized engagement |
| **OAuth 2.0 & OpenID Connect** | Solid: mechanics, vulnerabilities and exploitation |
| **SQL Injection (SQLi)** | Hands-on |
| **Cross-site scripting (XSS)** | Hands-on |
| **IDOR / BOLA & API testing** | Hands-on |
| **Recon & attack-surface mapping** (Nmap, Subfinder, httpx, WhatWeb, wafw00f, DNSRecon) | Hands-on |
| **Vulnerability reporting** (CVSS v3.1) | Hands-on |
| **Password cracking** (John the Ripper CLI + Johnny, Hydra) | Working |
| **TryHackMe** | Top 15% globally; Pre-Security path completed |
| **Automation in hacking** | Practical experience |
| **Debian Linux** | Practical and functional understanding (basic) |
| **LLM jailbreaking / prompt attacks** | Basic hands-on experience |

### Actively Learning 📚

- **SOC skills:** Wireshark, Windows event logs and SIEM
- **Front-channel exploits** (JWT, CORS): concepts and exploitation paths
- **TryHackMe Cyber Security 101** and **Advent of Cyber 2026**
- **Bug bounty:** starting January 2027

### 🎤 Talks & Achievements

- **Speaker, null Delhi chapter:** "OAuth 2.0 Misconfigurations and Vulnerabilities"
- **Selected:** Anthropic's Cyber Verification Program (CVP)
- **Showcased:** LLM Recon Agent at Project Showcase 3.0 (Bennett University × Xebia, Global AI Summit 2026)
- **Hackathons:** Smart India Hackathon 2026 (selected in the college internal round), HackDefend'26 (LinkSentinel)
- **Workshop:** Ethical Hacking & Cybersecurity, World Techcon at IIT Kanpur

---

## 🖥️ Networking, Infrastructure & DevOps

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Linux Mint](https://img.shields.io/badge/Linux_Mint-87CF3E?style=for-the-badge&logo=linuxmint&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

| Skill | Level |
|---|---|
| **Linux** (Kali, Linux Mint as daily driver) | Intermediate |
| **Networking** (TCP/IP, OSI model, DNS, HTTP/S, ports, ARP, DHCP, firewalls, VPNs) | Good |
| **Windows CLI** | Basic |
| **PowerShell** | Basic |
| **Lab setup** (Metasploitable, DVWA, OWASP Juice Shop) | Working |

---

## 🔌 IoT, Hardware & Prototyping

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)

- **Microcontrollers:** Arduino Uno, Arduino Nano, ESP32, Raspberry Pi Pico
- **Components:** IR sensors, 7-segment displays, NRF24L01 transceivers
- **Design & Prototyping:** TinkerCAD for 3D-printing design and basic R&D board design

---

## 📊 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=iamarrushvirsingh-ops&show_icons=true&theme=tokyonight)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=iamarrushvirsingh-ops&layout=compact&theme=tokyonight)

---

## 📫 Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=for-the-badge&logo=githubpages&logoColor=white)](https://iamarrushvirsingh-ops.github.io/Portfolio-site/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arrushvirsingh/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:iamarrushvirsingh@gmail.com)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/iamarrushvirsingh)

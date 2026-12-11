<!-- ========================================================================= -->
<!--  ANJALI LALJI PAL — DEFENSIVE CYBERSECURITY & SOC GITHUB PROFILE README   -->
<!-- ========================================================================= -->

<div align="center">

<!-- Cozy Pixel-Art Female SOC Desk Bento Dashboard -->
<table width="100%">
  <tr>
    <td width="63%" valign="top" align="center">
      <img
        src="./assets/soc-desk-female.jpg"
        alt="Anjali Lalji Pal — Cozy Pixel-Art Female SOC Analyst Desk Setup"
        width="100%"
      />
      <br />
      <img
        src="./assets/soc-contrib-bar.svg"
        alt="SOC Telemetry &amp; Build Activity Grid"
        width="100%"
      />
    </td>
    <td width="37%" valign="top" align="center">
      <img
        src="./assets/soc-bento-right.svg"
        alt="Virar / Mumbai SOC Status, Recent Activity, and Core Stack"
        width="100%"
      />
    </td>
  </tr>
</table>

<!-- Multi-Line Animated Typing Intro -->
<a href="https://github.com/anjali-pal-26">
  <img
    src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2600&pause=900&color=34D399&center=true&vCenter=true&multiline=true&repeat=true&width=760&height=100&lines=%F0%9F%9B%A1%EF%B8%8F+Anjali+Lalji+Pal+%E2%80%A2+Aspiring+SOC+Analyst+%26+Defensive+Security;%F0%9F%94%8D+Splunk+%E2%80%A2+Wireshark+%E2%80%A2+Linux+%E2%80%A2+Python+%E2%80%A2+FastAPI;%F0%9F%A7%AA+Builder+of+PhishLab+%E2%80%A2+IntegrityLab+%E2%80%A2+Hookwise"
    alt="Animated SOC Analyst Intro"
  />
</a>

<br />

<!-- Live Status & Quick-Connect Badges -->
[![SOC Internships](https://img.shields.io/badge/SOC_Internships-Open_to_Work-10B981?style=for-the-badge&logo=shield&logoColor=white)](#-lets-connect)
[![SC-200](https://img.shields.io/badge/Microsoft_SC--200-In_Process-F59E0B?style=for-the-badge&logo=microsoft&logoColor=white)](#-interactive-profile-explorer)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anjali-pal-423503260/)
[![Email](https://img.shields.io/badge/Email-anjaliipal26%40gmail.com-111115?style=for-the-badge&logo=gmail&logoColor=34D399)](mailto:anjaliipal26@gmail.com)

</div>

---

## `$ whoami --role defensive-security`

Hi, I'm **Anjali Lalji Pal** — an **MCA student** and **aspiring SOC Analyst** focused on **defensive cybersecurity, log analysis, and threat detection**.

I combine three foundations that matter in modern Security Operations:
- **Core Systems & Networking:** Grounded in a **B.Sc. in Computer Science (8.62 CGPA)** and ongoing **Master of Computer Applications (MCA)**.
- **Automation-First Triage:** Hands-on experience designing rule-based software workflows with **UiPath Studio** and scripting detection pipelines in **Python**.
- **Defensive Tooling:** Actively building practical blue-team readiness with **Splunk**, **Wireshark**, **Linux**, and **vulnerability scanning**.
- **Hands-On Security Builds:** Shipped three end-to-end defensive projects covering **phishing detection** (PhishLab), **file integrity monitoring** (IntegrityLab), and **security-awareness training** (Hookwise).

```yaml
sys://analyst/anjali_pal.yml
──────────────────────────────────────────────────────────
role_target     : "Entry-Level SOC Analyst / Defensive Security Intern"
siem_and_pcap   : ["Splunk", "Wireshark", "Linux", "Log Analysis"]
security_focus  : ["Threat Detection", "Phishing Triage", "File Integrity Monitoring", "Security Awareness"]
featured_builds :
  - "PhishLab     → Phishing email detection  (Python • Flask • IMAP • SQLite)"
  - "IntegrityLab → File integrity monitoring (Python • Flask • Watchdog • SQLite)"
  - "Hookwise     → Phishing awareness sim    (React • FastAPI • JWT • Docker)"
cert_track      : "Microsoft Certified: Security Operations Analyst Associate (In Process)"
location        : "Virar / Mumbai, India"
```

---

## Interactive Profile Explorer

> Click any section below to expand details directly on GitHub.

<details open>
<summary><strong>⚡ [EXPANDED] Tier-1 SOC Investigation &amp; Triage Approach</strong></summary>
<br />

```text
  ┌─────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐
  │ 01. INGEST & WATCH  │ ──▶ │ 02. INSPECT TRAFFIC │ ──▶ │ 03. SCORE & VERIFY  │ ──▶ │ 04. AUTOMATE TRIAGE │
  │ Splunk / Linux Logs │     │ Wireshark & Headers │     │ Risk Score & IOCs   │     │ Python / Flask / RPA│
  └─────────────────────┘     └─────────────────────┘     └─────────────────────┘     └─────────────────────┘
```

- **Log & Alert Analysis:** Practicing structured triage using SIEM concepts and Linux diagnostics to separate benign noise from actionable security events.
- **Packet & Email Inspection:** Examining suspicious network behavior in Wireshark and email phishing signals via automated IMAP scanning.
- **Host Integrity Checks:** Baselining files with SHA-256 and flagging added, modified, or deleted files as severity-rated alerts — the same idea behind Wazuh/OSSEC syscheck and Tripwire.

</details>

<details>
<summary><strong>🛡️ Defensive Project 01 — PhishLab: Real-Time Email Phishing Detector</strong></summary>
<br />

- **Goal:** Eliminate manual delay when triaging incoming suspicious emails.
- **Pipeline:** `IMAP Inbox Monitor` → `Python Analyzer & Risk Scorer` → `SQLite Telemetry Store` → `Live Flask Dashboard`
- **Capabilities:**
  - Monitors folders and IMAP inboxes continuously in real time.
  - Persists structured scan results inside **SQLite**.
  - Surfaces risk scores and high-risk phishing alerts on a live **Flask + JavaScript** interface.

</details>

<details>
<summary><strong>🔐 Defensive Project 02 — IntegrityLab: File Integrity Monitoring (FIM) Tool</strong></summary>
<br />

- **Goal:** Detect tampering on a host the way attackers usually leave traces — by changing files.
- **Pipeline:** `Trusted Baseline (SHA-256)` → `Re-Scan / Real-Time Watchdog` → `Diff: Added · Modified · Deleted` → `Severity-Rated Alerts in SQLite` → `Flask Web Dashboard`
- **Capabilities:**
  - Fingerprints every file in a monitored folder and stores the trusted state as a baseline.
  - Watches folders in real time with **Watchdog** and raises severity-rated alerts (e.g. new `.exe` / `.ps1` files, `hosts` file edits, Startup-folder persistence).
  - Includes an attack-simulation demo, a **MITRE ATT&CK** mapping, and a **pytest** test suite.
- **Repo:** [anjali-pal-26/IntegrityLab](https://github.com/anjali-pal-26/IntegrityLab)

</details>

<details>
<summary><strong>🎣 Defensive Project 03 — Hookwise: Phishing Awareness Simulator</strong></summary>
<br />

- **Goal:** Train people to recognise phishing by practising in a safe, realistic inbox.
- **Architecture:** `React + Vite Frontend` → `FastAPI REST API (JWT Auth)` → `SQLAlchemy + SQLite` → `Docker-ready Deployment`
- **Capabilities:**
  - Simulated inbox mixing phishing and genuine emails across 12 attack types (credential harvesting, BEC / CEO fraud, invoice fraud, MFA fatigue, and more).
  - Link-hover inspection, harmless fake landing pages, and a clue-by-clue **debrief** after every decision.
  - Gamified scoring with levels, badges, a personal risk score, and a leaderboard; **admin analytics** for report, click, and data-submission rates.
  - Ethical by design — fictional brands only, and nothing a learner types is ever stored.
- **Repo:** [anjali-pal-26/phishing-awarness-simulator](https://github.com/anjali-pal-26/phishing-awarness-simulator)

</details>

<details>
<summary><strong>📜 Certifications &amp; Cyber Job Simulations (5 Credentials)</strong></summary>
<br />

| Credential / Simulation | Issuer | Status / Year |
| :--- | :--- | :---: |
| **Microsoft Certified: Security Operations Analyst Associate** | Microsoft | `In Process` |
| **Deloitte – Cyber Job Simulation** | Forage | `2026` |
| **Internet Crime and Cyber Crime** | NPTEL | `2026` |
| **Certification in Robot Process Automation** | UiPath (FEAT SYSTEM) | `2024` |
| **Introduction to Prompt Engineering** | SkillUp | `2026` |

</details>

<details>
<summary><strong>🎓 Education &amp; Practical Experience</strong></summary>
<br />

- **Master of Computer Applications (MCA)** — *VIVA Institute of Technology, Virar (East)* (`Sept 2025 – Current`)
- **Robot Process Automation** — *Dahisar* (`Aug 2024 – Sep 2024`)
  - Focused on designing, building, and maintaining software robots that automate repetitive, rule-based tasks using **UiPath Studio**.
- **Bachelor of Science in Computer Science** — *Thakur Ramnarayan College Of Arts And Commerce* (`Aug 2022 – March 2025`) · **8.62 CGPA**

</details>

---

## Featured Projects

| Project | Domain | Description | Stack |
| :--- | :--- | :--- | :--- |
| **PhishLab** | `Defensive Security` | Real-time IMAP & folder email phishing scanner storing telemetry in SQLite with risk scores and high-risk alerts on a live Flask dashboard. | `Python` `Flask` `IMAP` `SQLite` `JavaScript` |
| **[IntegrityLab](https://github.com/anjali-pal-26/IntegrityLab)** | `Host Security / FIM` | File Integrity Monitoring tool that baselines files with SHA-256, watches folders in real time, and flags added, modified, or deleted files as severity-rated alerts on a web dashboard. | `Python` `Flask` `Watchdog` `SQLite` `Pytest` |
| **[Hookwise](https://github.com/anjali-pal-26/phishing-awarness-simulator)** | `Security Awareness` | Full-stack phishing awareness simulator with a realistic training inbox, safe fake landing pages, per-email debriefs, gamified risk scoring, and admin analytics. | `React` `FastAPI` `SQLAlchemy` `JWT` `Docker` |
| **MedCare** | `RBAC & Full-Stack` | Role-based healthcare management platform separating Admin, Doctor, and Patient workflows for records, appointments, and prescriptions. | `React.js` `Node.js` `Express.js` `Firebase` `MySQL` |
| **Speed & Plate Recognition** | `Computer Vision` | Automated monitoring pipeline that tracks vehicle speed and recognizes license plates using YOLO, OpenCV, and EasyOCR. | `Python` `YOLO` `OpenCV` `EasyOCR` |

---

## Security & Engineering Arsenal

<div align="center">

![SIEM Concepts](https://img.shields.io/badge/SIEM_Concepts-09090B?style=flat-square&logo=splunk&logoColor=34D399)
![Log Analysis](https://img.shields.io/badge/Log_Analysis-09090B?style=flat-square&logo=elasticstack&logoColor=34D399)
![Threat Detection](https://img.shields.io/badge/Threat_Detection-09090B?style=flat-square&logo=virustotal&logoColor=34D399)
![Network Security](https://img.shields.io/badge/Network_Security-09090B?style=flat-square&logo=wireshark&logoColor=34D399)
![Vulnerability Scanning](https://img.shields.io/badge/Vulnerability_Scanning-09090B?style=flat-square&logo=kalilinux&logoColor=34D399)
![File Integrity Monitoring](https://img.shields.io/badge/File_Integrity_Monitoring-09090B?style=flat-square&logo=letsencrypt&logoColor=34D399)
![Security Awareness](https://img.shields.io/badge/Security_Awareness-09090B?style=flat-square&logo=protonmail&logoColor=34D399)
![UiPath Studio](https://img.shields.io/badge/UiPath_Studio-09090B?style=flat-square&logo=uipath&logoColor=34D399)

<br /><br />

<a href="https://skillicons.dev">
  <img
    src="https://skillicons.dev/icons?i=linux,python,flask,fastapi,sqlite,js,java,react,vite,nodejs,express,mysql,mongodb,docker,github,vscode&theme=dark"
    alt="Tech stack icons: Linux, Python, Flask, FastAPI, SQLite, JavaScript, Java, React, Vite, Node.js, Express, MySQL, MongoDB, Docker, GitHub, VS Code"
  />
</a>

</div>

---

## Live GitHub Telemetry

<table width="100%">
  <tr>
    <td width="50%" align="center" valign="middle">
      <img
        src="https://streak-stats.demolab.com?user=anjali-pal-26&background=09090b&border=1f2937&ring=10b981&fire=34d399&currStreakLabel=34d399&sideLabels=d4d4d8&currStreakNum=f4f4f6&sideNums=f4f4f6&dates=a1a1aa"
        alt="Anjali's GitHub Streak"
        width="100%"
      />
    </td>
    <td width="50%" align="center" valign="middle">
      <img
        src="./assets/soc-stats-langs.svg"
        alt="Core Languages &amp; Security Stack"
        width="100%"
      />
    </td>
  </tr>
</table>

---

## 🤝 Let's Connect

<div align="center">

Actively seeking **Entry-Level SOC Analyst** & **Cybersecurity Internships**  
**Email:** [anjaliipal26@gmail.com](mailto:anjaliipal26@gmail.com) · **LinkedIn:** [anjali-pal-423503260](https://www.linkedin.com/in/anjali-pal-423503260/) · **GitHub:** [@anjali-pal-26](https://github.com/anjali-pal-26) · `+91 7448034783`

<br />

<img
  src="https://capsule-render.vercel.app/api?type=waving&color=0:10b981,45:064e3b,100:09090b&height=115&section=footer&animation=twinkling"
  alt="Footer Wave"
  width="100%"
/>

</div>

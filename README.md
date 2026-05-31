# 🛡️ Mostafa Faried — Cybersecurity Portfolio

<div align="center">

![Portfolio Banner](https://img.shields.io/badge/SOC%20Analyst-Blue%20Team-00e5ff?style=for-the-badge&logo=shield&logoColor=white)
![DFIR](https://img.shields.io/badge/DFIR-Specialist-7c3aed?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Available%20for%20Hire-00e676?style=for-the-badge)
![Version](https://img.shields.io/badge/Version-1.0.0-ff6b35?style=for-the-badge)

**A professional cybersecurity portfolio website built to showcase real-world SOC, DFIR, and Blue Team capabilities.**

[🌐 Live Site](https://github.com/Faried-8/mostafa-faried-cybersecurity-portfolio) · [💼 LinkedIn](https://www.linkedin.com/in/mostafa-faried-37420225b) · [📂 GitHub](https://github.com/Faried-8)

</div>

---

## 📋 Overview

This is the personal professional portfolio of **Mostafa Faried** — a Computer Science graduate and aspiring SOC Analyst with deep hands-on experience in:

- 🔍 **SOC Analysis** — Alert triage, IOC enrichment, SIEM operations across Splunk, QRadar, Sentinel, and Elastic
- 🔬 **DFIR** — EVTX analysis, timeline reconstruction, case management, and evidence documentation
- 🛡️ **Blue Team Operations** — Detection engineering, adversary simulation, Sysmon tuning, and threat hunting
- ⚡ **Incident Response** — Full IR lifecycle from detection through containment, eradication, and reporting
- 🏗️ **Security Platform Development** — Built and deployed two live enterprise-grade security platforms
- 🎓 **Certifications & Training** — 165-hour SOC Diploma (97%), EG-CERT-mentored bootcamp, NTI, LetsDefend

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎨 **Modern Cybersecurity UI** | Dark-mode cyberpunk design with cyan/orange accent palette |
| 📱 **Fully Responsive** | Mobile-first layout, works on all screen sizes |
| ⚡ **Smooth Animations** | Intersection Observer fade-ins, animated skill bars, blinking cursor |
| 🖥️ **Live SOC Terminal** | Simulated terminal widget with real alert types and MITRE TTPs |
| 🗂️ **Project Showcase** | Two flagship live platforms with feature breakdowns and preview strips |
| 🔬 **SOC Lab Diagram** | Full attack → detection chain visualization with infrastructure specs |
| 📊 **Skills Matrix** | 8 skill categories with 50+ technologies, color-coded by proficiency |
| 📜 **Career Timeline** | Chronological experience and training history |
| 📧 **Contact Section** | Direct email, phone, LinkedIn, and GitHub links |

---

## 🛠️ Technologies Used

### Frontend
- **HTML5** — Semantic markup, accessibility attributes, Open Graph / Twitter meta tags
- **CSS3** — CSS custom properties (design tokens), CSS Grid, Flexbox, `clamp()`, animations, `@media` queries
- **Vanilla JavaScript** — Intersection Observer API, scroll-based nav highlighting, animated stat bars

### Fonts & Assets
- [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono) — Terminal/monospace text
- [Rajdhani](https://fonts.google.com/specimen/Rajdhani) — Section headings
- [Exo 2](https://fonts.google.com/specimen/Exo+2) — Body copy

### Deployment
- Single-file `index.html` — zero build step, zero dependencies
- Deployable to GitHub Pages, Netlify, Vercel, or any static host in seconds

---

## 📸 Screenshots

> Add screenshots of the portfolio here after deployment.

```
screenshots/
├── hero-section.png          # Hero with SOC terminal widget
├── about-section.png         # About & skill bars
├── skills-section.png        # 8-category skills grid
├── projects-soc.png          # SOC Threat Detection Platform card
├── projects-dfir.png         # Sentinel DFIR Platform card
├── soc-lab.png               # SOC Home Lab architecture diagram
├── experience-section.png    # Career timeline
└── contact-section.png       # Contact grid
```

---

## 🚀 Installation & Local Development

No build tools or package managers required. This is a single-file static website.

### Option 1 — Open Directly
```bash
# Clone the repository
git clone https://github.com/Faried-8/mostafa-faried-cybersecurity-portfolio.git

# Navigate into the project
cd mostafa-faried-cybersecurity-portfolio

# Open in your default browser (Windows)
start index.html

# Open in your default browser (macOS)
open index.html

# Open in your default browser (Linux)
xdg-open index.html
```

### Option 2 — Local Dev Server (recommended for live reload)
```bash
# Using Python (built-in, no install needed)
python -m http.server 8080

# Then open: http://localhost:8080
```

```bash
# Using Node.js live-server
npx live-server --port=8080
```

### Option 3 — VS Code
Install the **Live Server** extension, right-click `index.html` → **Open with Live Server**.

---

## 📁 Project Structure

```
mostafa-faried-cybersecurity-portfolio/
│
├── index.html              # Main portfolio (single self-contained file)
│
├── README.md               # This file
├── LICENSE                 # MIT License
├── CONTRIBUTING.md         # Contribution guidelines
├── SECURITY.md             # Security policy & vulnerability reporting
├── .gitignore              # Git ignore rules
│
└── screenshots/            # (Optional) Add portfolio screenshots here
    └── .gitkeep
```

> **Note:** All CSS and JavaScript are embedded within `index.html` for maximum portability — no external dependencies beyond Google Fonts.

---

## 🏆 Featured Projects (Showcased in Portfolio)

### 1. SOC Threat Detection Platform
> **Live:** [soc-threat-detection-platform.vercel.app](https://soc-threat-detection-platform.vercel.app) | **Repo:** [GitHub](https://github.com/Faried-8/SOC-Threat-Detection-Platform)

Full-stack enterprise SOC simulation — React + FastAPI + PostgreSQL + WebSockets — deployed live on Vercel + Railway. Features real-time alert management, MITRE ATT&CK matrix (697 techniques), PCAP analysis, IOC tracking, attack simulation engine, and executive reporting.

### 2. Sentinel DFIR Platform
> **Live:** [sentinel-dfir.vercel.app](https://sentinel-dfir.vercel.app) | **Repo:** [GitHub](https://github.com/Faried-8/sentinel-dfir)

Digital Forensics & Incident Response workbench — EVTX file ingestion, Windows Event Log parsing, forensic timeline reconstruction, IOC bulk extraction, case management, MITRE ATT&CK mapping, and PDF report generation.

### 3. DVWA Security Lab + WAF Simulator
> **Repo:** [GitHub](https://github.com/Faried-8/DVWA_Lab)

OWASP Top 10 exploitation lab paired with a functional WAF (Flask + ModSecurity + OWASP CRS) to detect and block SQL Injection, XSS, CSRF, Command Injection, and File Upload attacks.

---

## 🔮 Future Improvements

- [ ] Add a **dark/light mode toggle**
- [ ] Implement a **mobile hamburger navigation menu**
- [ ] Add **scroll progress indicator**
- [ ] Integrate a **GitHub Activity / Contribution Graph** widget via API
- [ ] Add **real screenshot images** to project cards
- [ ] Create a **printable/PDF version** of the resume section
- [ ] Add **multilingual support** (Arabic / English)
- [ ] Implement **smooth page transitions** with the View Transitions API
- [ ] Add a **blog/writeups section** for CTF and threat hunt write-ups
- [ ] Connect a **contact form** (Formspree / EmailJS) for in-page submissions

---

## 📊 Repository Stats

![GitHub repo size](https://img.shields.io/github/repo-size/Faried-8/mostafa-faried-cybersecurity-portfolio?color=00e5ff)
![GitHub last commit](https://img.shields.io/github/last-commit/Faried-8/mostafa-faried-cybersecurity-portfolio?color=00e676)
![GitHub stars](https://img.shields.io/github/stars/Faried-8/mostafa-faried-cybersecurity-portfolio?color=ffb300)

---

## 👤 Author

**Mostafa Mohamed Faried**
SOC Analyst · DFIR Specialist · Blue Team Engineer

| Platform | Link |
|---|---|
| 📧 Email | [mostafafaried66@gmail.com](mailto:mostafafaried66@gmail.com) |
| 💼 LinkedIn | [linkedin.com/in/mostafa-faried-37420225b](https://www.linkedin.com/in/mostafa-faried-37420225b) |
| 🐙 GitHub | [github.com/Faried-8](https://github.com/Faried-8) |
| 📍 Location | Giza, Egypt · Open to Remote |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

> You are free to use this portfolio as inspiration or a template. If you do, a star ⭐ and attribution are appreciated!

---

<div align="center">

**Built with intent. Deployed with purpose. Every capability demonstrated here is real.**

⭐ Star this repo if you found it useful!

</div>

<div align="center">

# Hi, I'm Patrick Kurt O. Villamer 👋

**Full-Stack Software Engineer · Systems & Offline-First Architecture**

*BS-IT Candidate at **Ateneo de Naga University** (2023–2027) · Naga City, Philippines (UTC+8)*  
*Focused on high-consequence healthcare infrastructure, offline-first synchronization, and multi-tenant databases.*

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio.pkov.online)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/patrick-villamer-15267b36a)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:patrickkurtv@gmail.com)

</div>

---

## 📌 Flagship Systems & Engineering

### 🩸 [UNITE](https://portfolio.pkov.online) — *Co-Founder & Lead Developer* `(2025–Present)`
Regional health-tech startup in clinical collaboration with **Bicol Medical Center (BMC)**.
- Real-time inventory tracking for PRBC, FFP, platelets, and cryoprecipitate across 8 blood groups with shelf-life degradation counters.
- Strict institutional tenant isolation via engine-level **PostgreSQL Row-Level Security (RLS)** across multi-hospital schemas.
- Automated donor mobilization reducing dispatch latency from multi-hour phone trees to **under 45 seconds**.
- Offline-tolerant **React Native** field app for volunteer coordinators running community blood drives.

### 🏥 ap-silang — *Lead Full-Stack Developer* `(2025–2026)`
Capstone flagship: municipal maternal healthcare EMR PWA for rural health units and mountain barangays.
- Offline-first EMR PWA with a **Dexie.js (IndexedDB)** append-only outbox journal achieving deterministic local write latency **under 4 ms**.
- Priority-weighted sync reconciliation queue (`triage > prescriptions > vitals`) to resolve disconnected-state conflicts without server-roundtrip freezes.
- In-browser **Targeted Early Warning Score (TEWS)** triage CDSS computing maternal risk scores in **under 1 ms** offline.
- PIN-gated referral handover gateways compliant with Philippine **DOH 28-year** maternal record retention standards.

### ⛈️ [Rawi](https://github.com/temqest/Rawis) — *Creator & Lead Systems Engineer* `(2026)`
Regional storm & cascading utility outage intelligence map for **Region V (Bicol)** and **Naga City's 27 barangays**.
- Deterministic **cascading dependency engine** (`Power → Water Pumping & Telecom Backup`) in TypeScript, modeling wind/rain hazards, feeder exposure, and time-lagged cell/OLT battery exhaustion.
- Interactive **Storm Track Simulator** with custom typhoon waypoints, radial wind-field decay, live **"What-If" Mitigation** sliders, and **Crew Dispatch** grouping by electric coop & feeder.
- Idempotent **Open-Meteo** ingestion worker using canonical `SHA-256` payload hashing, `90-minute` freshness SLAs, and one-click **CSV / Markdown SitRep** exports.
- `60fps` **Mapbox GL JS** `feature-state` choropleth (with automatic SVG fallback), **PostGIS** spatial persistence, and Zod-validated **Gemini** operational briefings.

### ⚖️ RTC Clearance Express — *Lead Full-Stack Developer* `(2026)`
Civic tech prototype for the **Regional Trial Court, Hall of Justice, Iriga City**.
- Digitized counter filing with a 4-step citizen self-registration portal, reducing lobby intake from hours to **~3 minutes**.
- Real-time Clerk Workstation with QR verification and a live `8.5 × 13-inch` official court certificate preview & print engine.

---

## 💻 Tech Stack

<div align="center">

**Languages**  
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)

**Frontend & Mobile**  
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=next.js&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Backend & Databases**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_(RLS)-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)

**DevOps, Testing & Automation**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-17202C?style=flat-square&logo=cypress&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

</div>

---

## 🏆 Honors, Grants & Milestones

- 🥇 **1st Place Grand Champion** — SparkLAB Regional Startup Hackathon 2025 *(UNITE real-time blood allocation demo)*
- 🏆 **3rd Runner-Up** — DICT Philippine Startup Challenge (Region V) 2026 *(public health logistics innovation)*
- 💡 **Incubation Graduate & Fellow** — ADNU MAGIS Technology Business Incubator (TBI), 2025–2026
- 🏥 **Institutional Clinical Partner** — Bicol Medical Center (BMC) Transfusion Medicine Department, 2025–2026
- 💰 **PairUp Project Grantee** — Ateneo de Naga University Lideratos (2025) *(financing UNITE cloud infrastructure & BMC pilot)*

---

## 📊 GitHub Stats

<div align="center">

  <img src="https://github-stats-extended.vercel.app/api?username=temqest&show_icons=true&theme=github_dark&hide_border=true" height="170" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=temqest&layout=compact&theme=github_dark&hide_border=true" height="170" />

</div>

---

<div align="center">
<i>Building high-consequence, offline-first software that works when connectivity doesn't.</i>
</div>

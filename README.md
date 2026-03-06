# Altisec-360 | Cyber Watch Platform

A real-time Cyber Threat Intelligence dashboard for SOC teams.
Features IOC feeds, vulnerability tracking, sector risk analysis, threat actor monitoring, and dark web chatter intelligence.

---

## Prerequisites

Make sure you have the following installed on your laptop:

- **Node.js** (version 16 or higher) — https://nodejs.org
- **npm** (comes with Node.js)

To check if Node.js is already installed, open a terminal and run:
```
node --version
npm --version
```

---

## Installation & Running (3 steps)

### Step 1 — Navigate to the project folder

Open a terminal (Command Prompt / PowerShell on Windows, Terminal on Mac/Linux) and run:

```bash
cd altisec-360
```

### Step 2 — Install dependencies

```bash
npm install
```

This will download React and all required packages (~2 minutes).

### Step 3 — Start the app

```bash
npm start
```

The app will automatically open in your browser at:
**http://localhost:3000**

---

## Build for Production (optional)

To create an optimised production build:

```bash
npm run build
```

Then serve it locally:

```bash
npx serve -s build -l 3000
```

Or deploy the `build/` folder to any static hosting service:
- **Netlify** — drag & drop the `build/` folder at netlify.com
- **Vercel** — run `npx vercel` in the project root
- **Nginx / Apache** — copy `build/` to your web server root

---

## Connecting Real APIs

To replace mock data with live threat intelligence, add your API keys in `src/App.jsx`:

| Platform        | API Endpoint                                      | Key Location         |
|-----------------|---------------------------------------------------|----------------------|
| VirusTotal      | `https://www.virustotal.com/api/v3/`              | `x-apikey` header    |
| AbuseIPDB       | `https://api.abuseipdb.com/api/v2/check`          | `Key` header         |
| IPVoid          | `https://www.ipvoid.com/api/`                     | Query param `key`    |
| Cisco Talos     | `https://talosintelligence.com/feeds/`            | No key required      |

---

## Project Structure

```
altisec-360/
├── public/
│   └── index.html        # HTML shell
├── src/
│   ├── index.js          # React entry point
│   └── App.jsx           # Full dashboard (all tabs + components)
├── package.json          # Dependencies & scripts
└── README.md             # This file
```

---

## Tabs Available

| Tab               | Description                                      |
|-------------------|--------------------------------------------------|
| Overview          | KPIs, global threat map, 24h activity timeline   |
| IOC Feeds         | Filterable IOC table from VT/AbuseIPDB/IPVoid/Talos |
| Vulnerabilities   | Active CVEs, MITRE ATT&CK, patch priority queue  |
| Sector Risk       | Risk scores by industry + attack vector breakdown |
| Threat Actors     | APT group tracking + actor profiles              |
| Dark Web          | Tor/Telegram/marketplace chatter + cred dumps    |

---

Built with React 18 · Orbitron + Share Tech Mono fonts · Canvas API animations

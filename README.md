<div align="center">

# Hi there, I'm Oleksii 👋
### Backend & Software Engineer | 4th-Year Software Engineering Student

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/oleksii-rachenko/)
[![Email](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:alexey.rachenko@gmail.com)

</div>

---

### 🚀 About Me

- 🎓 **Education:** 4th-year Software Engineering student at Taras Shevchenko National University of Kyiv (completed Junior Bachelor degree in 2024).
- 💻 **What I build:** Backend APIs (Node.js/NestJS), P2P networking & remote tools (Rust, Go), and async scrapers & automation (Python).
- 🧪 **Engineering Discipline:** Automated testing (>90% coverage), strict typing, modular design, and CI/CD pipelines.
- ⚡ **Current Interests:** Distributed backend systems, P2P networking, and real-time sync protocols.

---

### 🧰 Tech Stack

<div align="left">

**Languages & Core**  
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=rust,go,ts,js,nodejs,py,cpp" alt="Languages" />
</a>

**Backend Frameworks**  
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=nestjs,express,fastapi" alt="Frameworks" />
</a>

**Databases & Storage**  
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=postgres,sqlite,redis,mongodb,mysql" alt="Databases" />
</a>

**DevOps & Tooling**  
<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=docker,git,githubactions,linux,bash" alt="Tools" />
</a>

</div>

---

### 📌 Featured Projects

#### 🔗 [natmux](https://github.com/shed-crypto/natmux)
*Zero-config P2P remote desktop, multi-PTY terminal multiplexer, file manager & headless MCP agent toolset over encrypted QUIC.*
- **Multiplexed Transport:** Single encrypted `iroh` QUIC connection carrying prioritized streams (`P0–P3`) for input, video, Opus audio datagrams, PTY/exec, and BLAKE3-verified file transfer.
- **Adaptive Screen & Virtual Display:** Automatic switching between lossless `64×64` zstd tiles (`Crisp`) and 60 FPS H.264 (`Smooth`), Win32 Raw Input relative mouse, and 1-click Parsec VDD virtual monitors.
- **CLI, GUI & AI Agents:** Unified Rust CLI + Tauri 2 / WebGL2 desktop GUI (`UA`/`EN`), remote self-upgrade with rollback, and built-in stdio MCP server (`natmux mcp`).

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![QUIC](https://img.shields.io/badge/QUIC-iroh-purple?style=flat-square)
![Tauri](https://img.shields.io/badge/Tauri_2-FFC131?style=flat-square&logo=tauri&logoColor=black)
![H.264](https://img.shields.io/badge/Video-H.264_%2F_Crisp-blue?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-Agent_Ready-brightgreen?style=flat-square)

#### 🌐 [resona-mesh](https://github.com/shed-crypto/resona-mesh)
*Decentralized P2P audio streaming and mesh network engine with zero-server local autonomy. (Bachelor's Thesis @ KNU)*
- **Distributed Networking:** P2P mesh built with Go and libp2p, featuring mDNS local discovery, RFC 5389 STUN, and DCUtR UDP hole punching for seamless NAT traversal.
- **Resilient Streaming:** Range-based 256 KiB audio chunking, Ed25519 cryptographic content authentication, and embedded pure-Go SQLite with FTS5 search.
- **Single-Binary Delivery:** Zero-dependency standalone executable embedding the web UI via Go `//go:embed`.

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![libp2p](https://img.shields.io/badge/libp2p-Networking-blue?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-FTS5-003B57?style=flat-square&logo=sqlite&logoColor=white)
![P2P](https://img.shields.io/badge/P2P-Decentralized-brightgreen?style=flat-square)

---

#### 🤝 [Volunteer SOS Platform](https://github.com/shed-crypto/volunteer-api)
*Humanitarian coordination platform with real-time incident dispatching and offline-first mobile sync.*
- **Backend ([volunteer-api](https://github.com/shed-crypto/volunteer-api)):** Modular NestJS architecture, PostgreSQL with PostGIS, Prisma ORM, Socket.IO, JWT auth.
- **Mobile Client ([volunteer-mobile](https://github.com/shed-crypto/volunteer-mobile)):** React Native / Expo, offline-first local caching with WatermelonDB, Google Maps API.
- **Engineering:** Automated CI pipeline, containerized local environment, end-to-end type safety.

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Offline First](https://img.shields.io/badge/Offline--First-WatermelonDB-brightgreen?style=flat-square)

---

#### ⚡ [UA Power Outages Ecosystem](https://github.com/shed-crypto/ha-ua-outages)
*End-to-end open-source ecosystem for tracking Ukrainian power outage schedules in Home Assistant — from raw scraping to dashboard UI.*
- **Core Library ([dtek-blackout-client](https://github.com/shed-crypto/dtek-blackout-client)):** Lightweight PyPI async client (`aiohttp` + Pydantic v2) with optional Playwright WAF bypass and 90%+ test coverage.
- **HA Integration ([ha-ua-outages](https://github.com/shed-crypto/ha-ua-outages)):** Official HACS default store integration supporting DTEK & CEK with Config Flow UI, Calendar/Sensor entities, and translations.
- **Dashboard UI ([lovelace-ua-outages-card](https://github.com/shed-crypto/lovelace-ua-outages-card)):** Custom Lovelace cards (Daily & Weekly views) built with TypeScript, Lit Web Components, Rollup, and Vitest.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyPI](https://img.shields.io/badge/PyPI-v0.2.1-blue?style=flat-square&logo=pypi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Lit](https://img.shields.io/badge/Lit-Web_Components-324FFF?style=flat-square&logo=lit&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home_Assistant-Official_HACS-41BDF5?style=flat-square&logo=homeassistant&logoColor=white)
![Stars](https://img.shields.io/github/stars/shed-crypto/dtek-blackout-client?style=flat-square&label=Client%20Stars&color=yellow)

---

### 📊 GitHub Activity & Metrics

<div align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api?username=shed-crypto&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&hide_rank=true" alt="Oleksii's GitHub Stats" height="150" />
  <img src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=shed-crypto&layout=compact&theme=tokyonight&hide_border=true&hide=html,mermaid,css" alt="Top Languages" height="150" />
</div>

---

<div align="center">
  <sub>⚡ Constantly building, testing, and refining reliable software.</sub>
</div>

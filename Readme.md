
<h1 align="center">Hi 👋, I'm Imtiaz Uddin</h1>
<h3 align="center">Software Engineer · Backend · Distributed Systems · Applied AI</h3>

<p align="center">
  Self-taught engineer building web applications since 2013.<br/>
  I design, build, and scale production-grade backend systems, distributed infrastructure, and AI-powered applications.
</p>

<p align="center">
  <a href="mailto:iuashrafi@gmail.com"><img src="https://img.shields.io/badge/Email-iuashrafi@gmail.com-D14836?style=flat&logo=gmail&logoColor=white" /></a>
  <a href="https://linkedin.com/in/iuashrafi"><img src="https://img.shields.io/badge/LinkedIn-iuashrafi-0A66C2?style=flat&logo=linkedin&logoColor=white" /></a>
</p>

---

## 👨‍💻 About Me

- 🌱 Founding Engineer at **Figital Labs**, building AI products for enterprises and healthcare
- ⚡ Cut a critical API's P99 latency from 7-10s to ~50ms using Prometheus/Grafana, PostgreSQL indexing, and Redis caching
- 🎙️ Built voice-AI systems serving 100+ organisations and 20,000+ hospital staff
- 🧱 Built a distributed rate limiter (published on npm) and an LSM-tree key-value store from scratch
- 📚 Currently working on personal projects, DSA, and High-Level System Design
- 🏆 LeetCode Knight: 1,100+ problems solved, peak contest rating 1,874
- 📫 Reach me at **iuashrafi@gmail.com**. Happy to help if you need anything.

---

## 🧰 Skills

**Languages:** C++ · Java · JavaScript · TypeScript · Python · SQL

**Backend:** Node.js · NestJS · Express.js · FastAPI · REST APIs · PostgreSQL · MongoDB · Redis

**Frontend & Cloud:** React · Next.js · AWS (EC2, RDS, S3, ECS, Lambda) · Docker · Kubernetes · CI/CD · Linux

**AI Systems:** Generative AI · LLMs · RAG · Prompt Engineering · LangChain · LangGraph · Langfuse

**Architecture:** System Design (HLD) · Low-Level Design (LLD)

---

## 💼 Experience

### Founding Engineer · Figital Labs
*Jan 2025 – Present · Jaipur, India*

- **Noted AI (Voice Feedback Platform):** Delivered voice feedback collection for 100+ organisations, including large hospital chains, processing 5,000+ daily voice feedbacks by building the backend that orchestrates OpenAI, Gemini, and ElevenLabs APIs.
- Cut a critical API's P99 latency from 7-10s to ~50ms by using Prometheus/Grafana to find hotspots and adding PostgreSQL (RDS) indexes and Redis caching on a Dockerized ECS Fargate deployment, with APIs and workers deployed separately behind an ALB and supported by CI/CD.
- **WhatsApp Sales Chat Platform:** Supported ~150 daily conversions (25% of ~600 guest replies) for a restaurant chain's sales reps by building a Next.js and Node.js chat platform that converts call intents (group booking, inquiry, pricing, offers) into ~3,000 WhatsApp templates/day and routes guest replies to reps.
- Cut WhatsApp template failures from 31% to 5% and per-message cost by ~85% (INR 0.86 to ~INR 0.13) by migrating marketing templates to utility templates.
- **Call Analytics:** Automated analysis of 14K+ daily call records for a restaurant chain across three flows (international feedback, daily calls, and feedback analysis) by building LLM pipelines that extract call intent and feedback insights.
- **AI Guru (Voice Assessment Platform):** Built a real-time voice-AI agent that simulates patient-conflict scenarios to assess soft skills; the platform is now used by 20,000+ hospital staff.

### Software Engineer Intern · Cybermind Works
*Sep 2024 – Jan 2025 · Chennai, India*

- Built typo-tolerant, semantic search over applicant profiles and PDF resumes using Typesense.
- Automated applicant management by integrating Zoho Recruit, handling over 17,000 applicants, and implemented a subscription model using token-based access for employers.
- Built the backend for MoneyRush from scratch (admin tools for games, tournaments, notifications, prizes, ads); the app reached 10K+ downloads.
- Developed automated data extraction pipelines for flights and hotels, reducing manual workload by 90% and achieving 98% data accuracy across 60,000+ data rows from 12+ sources using Selenium and Python.

### Intern · Fallible
*Jun 2023 – Jul 2023*

- Developed automated data extraction pipelines for flights and hotels, reducing manual workload by 90% and achieving 98% data accuracy across 60,000+ data rows from 12+ sources using Selenium and Python.

---

## 🚀 Projects

### Organisation Projects (Figital Labs)

| Project | What it does | Stack |
|---|---|---|
| **NotedAI** | Production voice feedback platform with 300K+ processed conversations across 50+ branches; asynchronous processing pipeline achieving 99.9% success | Node.js, PostgreSQL, Redis, S3, SQS, Lambda, ECS Fargate, Gemini, React Native |
| **SLA Escalation Engine** | Multi-tenant escalation system that auto-raised and routed 65K+ issue tickets across 183 hospital departments, preventing duplicate breach alerts | Multi-tenancy, Atomic CAS, Concurrency Control |
| **WhatsApp Chat Platform** | Customer engagement platform processing ~3K WhatsApp templates/day and supporting ~150 daily sales conversions | Next.js, Node.js |
| **Call Analytics** | Automated analysis of 14K+ daily call records to extract customer intent and feedback insights | LLMs, AI Pipelines |
| **AI Guru** | Real-time voice-AI agent that simulates patient-conflict scenarios to assess soft skills; used by 20,000+ hospital staff | Voice AI, LLMs |

*Source code is private (company work).*

### Personal Projects

#### 🧪 LabScanners *(private repo)*
Skyscanner for lab tests and medicines. Compares prices across 10+ providers with real-time pricing based on pincode.

#### ⏱️ [rate-limiter](https://github.com/iuashrafi/rate-limiter) · TypeScript, Redis/Lua
Distributed rate-limiting library published on npm.
- 5 algorithms with pluggable in-memory and Redis backends
- Redis paths written as hand-written Lua scripts so each check is atomic across concurrent processes, avoiding the race conditions of a naive multi-command approach
- 100% test coverage (89 tests) using cross-backend parity testing; found and fixed 3 real concurrency/correctness bugs
- Ships with an Express middleware and a benchmark suite validating 6M+ ops/sec in-memory and 15K+ req/sec end-to-end

#### 🗄️ [KV Store](https://github.com/iuashrafi/kv-store) · Node.js
Single-node LSM-tree key-value store.
- WAL-backed durability (fsync per write, crash recovery on restart)
- Memtable-to-SSTable flushing
- Background compaction that merges and reclaims tombstoned data
- 17 automated tests

---

## 🕰️ Journey

| Year | Milestone |
|---|---|
| 2013 | Started programming with C++ |
| 2014 | First HTML, CSS, JS project: **Slambook**, hosted on a free server (000space.com) |
| Mar 2014 | First full-stack project: **Tutorsweb v1** (HTML, CSS, JS/jQuery, PHP, MySQL) |
| 2015 | **Walltub**, a wallpaper sharing site (HTML, CSS, Bootstrap) |
| 2016 | **Tutorsweb v2** (jQuery, AJAX, JSON, PHP, MySQL, polling) |
| 2017 | **Wordpond.in** (WordPress, PHP, WP plugins) |
| 2020-22 | Jadavpur University, BE Metallurgy |
| 2021-24 | BCA at IGNOU, with a full-time switch to software engineering |
| 2023 | Internship at Fallible |
| 2024 | Internship at Cybermind Works |
| 2025 | Founding Engineer at Figital Labs |

---

## 🎓 Education

- **Bachelor of Computer Applications (BCA)**, Indira Gandhi National Open University (IGNOU), New Delhi · Jul 2021 – Jun 2024
- **Bachelor of Engineering, Metallurgy**, Jadavpur University · 2020 – 2022

<p align="center">Open to interesting problems and good conversations. Email me anytime.</p>

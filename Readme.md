
<h1 align="center">Hi 👋, I'm Imtiaz Uddin</h1>
<h3 align="center">Software Engineer · Backend · Distributed Systems · Applied AI</h3>

<p align="center">
  Self-taught programmer building software since 2013.<br/>
  I enjoy building scalable backend systems, solving engineering problems, and exploring how things work under the hood.
</p>

<p align="center">
  <a href="mailto:iuashrafi@gmail.com"><img src="https://img.shields.io/badge/Email-iuashrafi@gmail.com-D14836?style=flat&logo=gmail&logoColor=white" /></a>
  <a href="https://linkedin.com/in/iuashrafi"><img src="https://img.shields.io/badge/LinkedIn-iuashrafi-0A66C2?style=flat&logo=linkedin&logoColor=white" /></a>
  <a href="https://leetcode.com/u/iuashrafi/"><img src="https://img.shields.io/badge/LeetCode-iuashrafi-FFA116?style=flat&logo=leetcode&logoColor=white" /></a>
</p>

---

## 👨‍💻 About Me

- 💼 Founding Software Engineer at **Figital Labs**, building AI-powered products for healthcare and hospitality.
- 🎙️ Built and scaled a voice feedback platform to 300K+ processed conversations across 50+ hospital and restaurant branches.
- ⚙️ Interested in backend engineering, distributed systems, database internals, and applied AI.
- 🧱 Built a distributed rate-limiting library (published on npm) and an LSM-tree key-value store from scratch.
- 📚 Currently exploring system design, working on personal projects, and solving algorithmic problems.
- 🏆 LeetCode Knight — 1,100+ problems solved, peak contest rating of 1,874.
- 📫 Reach me at **iuashrafi@gmail.com**. Always happy to discuss technology and interesting engineering problems.

---

## 🧰 Skills

**Languages:** C++ · Java · JavaScript · TypeScript · Python · SQL

**Backend:** Node.js · NestJS · Express.js · FastAPI · REST APIs · PostgreSQL · MongoDB · Redis

**Frontend & Cloud:** React · Next.js · React Native · AWS (EC2, RDS, S3, SQS, ECS, Lambda, ALB) · Docker · Kubernetes · CI/CD · Linux

**AI Systems:** Generative AI · LLMs · RAG · Prompt Engineering · LangChain · LangGraph · Langfuse

**Architecture:** System Design (HLD) · Low-Level Design (LLD)

---

## 💼 Experience

### Founding Software Engineer · Figital Labs
*Jan 2025 – Present · Jaipur, India*

- Built and scaled an AI-powered voice feedback platform to 300K+ processed conversations (~100x growth in 18 months) across 50+ hospital and restaurant branches, owning the backend, LLM pipeline, React Native app and dashboards end to end.

- Achieved 99.9% processing success by designing an asynchronous, queue-driven pipeline on AWS (S3 → SQS → Lambda) with bounded retries, error classification and per-queue dead-letter queues.

- Cut a critical API's P99 latency from 7–10s to ~50ms by profiling with Prometheus/Grafana and adding PostgreSQL (RDS) indexes and Redis caching. Deployed the API and workers as separate Dockerized ECS Fargate services.

- Reduced per-conversation LLM calls from 4–7 to 1 by replacing a multi-stage ElevenLabs + GPT-4.1 chain with a single audio-native Gemini call, and cut nursing-handover retries from 3.5% to 0 by moving extraction to schema-constrained decoding.

- Built a multi-tenant SLA escalation engine that automatically raised and routed 65K+ issue tickets across 180+ hospital departments, using atomic compare-and-set claims to prevent duplicate breach alerts across overlapping sweeps and replicas.

- Supported ~150 daily sales conversions by building a Next.js/Node.js WhatsApp platform that automates customer follow-ups based on call intents and routes replies to sales reps. Reduced template failures from 31% to 5% and per-message cost by ~85% by migrating to utility templates.

### Software Engineer Intern · Cybermind Works
*Sept 2024 – Jan 2025 · Chennai, India*

- Built typo-tolerant, semantic search over applicant profiles and PDF resumes using Typesense.

- Automated applicant management by integrating Zoho Recruit, handling over 17,000 applicants, and implemented a subscription model using token-based access for employers.

- Built the backend for MoneyRush from scratch, including admin tools for games, tournaments, notifications, prizes and ads. The app reached 10K+ downloads.


### Intern · Fallible
*Jun 2023 – Jul 2023*
- Developed automated data extraction pipelines for flights and hotels using Python and Selenium, processing 60K+ records across 12+ sources and reducing manual workload by 90%.

---

## 🚀 Projects

### Organisation Projects (Figital Labs)

| Project | Description | Technologies |
|---|---|---|
| **NotedAI** | AI-powered voice feedback platform with asynchronous audio processing, structured extraction, analytics dashboards and mobile applications. | Node.js, PostgreSQL, Redis, AWS, Gemini, React Native |
| **SLA Escalation Engine** | Multi-tenant issue tracking and escalation system with concurrency-safe alert processing. | Multi-tenancy, Atomic CAS, Concurrency Control |
| **WhatsApp Chat Platform** | Customer engagement platform that automates follow-ups based on call intents and connects customers with sales representatives. | Next.js, Node.js, WhatsApp APIs |
| **Call Analytics** | Automated call analysis pipelines that extract customer intent and feedback insights from 14K+ daily call records. | LLMs, AI Pipelines |
| **AI Guru(MVP)** | Real-time voice-AI agent that simulates patient-conflict scenarios to assess soft skills, used by 20,000+ hospital staff. | Voice AI, LLMs |

*Source code is private (company work).*

### Personal Projects

#### ⏱️ [rate-limiter](https://github.com/iuashrafi/rate-limiter) · TypeScript, Redis/Lua

A distributed rate-limiting library published on npm, built to explore rate-limiting algorithms, atomic operations and concurrency in distributed environments.

- Five rate-limiting algorithms with pluggable in-memory and Redis backends.
- Hand-written Lua scripts to ensure atomic Redis operations across concurrent processes.
- Cross-backend parity testing with 100% test coverage (89 tests), uncovering and fixing concurrency and correctness bugs.
- Express middleware for easy integration into existing applications.
- Benchmark suite achieving 6M+ ops/sec in-memory and 15K+ requests/sec end to end.

#### 🗄️ [KV Store](https://github.com/iuashrafi/kv-store) · Node.js

A single-node LSM-tree key-value store built from scratch to understand database storage engines and persistence mechanisms.

- Write-ahead logging (WAL) with fsync per write and crash recovery on restart.
- Memtable-to-SSTable flushing.
- Background compaction with tombstone reclamation.
- Validated with 17 automated tests.

#### 🧪 LabScanners *(private repository)*

A price comparison platform for lab tests and medicines — essentially Skyscanner for healthcare diagnostics.

- Compares prices across 10+ providers.
- Real-time pricing based on pincode.

---

## 🏆 Competitive Programming

- **LeetCode Knight**
- **1,100+** algorithmic problems solved.
- Peak contest rating: **1,874**.
- Interested in data structures, algorithms and problem-solving.

---

## 🕰️ My Programming Journey

I started programming in 2013 out of curiosity and gradually moved from building websites to working on backend systems, distributed infrastructure and AI-powered products.

| Year | Milestone |
|---|---|
| 2013 | Started programming with C++ |
| 2014 | Built **Slambook**, my first HTML, CSS and JavaScript project, hosted on a free server (000space.com) |
| Mar 2014 | Built **Tutorsweb v1**, my first full-stack project using HTML, CSS, JavaScript, jQuery, PHP and MySQL |
| 2015 | Built **Walltub**, a wallpaper-sharing website using HTML, CSS and Bootstrap |
| 2016 | Built **Tutorsweb v2** using jQuery, AJAX, JSON, PHP, MySQL and polling |
| 2017 | Built **Wordpond.in** using WordPress, PHP and WordPress plugins |
| 2020–2022 | Studied Metallurgical Engineering at Jadavpur University |
| 2021–2024 | Pursued BCA at IGNOU and transitioned fully into software engineering |
| 2023 | Internship at Fallible |
| 2024 | Software Engineer Intern at Cybermind Works |
| 2025 | Joined Figital Labs as a Founding Software Engineer |

---

## 🎓 Education

- **Bachelor of Computer Applications (BCA)** — Indira Gandhi National Open University (IGNOU), New Delhi · Jul 2021 – Jun 2024
- **Metallurgical Engineering (BE coursework)** — Jadavpur University · 2020 – 2022

---

<p align="center">
  I enjoy understanding how systems work, building things from scratch, and solving interesting engineering problems.
</p>

<p align="center">
  Open to interesting opportunities, collaborations, and good conversations.
</p>

<div align="center">

# Harshita Karnam
**Engineering Undergraduate · Full-Stack Developer · Reinforcement Learning Researcher**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/harshita-karnam-7b6072318)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-ten-fawn-90.vercel.app/)

</div>

---

## About Me

I'm a third-year B.Tech CSE student at **IIIT Sri City**, building production-grade full-stack applications and conducting research at the intersection of **reinforcement learning**, **computer vision**, and **large language models**.

I recently presented my work on **CLIP-guided reward shaping for RL** at **CVIP 2026, NIT Calicut**, and **SafeGAT**, an LLM-augmented Graph Attention RL framework for traffic signal control, is under peer review. I care deeply about writing clean, scalable code and translating complex systems into ideas that teams can act on.

---

## 🔬 Research

### Domain Gap in Vision-Language Reward Shaping — *Presented at CVIP 2026, NIT Calicut*
> A Systematic Study of CLIP-Guided RL in Synthetic Environments · Co-author and corresponding author

- Tests whether CLIP image-text similarity can replace a hand-written reward for Q-learning agents in MiniGrid and MiniWorld
- Finds no significant link between CLIP similarity and distance to the goal (r = 0.098, p = 0.595 over all 32 reachable states), so CLIP-guided agents never reach it
- A distance-reward control reaches **98.6% ± 0.8%** success over five seeds

📂 [`Bhuvithaandurthi/clip-rl-domain-gap`](https://github.com/Bhuvithaandurthi/clip-rl-domain-gap)

---

### SafeGAT — *Manuscript Under Review*
> LLM-augmented Graph Attention RL framework for adaptive traffic signal control

- Combines large language models with Graph Attention Networks to guide reinforcement learning policy
- Outperforms pure RL baselines on **unseen road topologies**, demonstrating strong generalisation
- Implemented with PyTorch, SUMO traffic simulator, and multi-agent RL techniques

📂 [`harshitak13/SafeGAT`](https://github.com/harshitak13/SafeGat)

---

### CTF-Vision — *Visual RL in a 3D Forest Capture-the-Flag Game*
> Which observations help a recurrent PPO agent most: pixels, detections or keypoint graphs?

- Compares a pixel CNN, object detection and a keypoint graph (GATv2 encoder) in a procedurally generated 3D forest
- Covers a four-stage curriculum up to 5v5, plus robustness to image perturbations with and without augmentation
- Diagnoses why PPO from scratch never learns the full 5v5 game, while imitating a path-planning oracle does

📂 [`harshitak13/forest-ctf-rl-cv`](https://github.com/harshitak13/forest-ctf-rl-cv)

---

## 🛠️ Tech Stack

| Domain | Technologies |
|---|---|
| **Languages** | Python, C, C++17, Go, JavaScript, TypeScript, HTML, CSS |
| **Web / Full-Stack** | React, Next.js, Node.js, Express, FastAPI, REST APIs, WebSockets, JWT, WebAuthn, PostgreSQL, Redis, MongoDB, Firebase, Supabase |
| **ML / RL** | PyTorch, OpenAI Gym, MiniGrid, SUMO, CLIP, Q-Learning, DQN, DDQN, PPO, CoLight, Multi-Agent RL |
| **Concepts** | Graph Attention Networks, LLM Integration, Model Context Protocol (MCP), Reward Shaping, Policy Gradient, RBAC |
| **Tools** | Git / GitHub, Docker, AWS, Vercel, Linux, VS Code |

---

## 🚀 Projects and Academic Work

### [Relay](https://relay-27m2.onrender.com) — Real-Time Collaboration for Student Clubs
`TypeScript` `Next.js` `Node.js` `PostgreSQL` `Redis` `WebSockets`

A live task board with presence, cursors, offline editing, and a "stuck map" showing who is blocking whom. The sync engine is written from scratch around an append-only operation log, with no CRDT or sync library. In a chaos test that killed the server owning an event, 0 of 3,333 edits were lost or duplicated.

📂 [`harshitak13/Relay`](https://github.com/harshitak13/Relay) · 🌐 [Live Demo](https://relay-27m2.onrender.com)

---

### [Twiggy](https://github.com/harshitak13/Twiggy) — Food Ordering for AI Assistants over MCP
`TypeScript` `Next.js` `Express` `PostgreSQL` `MCP`

A commerce API, a remote MCP server with per-user auth, and Genie, a streaming chat agent built on the same MCP tools. Diet, allergen, and budget rules are enforced by the server, so they hold whichever LLM is on the other end.

📂 [`harshitak13/Twiggy`](https://github.com/harshitak13/Twiggy)

---

### [Shaadi Sorted](https://github.com/harshitak13/WINTER-HACKS) — Wedding Seating Planner
`Python` `AWS Lambda` `Amazon Bedrock` `DynamoDB` `OR-Tools`

Built with Team CTRL_SHE for WeMakeDevs Winter Hacks 2026. Turns a pasted guest list and rules written in Hinglish into a seating plan solved with OR-Tools, then re-plans during the wedding while moving as few guests as possible. Includes a Hindi voice kiosk.

📂 [`harshitak13/WINTER-HACKS`](https://github.com/harshitak13/WINTER-HACKS)

---

### [Foxly](https://foxly-gilt.vercel.app) — Passkey-Based Authentication Platform
`TypeScript` `Next.js` `Express` `WebAuthn` `PostgreSQL` `Redis`

Passwordless sign-in and device management built on passkeys, with QR-based cross-device sign-in, adaptive risk scoring, multi-device approvals, and emergency recovery.

📂 [`harshitak13/Foxly`](https://github.com/harshitak13/Foxly) · 🌐 [Live Demo](https://foxly-gilt.vercel.app)

---

### [TrustLens](https://github.com/harshitak13/TrustLens) — Package Behaviour Scanner
`Python` `FastAPI` `Docker` `React`

Runs an npm or Python package in a locked-down, offline sandbox, records its network, file, environment, and process activity, and compares that with what its README claims. Re-runs under different conditions to catch hidden triggers.

📂 [`harshitak13/TrustLens`](https://github.com/harshitak13/TrustLens)

---

### [CostIQ](https://cost-iq-lovat.vercel.app/) — AI Spend Auditor
`TypeScript` `Next.js` `Supabase` `Anthropic Claude API`

A free AI spend auditor for startup founders and engineering managers. Input the AI tools your team pays for and get an instant breakdown of overspending, what to switch or downgrade, and exactly how much you could save monthly and annually. Client-side audit engine runs entirely in the browser — no server round-trip needed; Claude API is only invoked for the natural-language summary paragraph.

📂 [`harshitak13/CostIQ`](https://github.com/harshitak13/CostIQ) · 🌐 [Live Demo](https://cost-iq-lovat.vercel.app/)

---

### [Velora Market](https://velora-three-virid.vercel.app) — Multi-Vendor Marketplace
`TypeScript` `Next.js` `MongoDB` `JWT`

Full-stack marketplace platform with distinct buyer, seller, and admin dashboards. Features role-based authentication, MongoDB persistence, and a Next.js API backend with HTTP-only refresh cookies for secure session management.

📂 [`harshitak13/Velora`](https://github.com/harshitak13/Velora) · 🌐 [Live Demo](https://velora-three-virid.vercel.app)

---

### [Prowider](https://prowider-phi.vercel.app) — Lead Distribution System
`TypeScript` `Next.js 14` `MongoDB` `Server-Sent Events`

A micro-platform that receives service enquiries and automatically distributes them to up to 3 providers using a rule-based, concurrency-safe allocation algorithm. Uses optimistic locking on MongoDB cursors to correctly serialise concurrent leads without transactions, and delivers real-time dashboard updates over Server-Sent Events.

📂 [`harshitak13/Prowider---Lead-Distribution-System`](https://github.com/harshitak13/Prowider---Lead-Distribution-System) · 🌐 [Live Demo](https://prowider-phi.vercel.app)

---

### [CinePlex](https://cineplex-aupw.vercel.app) — Movie Discovery App
`React` `Firebase` `TMDB API`

A feature-rich film browser with trending content, genre search, trailer playback, personal watchlists, infinite scroll, and actor pages. Firebase Auth and Firestore handle user data and persistence.

📂 [`harshitak13/cineplex`](https://github.com/harshitak13/cineplex) · 🌐 [Live Demo](https://cineplex-aupw.vercel.app)

---

### [JG University Landing Page](https://jg-university-landing-page-rho.vercel.app) — UI Redesign
`Next.js 15` `Tailwind CSS` `TypeScript`

A modern redesign of JG University's website with a dark luxury academic theme — deep navy backgrounds, gold accents, Playfair Display headings, and animated canvas particles. Features a sticky navbar, marquee ticker, tabbed programmes section, and a multi-column editorial layout.

📂 [`harshitak13/JG_University_Landing_Page`](https://github.com/harshitak13/JG_University_Landing_Page) · 🌐 [Live Demo](https://jg-university-landing-page-rho.vercel.app)

---

### [Go Auth Service](https://github.com/harshitak13/GoLang_Backend) — JWT + RBAC Backend
`Go` `Standard Library only`

A minimal, production-structured Golang backend with JWT authentication and role-based access control. Built with zero external dependencies — PBKDF2-SHA256 password hashing, HS256 JWT signing, and a Go 1.22 ServeMux — all hand-rolled from the standard library. Includes 8 passing integration tests.

📂 [`harshitak13/GoLang_Backend`](https://github.com/harshitak13/GoLang_Backend)

---

### [RL Traffic Signal Control](https://github.com/harshitak13/RL-TSC) — Algorithm Benchmark
`PyTorch` `SUMO` `OpenAI Gym`

Benchmarked four RL algorithms — DQN, DDQN, PPO, and CoLight — on single and 4×4 multi-intersection grids. Evaluated across reward, queue length, and average travel time. DDQN and CoLight led across all metrics.

📂 [`harshitak13/RL-TSC`](https://github.com/harshitak13/RL-TSC)

---

### [DQN CartPole](https://github.com/harshitak13/DQN_Cartpole) — RL from Scratch in C++
`C++17` `No external libraries`

A Deep Q-Network implementation in pure C++17 with no ML frameworks. Hand-built components include a fully-connected neural net with He initialisation and backprop, an experience replay buffer, epsilon-greedy exploration, and target network syncing. Replicates the CartPole-v1 physics environment from scratch and consistently solves it (avg score 475+).

📂 [`harshitak13/DQN_Cartpole`](https://github.com/harshitak13/DQN_Cartpole)

---

### [CYK Parser Simulator](https://github.com/harshitak13/TOC_Class_Participation) — Theory of Computation
`HTML` `JavaScript`

An interactive web-based simulator for the CYK parsing algorithm. Features step-by-step DP table visualisation, automatic CNF conversion, and parse tree generation.

📂 [`harshitak13/TOC_Class_Participation`](https://github.com/harshitak13/TOC_Class_Participation)

---

## 🎓 Education 

**B.Tech — Computer Science & Engineering** *(2024 – 2028)*  
Indian Institute of Information Technology, Sri City, India

---

## 💼 Experience, Leadership and Achievements

**Full Stack Developer Intern** — Atomprix Technologies Pvt Ltd (Vahni AI) *(Jun 2026 – Jul 2026)*  
Collaborated with the core team on full-stack feature development, testing, and debugging for the Vahni AI product.

**Executive Committee Member** — E-Cell, IIIT Sri City *(Jun 2026 – May 2027)*

**Finalist** — Tally CodeBrewers (TCB), conducted by Tally

---

<div align="center">

*Open to research collaborations, internships, and interesting problems.*  
📬 harshita.karnam909@gmail.com

</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,50:1a1a2e,100:0d0d0d&height=150&section=header&text=Adityakeerti&fontSize=42&fontColor=c9a96e&fontAlignY=46&animation=fadeIn" width="100%" alt="Adityakeerti"/>

**AI/ML & Backend Engineer · Final-Year B.Tech CSE (AI/ML) @ Graphic Era Hill University**  
Dehradun, India · Open to entry-level AI/ML & Software Engineering roles

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-adityakeerti.vercel.app-c9a96e?style=flat-square&labelColor=0d0d0d)](https://adityakeerti.vercel.app/)
&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-in%2Fadityakeerti-0a66c2?style=flat-square&logo=linkedin&logoColor=white&labelColor=0d0d0d)](https://www.linkedin.com/in/adityakeerti/)
&nbsp;
[![Email](https://img.shields.io/badge/Email-adityacodes404%40gmail.com-c9a96e?style=flat-square&logo=gmail&logoColor=white&labelColor=0d0d0d)](mailto:adityacodes404@gmail.com)

</div>

---

## About

I build **AI/ML applications and the Python/TypeScript backends that ship them** — focused on reinforcement learning, agentic AI workflows, RAG pipelines, and reliable document extraction.

- **Currently building:** **HireSense Portal** *(Final-Year Project)* — explainable candidate ranking & recruitment intelligence portal *(private while in active development)*.
- **Core focus:** PyTorch · LangGraph · MCP · FastAPI · PostgreSQL/pgvector · TypeScript / React / Next.js
- **Education:** B.Tech CSE (AI/ML), Graphic Era Hill University, Dehradun (`2023 – Present`, CGPA `7.55/10`)

---

## Experience

**Software Engineering Intern (AI/ML) — Peerprep** &nbsp;·&nbsp; `Mar 2026 – May 2026`
- Built a marksheet extraction pipeline using **OpenCV**, fine-tuned **YOLOv8** (board detection), and **Table Transformer** (layout detection) across diverse school and college formats.
- Integrated structure-preserving OCR (**LLM Whisperer**) for complex layouts and multi-column tables.
- Delivered a **React** frontend and asynchronous **FastAPI / MySQL** backend processing documents in **~30 s end to end**.

---

## Featured Projects

### 1. [CitySense](https://github.com/Adityakeerti/CitySense) — Civic Root-Cause Diagnosis & Traffic Digital Twin
`Oct – Nov 2026` · Multi-agent AI · Reinforcement Learning · Simulation

- Multi-service platform that traces recurring civic complaints (potholes, damp walls, pressure drops, outages) back to their underlying infrastructure fault and owning department.
- **LangGraph** planner routes requests to specialist agents for complaint filing, emergency response, and **hybrid-RAG** retrieval (Hindi/English).
- Validated on two fault-injection simulations (synthetic city networks + 10-junction Dehradun traffic twin) with shockwave analysis and counterfactual replays: **89% top-cause accuracy** across 118 benchmark runs.
- **Double DQN** (built from scratch in NumPy) prioritizes inspections, reducing wasted repairs from **~45 to < 4 per episode**; a **PyTorch** RL agent optimizes traffic signals for **27% shorter average queues** than fixed-time signals *(all metrics from simulation)*.

`Python` `PyTorch` `NumPy` `LangGraph` `FastAPI` `PostgreSQL/pgvector` `llama.cpp` `React`

---

### 2. [Twiggy](https://github.com/Adityakeerti/Twiggy) — Safe AI Food Ordering over Remote MCP
`Dec 2026` · Model Context Protocol · AI Agents · Guardrails · *India AI Open (Round 2)*

- Exposes **120 restaurants and 3,000 dishes across 6 Indian cities** through a Commerce API, a remote **Streamable HTTP MCP server (`/mcp`)**, and a streaming **Genie** React agent UI consuming the same `/mcp` endpoint.
- Implements **8 typed Zod-validated MCP tools** with per-user Bearer auth and code-level guardrails, including single-use, expiring, cart-hash-bound confirmation IDs and high-value order checks (`> ₹2,000`).
- Ships with built-in `node:sqlite`, live SSE order-status tracking, `ARCHITECTURE.md`, automated tests, and eval contracts.

`TypeScript` `MCP` `Node.js` `React` `Tailwind CSS` `Zod` `SQLite` `Vitest`

---

### 3. [Anand Kosh](https://github.com/Adityakeerti/anand-kosh) — Clinical Records & Operations System
`Jul – Aug 2026` · Full-Stack · Healthcare · [Demo Video](https://drive.google.com/file/d/1H24JK3JeTRRvMnvjaV_V9Eo29FDj8buU/view?usp=sharing)

- Deployed for operators in a **government hospital department clinic** to manage **50+ patient records**, medical documents, reminders, and scheduling.
- Implements **RBAC** for administrators, medical staff, and clinical observers with granular permissions across records, uploads, reporting, and scheduling.
- Built on **Prisma + Neon PostgreSQL**, **Google Drive API** document archival, and full activity audit logging.

`TypeScript` `Next.js` `Prisma` `PostgreSQL (Neon)` `Google Drive API`

---

### 4. [Advanzia AutoLend](https://github.com/Adityakeerti/Credit_Limit_Adjust_RL) — RL Credit-Limit Optimization
`HackTheWinter Finalist` · Deep RL · Survival Analysis · [Live Demo](https://autocreditrl.vercel.app)

- Autonomous monthly credit-limit optimization coupling a **Dueling Double DQN** policy network with **Cox Proportional Hazards** survival modeling (`lifelines`) across **10,000+ synthetic borrower profiles**.
- Decoupled architecture with a **Spring Boot 4** banking core, **Apache Kafka** event bus, **FastAPI / PyTorch** quant service, and **React** dashboard.

`Python` `PyTorch` `Java` `Spring Boot` `FastAPI` `Kafka` `React` `Docker`

---

### Additional Projects

- **[CampusIntel](https://github.com/Adityakeerti/CampusIntel)** — Multi-service campus platform with a **LangGraph + FAISS** RAG assistant, marksheet correction workflow (YOLOv8 / Table Transformer / OCR), and camera-barcode library system. &nbsp;·&nbsp; [Live Site](https://campusintel-phase2.onrender.com/)
- **MariTHON Maritime SOF Extractor** *(repo private — adopted by IME)* — **1st Place, MariTHON National Hackathon**: maritime Statement of Facts (SOF) document extraction and laytime calculator.
- **[DOC-OC v2](https://github.com/Adityakeerti/DOC-OC-LLM)** — Offline local VLM marksheet extractor (**Gemma 4 E2B** on `llama.cpp` + GBNF constrained decoding, `27 s → 6.3 s` / page on a 6 GB RTX 4050, evaluated on 37 marksheets). &nbsp;·&nbsp; [Live Demo](https://doc-oc-llm.vercel.app/)
- **[Stillroom (fal-creative-agent)](https://github.com/Adityakeerti/fal-creative-agent)** — Conversational product-image generation and iterative editing agent with before/after comparison and run recovery.

---

## Achievements

- 🥇 **1st Place — MariTHON National Hackathon:** Built a Google Cloud Vertex AI pipeline extracting structured JSON from maritime documents, adopted by the **Integrated Maritime Exchange** for its production backend.
- 🏁 **Finalist — HackTheWinter National Hackathon:** RL credit-limit optimization (Dueling Double DQN + Cox Proportional Hazards) across 10,000+ synthetic borrower profiles.
- 🏛️ **Finalist — India Innovates 2026:** Reached the physical finale (**top 500 of 10,000+ teams**) at Bharat Mandapam, New Delhi.

---

## Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,java,c,ts,react,nextjs&theme=dark" height="40" alt="Languages and Frontend"/>
&nbsp;&nbsp;
<img src="https://skillicons.dev/icons?i=pytorch,sklearn,opencv,fastapi,postgres,mysql&theme=dark" height="40" alt="AI/ML and Backend"/>
&nbsp;&nbsp;
<img src="https://skillicons.dev/icons?i=prisma,gcp,docker,git,github&theme=dark" height="40" alt="Cloud and Tools"/>

</div>

---

## Contribution Activity

<div align="center">

<img src="https://streak-stats.demolab.com/?user=Adityakeerti&theme=dark&hide_border=true&background=0d0d0d&ring=c9a96e&fire=c9a96e&currStreakLabel=c9a96e&sideLabels=cccccc&dates=888888" height="165" alt="GitHub Streak"/>

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Adityakeerti&bg_color=0d0d0d&color=c9a96e&line=c9a96e&point=e8d5a8&area=true&hide_border=true&custom_title=Contribution+Activity" width="95%" alt="Contribution Activity Graph"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,100:1a1a2e&height=90&section=footer" width="100%" alt="Footer"/>

</div>

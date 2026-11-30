<h1 align="center">Hi, I'm lorendw7</h1>
<p align="center"><strong>I learn by building systems from first principles.</strong></p>
<p align="center">M.S. student &amp; Research Assistant at Kyushu University · Fukuoka, Japan · Expected graduation: March 2028</p>
<p align="center"><strong>2026 WANC Best Paper Award</strong> · CANDAR 2026</p>
<p align="center">
  <a href="https://lorendw7.github.io/">Portfolio</a> &nbsp; / &nbsp;
  <a href="https://lorendw7.github.io/#now">Current work</a> &nbsp; / &nbsp;
  <a href="https://lorendw7.github.io/#research">Research</a> &nbsp; / &nbsp;
  <a href="https://github.com/lorendw7?tab=repositories">Repositories</a>
</p>

---

I'm Shandong He, a Research Assistant in Ono Laboratory at Kyushu University's Research Institute for Information Technology. My current RA project, **[Kyudai LLM Context Bridge](https://github.com/lorendw7/kyudai-llm-context-bridge)**, studies context continuity when switching language models.

I move between storage engines, backend services, scientific computing, and local-first applications—usually by implementing the layer below the one I already understand. I care about explicit constraints, reproducible evidence, and documentation that says what is built **today**, not only what is planned.

I'm open to research collaboration now and interested in full-time software and AI engineering opportunities in Japan after graduation.

### On the workbench

| Project | What exists today | Next milestone |
| :--- | :--- | :--- |
| **[Kyudai LLM Context Bridge](https://github.com/lorendw7/kyudai-llm-context-bridge)** · RA research · [Project website](https://lorendw7.github.io/kyudai-llm-context-bridge/) | Go API with Bearer-token authentication, owner-scoped in-memory session endpoints (create, get, list), a model allowlist, and the turn state machine with idempotent-replay checks; documented Go + Ollama + Python Mem0 OSS architecture and evaluation design. | Concurrent turn admission and A → B → A switching with test models, then real models, persistence, memory, a CLI, and comparative evaluation on Genkai. |
| **[NodePulse](https://github.com/lorendw7/nodepulse)** · Go / HTTP | Monitor and agent processes with configuration, request logs, health checks, signal handling, and infrastructure tests. | Heartbeat delivery, node registry, query API, and timeout classification. |
| **[Tinyjson](https://github.com/lorendw7/Tinyjson)** · C++20 | Token kinds, token data, and token tests. | Lexer, recursive-descent parser, serializer, and error handling. |
| **[Deep Learning for Biology](https://github.com/lorendw7/Deep-Learning-For-Biology)** · Python / PyTorch | A pinned Windows CPU environment, notebook preparation, dependency checks, pretrained ResNet compatibility tooling, and a chapter 1 PyTorch starter. | Run, compare, and document the book's chapter experiments. |

Context Bridge is an early research prototype: its website uses synthetic demo data, and token savings and model quality have not been measured. It originates in RA work and is not an official university service.

The roadmap is part of the work, but it is not presented as finished code. [See the current build status on my portfolio →](https://lorendw7.github.io/#now)

### Implemented work

| Project | What I built | Technologies |
| :--- | :--- | :--- |
| **[Inkline](https://github.com/lorendw7/inkline)** · [Live app](https://lorendw7.github.io/inkline/) | A shipped browser PDF signer: open, place, resize, and export signatures with document processing kept on-device and network access blocked by CSP. | React · TypeScript · PDF.js · pdf-lib |
| **[PatientFlow Cloud](https://github.com/lorendw7/PatientFlow-Cloud)** | A backend learning project with patient, billing, analytics, and authentication services; gRPC calls, Kafka events, a JWT gateway, and container configuration. | Java · Spring Boot · gRPC · Kafka |
| **[Procmon](https://github.com/lorendw7/Procmon)** | A small `top`-like Linux process monitor with procfs parsing, two-snapshot CPU calculation, RSS reporting, sorting, and live or one-shot output. | C · Linux / procfs · POSIX |
| **[Agent Skills Manager](https://github.com/lorendw7/Agent-Skills-Manager)** | A full-stack application for creating and sharing Markdown agent skills, with authentication, a management dashboard, and a public gallery. | Next.js · TypeScript · Prisma · PostgreSQL |

[Read implementation notes and known limitations →](https://lorendw7.github.io/project-notes.html)

### More directions

- **AI & LLM:** [LLM Forge](https://github.com/lorendw7/LLM-Forge) *(GPT-style model from scratch in PyTorch, book-based)* · [Knowledge Graph Generator](https://github.com/lorendw7/Knowledge-Graph-Generator) *(LangChain)* · [LingoGraph Agent](https://github.com/lorendw7/LingoGraph-Agent) *(course-based, early stage: vocabulary data prep)* · [TripPilot](https://github.com/lorendw7/trippilot) *(RAG / agents / MCP, early stage)* · [First Agent](https://github.com/lorendw7/First_Agent) *(beginner local RAG: Ollama + Chroma)*
- **Systems & low-level:** [MiniKV](https://github.com/lorendw7/MiniKV) *(scaffold and roadmap)* · [Mini API Gateway](https://github.com/lorendw7/Mini-API-Gateway) *(Phase 0 scaffold)* · [Thread Kitchen](https://github.com/lorendw7/Thread-kitchen) *(early stage)* · [OS in 1000 Lines](https://github.com/lorendw7/OS-in-1000-Lines) *(plan only)*
- **Backend & concurrency:** [StarTicket](https://github.com/lorendw7/Star-ticket) *(Phase 0 skeleton)* · [Life Preference](https://github.com/lorendw7/Life-Preference) · [FastAPI Media Hub](https://github.com/lorendw7/FastAPI-Media-Hub)
- **Local-first & interactive:** [Cadence](https://github.com/lorendw7/Cadence) *(in development)* · [FinLedger Pro](https://github.com/lorendw7/FinLedgerPro) *(early development)* · [Starry-Eyes](https://starry-eyes.vercel.app/) · [BalloonBarrage](https://github.com/lorendw7/BalloonBarrage) *(Windows demo pre-release)*
- **Structured practice:** [AtCoder Blue Project](https://github.com/lorendw7/atcoder-practice) · [CFD 12 Step](https://github.com/lorendw7/CFD_12_Step) · [Deep Learning for Biology](https://github.com/lorendw7/Deep-Learning-For-Biology)

### Research

**[Kyudai LLM Context Bridge](https://github.com/lorendw7/kyudai-llm-context-bridge)** · Current RA work  
Investigating source-linked memory and user/laboratory isolation across model switches. The planned evaluation compares full history, rolling summaries, and retrieved memory for recall, corrections, provenance, and token costs; integration and evaluation remain future work.

**[Per-Relation Reliability of LLM-Based Knowledge Graph Extraction](https://github.com/lorendw7/not-all-relations-are-equally-reliable)**  
Received the **WANC Best Paper Award** at CANDAR 2026 after presenting the paper at the symposium; proceedings are forthcoming. A verification-first study on scientific abstracts, with data and reproduction code.

### Languages & tools

| Area | Tools |
| :--- | :--- |
| Languages | Go · C/C++ · Java · Python · Julia · JavaScript / TypeScript · Dart |
| Systems & backend | Linux · CMake · Docker · Spring Boot · FastAPI · Redis · Kafka |
| Scientific computing | Julia SciML · PyTorch · NumPy · Pandas · scikit-learn |
| Applications & data | React · Next.js · Flutter · PostgreSQL · MySQL · SQLite |

<p align="center"><sub>Most projects are MIT-licensed. Read, fork, and learn from them.</sub></p>

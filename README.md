<p align="center">
  <img src="assets/header.svg" width="100%" alt="lorendw7. Kyushu University, Fukuoka, Japan. LLM evaluation and software engineering.">
</p>

<p align="center">
  <a href="https://lorendw7.github.io/"><b>Portfolio</b></a> ·
  <a href="https://github.com/lorendw7/not-all-relations-are-equally-reliable"><b>Award-winning paper</b></a> ·
  <a href="https://github.com/lorendw7/kyudai-llm-context-bridge"><b>Context Bridge</b></a> ·
  <a href="https://github.com/lorendw7/handloop"><b>Handloop</b></a>
</p>

I'm a master's student and research assistant at Kyushu University, finishing in March 2028. I measure how reliable LLM outputs are, and I build the software around them.

## Research

**[Per-Relation Reliability of LLM-Based Knowledge Graph Extraction](https://github.com/lorendw7/not-all-relations-are-equally-reliable)** · first author · **WANC Best Paper Award**, CANDAR 2026\
Two GPT-4.1 models extracted six relation types from 200 arXiv abstracts, and I labeled 360 of the triples by hand without knowing which model produced them. Accuracy varied by relation, from 45% to 75% (65% overall). Two LLM judges agreed with each other 91% of the time, but they accepted about 90% of the triples where I accepted 65%. Data and code are in the repository.

## Experience

**Research Assistant, Kyushu University** · Ono Laboratory · Nov 2026 – now\
I'm building [Kyudai LLM Context Bridge](https://github.com/lorendw7/kyudai-llm-context-bridge), a Go service (standard library only) that keeps a conversation's context when users switch between LLMs. I wrote the core logic: owner-scoped sessions, a turn state machine with idempotent replay, atomic admission of concurrent turns, and a bounded worker pool with deadlines and cancellation. Switching A → B → A in one session works with test models; real models and persistence are not built yet. An AI assistant writes most of the tests.

**AI Evaluation Intern (part-time), GADE UNION** · May 2026 – now · remote\
Two research projects, and some delivery work. **Vibe coding:** I built a benchmark that asks a coding agent to write a whole program from a written specification and grades it only on what the program does, with hidden tests recorded from a reference program; I also ran the grading and analysis for a study in which developers and non-developers did the same tasks with the same agent. **Embodied AI:** co-first author of a robot-learning paper (under review) on whether one robot arm learns faster from another arm's demonstrations, and whether choosing those demonstrations carefully beats choosing at random; I designed the experiments, ran the training, and analyzed the results. I also built task packages for a scientific-research agent benchmark. In all three, I decided what to check and verified the results; an AI coding assistant wrote most of the code.

## Projects

| Project | What it is | Who wrote it |
| --- | --- | --- |
| [Handloop](https://github.com/lorendw7/handloop) | A bug-fixing coding agent with a hand-written loop (no framework), measured on 30 tasks with hidden tests (qwen3:8b, 3 runs each). With thinking off, the bare loop fixed 40%. Adding its features one at a time, only the finish check, which refuses "done" until the tests pass after the last edit, helped: 57% at about twice the time per run, with runs that never ran the tests falling from 84 to 4. Thinking alone reached 63% at about 18 times the time; both together, 66% | I wrote the loop and its four features by hand; an AI assistant wrote the tools, tasks, and scorer |
| [Gitlet](https://lorendw7.github.io/project-notes.html#gitlet) | A small Git in Java, from UC Berkeley's CS61B: content-addressed objects, staging, branches, three-way merge, and remote push, fetch, and pull. Full marks on the course tests | I wrote all the command logic (about 2,000 lines, no AI); the course gave the spec. The source stays private under the course's rules |
| [Inkline](https://github.com/lorendw7/inkline) · [live app](https://lorendw7.github.io/inkline/) | Sign PDFs in the browser; the file never leaves your device | I designed and built it |
| [LingoGraph Agent](https://github.com/lorendw7/LingoGraph-Agent) | A LangGraph language-learning agent with an automated evaluation (50/60 → 60/60 fully correct runs after fixes), FastAPI, Docker, and CI | The agent came from a JetBrains course. An AI coding assistant wrote the extensions; I set the plan |
| [Procmon](https://github.com/lorendw7/Procmon) | A `top`-like Linux process monitor in C | A fill-in exercise: an AI assistant gave the skeleton, and I wrote the `/proc` parsing and the CPU formula |
| [Cadence](https://github.com/lorendw7/Cadence) | A planner app, built while learning Flutter (early stage) | I set the rules and wrote the task model and saving logic; an AI assistant wrote the rest |
| [LLM Forge](https://github.com/lorendw7/LLM-Forge) | A GPT-style model in PyTorch | Following the book *Build a Large Language Model (From Scratch)* |

Cadence was selected in the 2nd round of Kyushu University's QREC Idea Challenge in December 2026 (a program selection, not a prize). This project is supported by the Kyushu University Fund. Endorsed by the Robert T. Huang Entrepreneurship Center of Kyushu University (QREC)

Built by following a tutorial or course: [PatientFlow Cloud](https://github.com/lorendw7/PatientFlow-Cloud), [Agent Skills Manager](https://github.com/lorendw7/Agent-Skills-Manager), [Life Preference](https://github.com/lorendw7/Life-Preference), [First Agent](https://github.com/lorendw7/First_Agent).

## Skills

**Programming:** Python · Go · Java · C/C++ · TypeScript/JavaScript · SQL · Shell\
**AI:** agent loops and tool calling · agent and LLM evaluation (hidden tests, negative controls, LLM-as-judge) · PyTorch\
**Backend and tools:** Go concurrency (goroutines, context) · Linux · Docker · Git · React

## Languages

Chinese (native) · English (TOEFL iBT 83) · Japanese (elementary, N5–N4 level; taking classes)

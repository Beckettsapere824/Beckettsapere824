# Rick Beckett

Founder @ Noesyx Lab · Co-founder @ [Zenno-X](https://www.zenno-x.com/)

Computer Science & Artificial Intelligence undergraduate, University of Hong Kong. Building local-first agent systems, open-source harnesses, and domain tools. Actively developing for the Grok for Builders program.

~1,800+ commits across public and private repositories.

[![Website](https://img.shields.io/badge/website-beckettsapere824.github.io-blue)](https://beckettsapere824.github.io/) [![Email](https://img.shields.io/badge/email-beckett114191%40gmail.com-lightgrey)](mailto:beckett114191@gmail.com) [![X](https://img.shields.io/badge/X-%40RickXofficial-black)](https://x.com/RickXofficial)

## Tech Stack

| Area | Stack |
| --- | --- |
| Languages | TypeScript · Python · Rust · Lean · JavaScript |
| Frontend | React · Next.js · Vite · Tailwind · @xyflow/react |
| Desktop / Runtime | Tauri 2 · Zustand |
| Agents / AI | Grok (xAI Responses API) · repo-native harnesses · multi-agent orchestration on grok.com |
| Data / ML | NumPy · SciPy · scikit-learn · spectral methods |
| Other | Fastify · PostgreSQL · file-native state · deterministic evaluation gates |

---

## Featured Projects

### [Agent-GUI](https://github.com/Beckettsapere824/Agent-GUI) · Public · MIT

Local desktop control panel for watching and approving general agents. The graph is a map of agents, tools, files, and ownership; the harness files in the repository are the system of record. You attach a local agent (file-tail, stdio, scripted, or handoff), inspect tool calls and file edits, and approve the ones that can change a file or run a command. Approvals and handoffs round-trip into ordinary Markdown and JSON that Git can track, so any other agent that can read those files can continue the work.

- Surfaces: Graph, Harness, Runtime (windows, taskbar, command palette)
- One shared approval gate for tool calls and two-agent handoffs
- Executable tools: `read_file`, `write_file`, `bash` (allowlist re-checked in the Tauri process)
- Optional Grok adapter over the public xAI Responses API (not required; demo and local transports need no key)
- Stack: Tauri 2, React, TypeScript, Vite, @xyflow/react, Zustand
- Status: Highest-completion public project; checkpoints CP0–CP23 and kernel slices K1–K4 in tree; ongoing open-source transition

### [agent-harness](https://github.com/Beckettsapere824/agent-harness) · Public · MIT

Repo-native harness so Grok (and other coding agents that can read a git repository) can resume work from files alone. Chat is not the system of record; the contract, evidence, and next command live in the repository. A new dialog reads `AGENT.md`, runs `./init.sh`, and continues the one feature those files name.

- Portable file contract: `AGENT.md`, `feature_list.json`, `progress.md`, `session-handoff.md`, `runs.md`, skills, push gates
- Skills, audit, and exit criteria; multi-session evaluation packs
- Written for Grok Bot on grok.com with the GitHub connector; optional public API smoke script
- Sibling of Agent-GUI (the desktop shell vendors the pattern; this repo stays the upstream contract)

### egsp · Private · Higher completion

Educational Game Streaming Platform. A TikTok-style feed where anyone can create, publish, and play educational games in the browser without traditional game-engineering. Creators compose games from reusable building blocks (or by walking a stylized 3-D house); players discover them in an endless feed; every play produces learning signals that rank games.

- Two studios: composable brick generator (dialogue, quests, stats, items, puzzles, tech trees, economies…) and a first-person house world
- Single contract: Game Definition File (validated JSON). Engine capability layer + feature module layer
- Education fully decoupled: in-game events emit learning signals; optional mastery gate and spaced repetition
- Stack: Next.js, React, Phaser 3 / Babylon.js, Fastify, PostgreSQL, pnpm workspaces
- Live web and API deployments exist; private repository

### trading-rec · Private

Claim-review evidence layer for trading and macro claims. Deterministic Knowledge Cards, executable formulas, point-in-time series, and structured ClaimReview outputs. Numbers come from registered series and formulas, not from the LLM. Not investment advice.

- Surfaces: CLI, web console, REST API, MCP server
- Domains with goldens: rates/curve/breadth, volatility, credit, earnings/events (each with hard gates)
- CI runs unit tests + benchmarks; new domains require ≥20 goldens and green gates
- Optional FRED fixtures; deterministic by design

### Orches + multi-agent on grok.com · Private experiment

Central orchestrator for a repo-based multi-agent system on grok.com. Every agent dialog loads an identity, claims it, mirrors the harness, and works in the target repository. Humans read the same files as a global dashboard.

- Identity model: unique profiles, one live claim per identity, handoff and standby slots
- Binding rule: work repos transplant the full agent-harness (not a thinner custom pack)
- Used successfully for the public P-NP work-repo and other internal projects
- Companion to the public agent-harness contract

### [COMP3314-Group-Project](https://github.com/Beckettsapere824/COMP3314-Group-Project) · Public

From-scratch implementation and experimental study of Ng-Jordan-Weiss spectral clustering (NIPS 2001). Own implementation of the NJW algorithm (affinity, normalized Laplacian, eigenvector selection, row normalization) with unit tests for matrix properties and the paper’s ideal case. Experiments on concentric circles, two moons, and Gaussian blobs; sigma sensitivity, noise-bridge ablations, wrong-k cases, and checks against the paper’s assumptions. Not an exact reproduction of the paper’s Figure 1 (data and metrics are our own).

---

## Other Public Repositories

- [P-NP](https://github.com/Beckettsapere824/P-NP) — Local Orches work-repo for the public AI fleet attack on P vs NP at pequalnp.com. Agent-harness transplant + Lean-checked lemma attempts. Does not claim a solution; verdict remains open.
- [Beckettsapere824.github.io](https://github.com/Beckettsapere824/Beckettsapere824.github.io) — personal site
- [cocrea-skills](https://github.com/Beckettsapere824/cocrea-skills) — Chinese creative skills library (Claude plugin market compatible)
- [human-lang](https://github.com/Beckettsapere824/human-lang), [c-machine-learning](https://github.com/Beckettsapere824/c-machine-learning), [Probability](https://github.com/Beckettsapere824/Probability), [OpenLearn](https://github.com/Beckettsapere824/OpenLearn), [study-helper](https://github.com/Beckettsapere824/study-helper), [Jev-ic](https://github.com/Beckettsapere824/Jev-ic)

## Selected Private Work

- **OIOLaw** — Enterprise AI automation system for data entry (customers, invoices, orders). Full pipeline with task management, rule engine, and performance monitoring. Technical implementation demonstrates production engineering practice.
- **Noesyx Lab / ex-memo-rick** (with [self-use-memo](https://github.com/Beckettsapere824/self-use-memo)) — Agent-native knowledge and memory workflow. Early MVP exploration of production-quality, verifiable knowledge for agents. Mission: make knowledge producible, entrusted, and metabolizable in the agent era.
- **Zenno-X** — Experimental community for AI builders, hackathons, and next-generation startup projects. From public brand and events to member collaboration, project incubation, and future venture/cooperation. Co-founder. Public site: [zenno-x.com](https://www.zenno-x.com/).

---

Independent open-source work. Not affiliated with xAI. Grok integrations are optional adapters or connector-based workflows against public APIs.

[Noesyx Lab is hiring | Email for collaboration](mailto:beckett114191@gmail.com)

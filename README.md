[English](README.md) · [中文](README.zh-CN.md)

# Rick Zhou (Yihan Zhou)

Founder @ [Noesyx Lab](https://noesyx-lab.com) · Co-founder @ [Zenno-X](https://www.zenno-x.com/) · Founder, ENDGAME （残局）

Computer Science & Artificial Intelligence undergraduate, University of Hong Kong (HKU CDS, 2025–2029). Building local-first agent systems, open-source harnesses, and domain tools. I also run ENDGAME, a small private club for student builders who have genuinely tried and failed — about 20 members across several countries, every applicant reviewed by me.

~2,000+ commits across public and private repositories.

[![Noesyx Lab](https://img.shields.io/badge/Noesyx%20Lab-noesyx--lab.com-black)](https://noesyx-lab.com) [![Website](https://img.shields.io/badge/website-beckettsapere824.github.io-blue)](https://beckettsapere824.github.io/) [![Email](https://img.shields.io/badge/email-beckett114191%40gmail.com-lightgrey)](mailto:beckett114191@gmail.com) [![X](https://img.shields.io/badge/X-%40RickXofficial-black)](https://x.com/RickXofficial)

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
- Status: Highest-completion public project; `v0.1.0-pre.1` shipped for Linux (deb/rpm/AppImage); ongoing open-source transition

### [agent-harness](https://github.com/Beckettsapere824/agent-harness) · Public · MIT

Repo-native harness so Grok (and other coding agents that can read a git repository) can resume work from files alone. Chat is not the system of record; the contract, evidence, and next command live in the repository. A new dialog reads `AGENT.md`, runs `./init.sh`, and continues the one feature those files name.

- Portable file contract: `AGENT.md`, `feature_list.json`, `progress.md`, `session-handoff.md`, `runs.md`, skills, push gates
- 15 process skills, audit, and exit criteria; structural + continuity multi-session evaluation packs
- Written for Grok Bot on grok.com with the GitHub connector; optional public API smoke script
- Sibling of Agent-GUI (the desktop shell vendors the pattern; this repo stays the upstream contract)

### [geiger-trng](https://github.com/Beckettsapere824/geiger-trng) · Public

True-random-number demo built with a materials-engineering classmate: a complete Geiger counter's count-LED node (idle noise ~20–40 mV, pulses 1.86–1.88 V) tapped into an Arduino Uno analog input, pulse intervals extracted with HotBits-style pairwise comparison, SHA-256 conditioning on top. Hardware debugging story included — the first signal we chased was 164 mV of noise; the LED node was the clean digital signal hiding in plain sight. Demo only, not for real keys.

### [Lumenplay](https://github.com/Beckettsapere824/Lumenplay) · [Live demo](https://egsp-web.vercel.app)

Educational Game Streaming Platform, my first launched product (May–August 2026): a TikTok-style feed where anyone can create, publish, and play educational games in the browser. Games are data-only definitions (GDF, validated JSON) on a built-in engine — they cannot black-screen — composed in two studios (brick generator + walkable 3-D house, city scene at ~55–60 fps), with SDK/MCP write-in for agents and learning signals decoupled from gameplay. I wrote 50+ games in it and adapted a coding-in-games benchmark to test data reuse; the data path was technically feasible but commercially non-closing, so I shelved it on evidence. Open-sourced as a standalone repo (code extraction from the private monorepo in progress).

### [COMP3314-Group-Project](https://github.com/Beckettsapere824/COMP3314-Group-Project) · Public

From-scratch implementation and experimental study of Ng–Jordan–Weiss spectral clustering (NIPS 2001), HKU COMP3314 group project. Own implementation of the NJW algorithm (affinity, normalized Laplacian, eigenvector selection, row normalization) with unit tests for matrix properties and the paper's ideal case. Experiments on concentric circles, two moons, and Gaussian blobs; sigma sensitivity, noise-bridge ablations, wrong-k cases, and checks against the paper's assumptions. Not an exact reproduction of the paper's Figure 1 (data and metrics are our own).

### [cocrea-skills](https://github.com/Beckettsapere824/cocrea-skills) · Public

Chinese creative Skills library from my early agent-engineering work — method / tool / guardrail three-layer skill packs (25 skills), Claude plugin-market compatible, one-line subscription, catalog generated and CI-checked. An early portfolio piece: content and judgment as the product, zero backend.

### [Deep-Learning-from-Scratch](https://github.com/Beckettsapere824/Deep-Learning-from-Scratch) · Public · In progress

Every core deep-learning mechanism rebuilt by hand (scalar autograd → MLP → CNN/ResNet → Transformer → character LM → JEPA mini-reproduction), concept notes derived from Prince's *Understanding Deep Learning*, compared against PyTorch. Core code hand-written by rule; scaffolding and acceptance tests are in place, Module 01 is the first hand-written piece.

---

## Other Public Repositories

- [human-lang](https://github.com/Beckettsapere824/human-lang) — Convert agent-oriented content into human-readable forms; human-first persistent memory (Markdown + git) that agents consult before acting. Early demo of an original direction.
- [P-NP](https://github.com/Beckettsapere824/P-NP) — Local Orches work-repo for the public AI fleet attack on P vs NP at pequalnp.com. Agent-harness transplant + Lean-checked lemma attempts. Does not claim a solution; verdict remains open.
- [FRONTENDIVINATION](https://github.com/Beckettsapere824/FRONTENDIVINATION) + [BACKENHACKTHON](https://github.com/Beckettsapere824/BACKENHACKTHON) — Hackathon divination project (bazi / tarot / answer-book), frontend and backend, built with my team.
- [study-helper](https://github.com/Beckettsapere824/study-helper) — Local-first knowledge-graph study tool prototype (2026-06), an early predecessor of the Noesyx learn-and-produce direction.
- [Library](https://github.com/Beckettsapere824/Library) — Curated bilingual knowledge base: quant finance/trading and software engineering + AI agents.
- [Beckettsapere824.github.io](https://github.com/Beckettsapere824/Beckettsapere824.github.io) — personal site

## Selected Private Work

- **trading-rec** — Claim-review evidence layer for trading and macro claims. Deterministic Knowledge Cards, executable formulas, point-in-time series, structured ClaimReview outputs. Numbers come from registered series and formulas, not from the LLM. CLI / web / REST / MCP surfaces, 5 domains with goldens and hard CI gates. Not investment advice.
- **Orches + multi-agent on grok.com** — Central orchestrator for a repo-based multi-agent system on grok.com. Every agent dialog loads an identity, claims it, mirrors the harness, and works in the target repository. Humans read the same files as a global dashboard. Companion to the public agent-harness contract.
- **OIOLaw** — Founding engineering team, full-stack zero-to-one build of a cross-border legal services platform with two HKU co-builders.
- **Noesyx Lab / ex-memo-rick** — Agent-native knowledge and memory workflow; the lab's learn-and-produce cognition layer lives at [noesyx-lab.com](https://noesyx-lab.com).
- **Zenno-X** — Greater Bay Area AI creator platform/community (Hong Kong–Shenzhen). Co-founder, head of tech; co-organized the AIx Origin Summit (~300 creators, 5 days, 48-hour hackathon). Public site: [zenno-x.com](https://www.zenno-x.com/).

---

Independent open-source work. Not affiliated with xAI. Grok integrations are optional adapters or connector-based workflows against public APIs.

[Noesyx Lab is hiring | Email for collaboration](mailto:beckett114191@gmail.com)

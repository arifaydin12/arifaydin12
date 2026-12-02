# Hi, I'm Arif Enes Aydin

![Arif Enes Aydin — Computer Science & Systems Engineering](assets/cs-banner.svg)

I build **zero-dependency systems software in C++20**, **ACID financial infrastructure in Python**, and **full-stack web and cross-platform applications**. My current focus is on foundational Computer Science engineering — storage engines, distributed consensus protocols, double-entry ledgers, and verifiable systems — backed by deterministic unit suites, differential fuzzing, formal invariant checking, sanitizers, and reproducible performance measurements.

![C++20](https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

---

## Core Computer Science, Systems & Enterprise Projects

| Project | Architecture & CS Concepts | Stack | Verification |
| --- | --- | --- | --- |
| [**ledgerflow-treasury**](https://github.com/arifaydin12/ledgerflow-treasury) | Zero-dependency **enterprise double-entry financial ledger**: ACID SQLite WAL transactions, idempotency keys (`HTTP 409` conflict guard), tamper-evident SHA-256 hash-chained audit log, fixed-point multi-currency FX clearing, automated bank reconciliation, and embedded Web Operations Console | Python 3, SQLite WAL, HTML/JS | 7/7 unit, SQL-tamper & REST router suites, `2,375.8 ops/s` ACID postings, `13.15 ms` 1k-row reconciliation |
| [**raft-consensus-sim**](https://github.com/arifaydin12/raft-consensus-sim) | Deterministic **Raft distributed consensus engine** & fault-injection simulator: leader election, Section 5.4.1 up-to-date log guard, `AppendEntries` conflict backtracking, split-brain partition/recovery, and live SVG cluster timeline export | C++20, GNU Make | 7/7 protocol + 10-seed chaos fuzz suites verifying 4 Raft safety invariants/tick, UBSan/ASan |
| [**lsmkv-engine**](https://github.com/arifaydin12/lsmkv-engine) | Zero-dependency **LSM-Tree** key-value storage engine: SkipList MemTable, IEEE 802.3 CRC32 Write-Ahead Log with crash tail recovery, immutable SSTables with sparse key indexes, double-hashed Bloom filters (FNV-1a + SplitMix64), and K-way min-heap compaction | C++20, GNU Make | 7/7 deterministic + `std::map` differential fuzz suites, UBSan/ASan, CI on Linux & macOS |

---

## Selected Full-Stack, Mobile & Interactive Applications

### Full-stack applications

| Project | What it is | Stack | Demo |
| --- | --- | --- | --- |
| [**mold-tracking-system**](https://github.com/arifaydin12/mold-tracking-system) | Mould lifecycle tracker with a role-based JWT API, audit trail and a multilingual React dashboard | Node.js, Express, SQL Server, React | [Open](https://arifaydin12.github.io/mold-tracking-system/) |
| [**training-management-erp**](https://github.com/arifaydin12/training-management-erp) | Corporate training portal: employees, sessions, capacity rules and budgets | Node.js, Express, SQL Server | [Open](https://arifaydin12.github.io/training-management-erp/) |
| [**sekco-business-automation**](https://github.com/arifaydin12/sekco-business-automation) | Project and task management with a Kanban board, roles and activity feed | Node.js, Express, MySQL | [Open](https://arifaydin12.github.io/sekco-business-automation/) |

### Mobile & cross-platform (Flutter)

| Project | What it is | Stack | Demo |
| --- | --- | --- | --- |
| [**football-pitch-booking**](https://github.com/arifaydin12/football-pitch-booking) | Pitch Manager: reservations, canteen sales and revenue reports | Flutter, Firebase | [Open](https://arifaydin12.github.io/football-pitch-booking/) |
| [**tech-dictionary**](https://github.com/arifaydin12/tech-dictionary) | Learn IT terms with quizzes, spaced repetition, badges and offline mode | Flutter, Firebase | [Open](https://arifaydin12.github.io/tech-dictionary/) |

### Front end, dashboards & interactive systems

| Project | What it is | Stack | Demo |
| --- | --- | --- | --- |
| [**react-admin-dashboard**](https://github.com/arifaydin12/react-admin-dashboard) | Sales analytics dashboard with date ranges and a command palette | React 19, TypeScript, Ant Design | [Open](https://arifaydin12.github.io/react-admin-dashboard/) |
| [**warehouse-inventory-count**](https://github.com/arifaydin12/warehouse-inventory-count) | Offline-first stock counting PWA in English, German and Polish | Vanilla JS, PWA | [Open](https://arifaydin12.github.io/warehouse-inventory-count/) |
| [**production-floor-display**](https://github.com/arifaydin12/production-floor-display) | Live workstation cards for a factory floor | Tailwind, vanilla JS | [Open](https://arifaydin12.github.io/production-floor-display/) |
| [**feral-tide**](https://github.com/arifaydin12/feral-tide) | Top-down action/stealth campaign with Savagery tiers and five endings | Canvas 2D, vanilla JS | [Play](https://arifaydin12.github.io/feral-tide/) |
| [**medieval-quest-rpg**](https://github.com/arifaydin12/medieval-quest-rpg) | Browser RPG with quests, combat, crafting and saves | Vanilla JS | [Play](https://arifaydin12.github.io/medieval-quest-rpg/) |
| [**quiz-master-pro**](https://github.com/arifaydin12/quiz-master-pro) | Trivia game with three modes, lifelines and stats | Vanilla JS, OpenTDB | [Play](https://arifaydin12.github.io/quiz-master-pro/) |
| [**english-assessment**](https://github.com/arifaydin12/english-assessment) | Adaptive CEFR placement test with 100+ questions | Vanilla JS | [Take the test](https://arifaydin12.github.io/english-assessment/) |

---

## Engineering Principles

- **Correctness & verification first**: Differential testing against reference models, crash-recovery tests, `-Wall -Wextra -Werror`, and sanitizer builds (`ASan` / `UBSan`)
- **Explicit data & binary design**: Clear invariants, asymptotic complexity budgets, and reproducible benchmark harnesses
- **Security by default**: Hashed passwords, JWT, parameterised queries, and secrets isolated in environment variables
- **Documentation & reproducibility**: Self-contained READMEs with architecture diagrams, measured benchmarks, setup instructions, and live browser demos where applicable

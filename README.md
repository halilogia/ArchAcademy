# 🏛️ ArchAcademy: The Senior Architect Portal

<div align="center">
  <a href="README.md">🇬🇧 English</a> | <a href="README.tr.md">🇹🇷 Türkçe</a>
</div>

<br />

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-success.svg?logo=github)](https://halilogia.github.io/ArchAcademy/)
[![Version](https://img.shields.io/badge/version-1.4.1-blue.svg)](package.json)
[![GPL-3.0 License](https://img.shields.io/badge/License-GPL%203.0-blue.svg)](LICENSE)
[![React](https://img.shields.io/badge/React-19-blue.svg)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-purple.svg)](https://vitejs.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue.svg)](https://www.typescriptlang.org/)
[![PWA](https://img.shields.io/badge/PWA-Ready-orange.svg)](https://vite-pwa-org.netlify.app/)
[![i18n](https://img.shields.io/badge/i18n-TR%2FEN-green.svg)](https://www.i18next.com/)

**ArchAcademy is an interactive educational portal for software engineers transitioning into senior architecture roles.** Explore sustainable software design, architectural styles, system design topologies, and decision-making frameworks through a glassmorphic, offline-capable web app.

---

## 🌟 Core Pillars

1. **Visual-First Philosophy**: Architectural styles such as Clean Architecture and Event-Driven Architecture are taught through interactive diagrams, sandboxes, and simulations rather than walls of text.
2. **Trade-off Mindset**: Every architectural decision is a trade-off. ArchAcademy emphasizes *why* and *when* to choose a pattern, not just *how*.
3. **Modern AI-Native Approach**: Covers contemporary topics including Agentic AI, RAG, and LLM-Ops alongside classic enterprise patterns.

---

## 🚀 Key Features

- **Master Matrix**: Compare major architectural styles (Clean, Vertical Slice, Hexagonal, Event-Driven, Modular Monolith, etc.) across development speed, testability, and scalability.
- **Architect's Compass (Wizard)**: Recommends an architectural starting point based on team size, time horizon, and domain complexity.
- **Architect's Journey (Roadmap)**: A guided progression from *The Craftsman* to *The Visionary* covering SOLID, patterns, and technical leadership.
- **System Design Sandbox (`/sandbox`)**: Drag and drop load balancers, API gateways, microservices, queues, workers, caches, databases, object stores, and search engines onto a topology canvas. A built-in reviewer scores your design and flags SPOFs, client-exposed databases, unconsumed queues, missing cache layers, and request cycles.
- **ADR Generator (`/adr-generator`)**: Converts your sandbox topology into a **MADR 3.0.0** decision record with context, drivers, options, component inventory, redundancy plan, and an auto-generated Mermaid flowchart.
- **Cloud-Synced Progress**: Stores lesson completion, quiz scores, and saved designs in Zustand with offline queueing, retry, and conflict merging (`npm run sync:serve` provides a reference REST server).
- **Content Behind a CMS Port**: Resolves lessons, glossary, and acronyms via `ContentRepository` (remote CMS if `VITE_CMS_ENDPOINT` is set, bundled seed, or precached `public/cms/*.json`).
- **Architect's Cheat Sheet (`/acronyms`)**: Reference guide for **KISS, DRY, WET, AHA, YAGNI, SOLID, GRASP, ACID, CAP, FIRST, STUPID**, and more.
- **Advanced Fuzzy Search**: Powered by **Fuse.js** across 90+ pages.
- **Multi-Language & PWA**: Full **EN/TR** localization (`i18next`), SEO metadata, and installable offline-first PWA support.

### 🤖 AI-Native & Vibe Coding Matrix (Context & Locality)

| Architecture / Style | AI Locality | GitHub Popularity | Vibe Coding Clarity | Score |
| :--- | :---: | :---: | :---: | :---: |
| **Vertical Slice Architecture** | ⭐⭐⭐⭐⭐ (5/5) | ⭐⭐⭐⭐ (4/5) | ⭐⭐⭐⭐⭐ (5/5) | **14 / 15** |
| **Pragmatic Monolith (Modular)** | ⭐⭐⭐⭐ (4/5) | ⭐⭐⭐⭐⭐ (5/5) | ⭐⭐⭐⭐⭐ (5/5) | **14 / 15** |
| **Component-Driven / Islands** | ⭐⭐⭐⭐ (4/5) | ⭐⭐⭐⭐⭐ (5/5) | ⭐⭐⭐⭐ (4/5) | **13 / 15** |
| **Classic MVC** | ⭐⭐⭐ (3/5) | ⭐⭐⭐⭐⭐ (5/5) | ⭐⭐⭐⭐ (4/5) | **12 / 15** |
| **Serverless / FaaS** | ⭐⭐⭐⭐ (4/5) | ⭐⭐⭐⭐ (4/5) | ⭐⭐⭐ (3/5) | **11 / 15** |
| **n-Tier / Layered** | ⭐⭐ (2/5) | ⭐⭐⭐⭐⭐ (5/5) | ⭐⭐⭐ (3/5) | **10 / 15** |
| **Clean Architecture** | ⭐⭐ (2/5) | ⭐⭐⭐⭐⭐ (5/5) | ⭐⭐ (2/5) | **9 / 15** |
| **Hexagonal (Ports & Adapters)** | ⭐⭐ (2/5) | ⭐⭐⭐⭐ (4/5) | ⭐⭐ (2/5) | **8 / 15** |

---

## 🛠️ Tech Stack

- **Framework & Build**: React 19, Vite 7, TypeScript 5.9
- **Routing & State**: React Router DOM 7, Zustand 5
- **Search, i18n & SEO**: Fuse.js, `i18next`, React Helmet Async, `vite-plugin-pwa`
- **UI & Motion**: Framer Motion 12, Lucide React, Vanilla CSS (CSS Variables & Glassmorphism)
- **Quality & Testing**: Vitest 4, Testing Library, ESLint 9, Husky, Knip

---

## 🚀 Installation & Quick Start

### Prerequisites

- **Node.js 18+** & npm

```bash
git clone https://github.com/halilogia/ArchAcademy.git
cd ArchAcademy
npm install
npm run dev
```

### Configuration

All runtime configuration is optional; the app runs fully offline without it. Copy `.env.example` to `.env` to connect remote CMS or progress sync services:

| Variable | Purpose |
| --- | --- |
| `VITE_CMS_ENDPOINT` | Headless CMS base URL serving `GET {endpoint}/collections/{name}` |
| `VITE_CMS_TOKEN` | Optional bearer token for the CMS |
| `VITE_CMS_TIMEOUT_MS` | CMS request timeout (default `6000`) |
| `VITE_PROGRESS_SYNC_ENDPOINT` | REST base URL for progress sync (`GET`/`PUT {endpoint}/progress/{ownerId}`) |
| `VITE_PROGRESS_SYNC_TOKEN` | Optional bearer token for the sync endpoint |
| `VITE_PROGRESS_SYNC_TIMEOUT_MS` | Sync request timeout (default `8000`) |
| `VITE_PROGRESS_USER_ID` | Owner ID scoping progress on the server (default `local-learner`) |
| `VITE_BASE_PATH` | Deployment base path (defaults to `/ArchAcademy/` in CI and `/` locally) |

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite development server |
| `npm run build` | Scan graph, export CMS collections, build production bundle & SPA fallback |
| `npm run preview` | Preview production build locally |
| `npm run test` | Run Vitest in watch mode |
| `npm run test:run` | Run Vitest suite once |
| `npm run test:coverage` | Run Vitest with coverage |
| `npm run check` | Type-check with TypeScript (`tsc --noEmit`) |
| `npm run lint` | Run ESLint with zero-warnings policy |
| `npm run lint:fix` | Auto-fix ESLint issues |
| `npm run scan` | Generate project dependency graph |
| `npm run cms:export` | Export content modules to `public/cms/*.json` |
| `npm run cms:check` | Verify exported CMS collections match source modules |
| `npm run docs:audit` | Audit search index coverage and glossary completeness |
| `npm run adr:lint` | Validate `decisions/*.md` against MADR 3.0.0 |
| `npm run verify` | Run `check`, `lint`, `test:run`, `cms:check`, `adr:lint`, and `docs:audit` |
| `npm run sync:serve` | Start reference progress sync REST server |
| `npm run cms:serve` | Start reference CMS REST server |
| `npm run services:smoke` | Smoke-test both reference services |
| `docker compose up -d` | Run both reference services via Docker |

---

## 📂 Project Structure

```text
ArchAcademy/
├── .github/workflows/      # CI/CD workflows
├── decisions/              # Architecture Decision Records (MADR 3.0.0)
├── public/                 # Static assets, PWA manifest, precached CMS JSON
├── scripts/                # Graph generator, CMS export, ADR lint, content audits
├── server/                 # Reference REST services (progress sync & CMS)
├── src/
│   ├── domain/             # Entities, repository ports & pure use cases (TopologyAnalyzer, AdrGenerator, etc.)
│   ├── infrastructure/     # CMS client, cloud sync, offline cache & Zustand stores
│   ├── i18n/               # EN/TR localization catalogs
│   ├── presentation/       # UI components, 90+ pages, hooks, themes & routing
│   ├── tests/              # Unit & integration tests
│   └── assets/             # Local images & styles
├── eslint.config.js        # ESLint v9 configuration
└── vite.config.js          # Vite, PWA & Vitest configuration
```

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0** — see the [LICENSE](LICENSE) file for details.

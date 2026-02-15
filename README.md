<div align="center">

# 🌾 Hasad 360 — حصاد ٣٦٠

### Multimodal AI-Powered Agricultural Assistant for Egyptian Farmers

[![Status](https://img.shields.io/badge/Status-Pre--Development-blue)]()
[![Blueprint](https://img.shields.io/badge/Blueprint-v2.0-green)]()
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Web%20%7C%20Admin-orange)]()
[![Docs](https://img.shields.io/badge/Docs-12%20Sections-purple)]()
[![Team](https://img.shields.io/badge/Team-6%20Members-red)]()

---

_AI-driven crop diagnosis, pest detection, price forecasting, and voice assistance —_
_from the field on mobile to the desk on web, in Egyptian Arabic._

</div>

---

## 📋 Quick Overview

**Hasad 360** is a graduation-level production system that brings multimodal artificial intelligence to Egyptian agriculture. The platform combines **computer vision** (plant disease diagnosis), **audio analysis** (acoustic pest detection), **time-series forecasting** (crop price prediction), and **natural language processing** (Egyptian Arabic voice commands) into a unified multi-platform experience.

The system serves **three interfaces**:

- **Mobile App (Android)** — Primary field tool for farmers. Works fully offline with on-device AI.
- **Web Dashboard** — Farm management overview accessible from desktop or tablet.
- **Admin Panel** — System health monitoring, user management, and AI performance analytics.

> **Why it exists:** Egyptian farmers lack accessible, affordable, and Arabic-native tools for crop health management. Hasad 360 bridges the gap between advanced AI and practical agricultural decision-making — without requiring literacy, internet, or agricultural expertise.

---

## 🔍 System Snapshot

| Attribute              | Detail                                                               |
| ---------------------- | -------------------------------------------------------------------- |
| **Platform Type**      | Multi-platform: Android (Mobile) + Web Dashboard + Admin Panel (Web) |
| **Target Users**       | Egyptian farmers, agricultural cooperatives, ministry stakeholders   |
| **Core Language**      | Egyptian Arabic (dialect-aware NLP, full RTL interface)              |
| **AI Models**          | 7 models — Vision, Audio, NLP, Time-Series, Severity Scoring         |
| **Offline Capability** | Full disease diagnosis + pest detection without internet (mobile)    |
| **Mobile Framework**   | Flutter (Dart) with Clean Architecture + MVVM                        |
| **Web Framework**      | Next.js (React) with TypeScript                                      |
| **Backend**            | FastAPI (Python) — microservices architecture                        |
| **Database**           | PostgreSQL (Supabase) + SQLite (local) + Redis (cache)               |
| **AI Stack**           | TensorFlow Lite (on-device), PyTorch + ONNX (cloud)                  |
| **Cloud**              | Google Cloud Platform + Firebase + Vercel (web)                      |
| **Team**               | 6 members — 1 TL, 2 Mobile Devs, 2 AI Engineers, 1 Designer/QA       |
| **Timeline**           | 18 weeks (~4.5 months) across 5 development phases                   |

---

## 📚 Document Index

> All project documentation lives in the [`docs/`](./docs/) directory. Each document is self-contained but cross-references others where dependencies exist.

| #   | Document                                                    | Purpose                  | Summary                                                                                                                                                                                                   | When to Read                                                                            |
| --- | ----------------------------------------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| 00  | [Master Blueprint](./docs/00_MASTER_BLUEPRINT.md)           | Central index & overview | Top-level table of contents for all 12 sections. Contains project summary, capability matrix, and document statistics.                                                                                    | **First.** Read this before anything else to understand the full scope.                 |
| 01  | [Product Vision](./docs/01_PRODUCT_VISION.md)               | Why this project exists  | Defines the mission, problem statement, target users, unique value proposition, competitive analysis, business model, and success metrics.                                                                | When you need to understand the _why_ behind every decision.                            |
| 02  | [System Features](./docs/02_SYSTEM_FEATURES.md)             | What the system does     | Complete feature catalogue organized by priority (P0–P3) and type (Core, AI, User, Automation). Includes feature dependency map and offline capabilities.                                                 | When planning sprints, scoping work, or understanding feature relationships.            |
| 03  | [System Architecture](./docs/03_SYSTEM_ARCHITECTURE.md)     | How the system is built  | High-level architecture, component diagrams, data flow for each feature, backend microservices, mobile architecture, offline sync logic, API design, and security layers.                                 | When designing new components, debugging integration issues, or reviewing architecture. |
| 04  | [AI Model Architecture](./docs/04_AI_MODEL_ARCHITECTURE.md) | How each AI model works  | Detailed architecture for all 7 AI models: Disease Classifier, Pest Detector, Price Forecaster, ASR, Intent Classifier, TTS, and Severity Scorer. Covers training data, deployment, and accuracy targets. | When working on model training, evaluation, optimization, or deployment.                |
| 05  | [Tech Stack](./docs/05_TECH_STACK.md)                       | What technologies to use | Justified technology recommendations for mobile, web, backend, databases, AI tools, cloud hosting, DevOps, and security. Each choice includes rationale and alternatives.                                 | When setting up development environments or evaluating technology changes.              |
| 06  | [Team Structure](./docs/06_TEAM_STRUCTURE.md)               | Who does what            | Defines 6 team roles (TL, MOB1, MOB2, AI1, AI2, DQA) with detailed responsibilities, deliverables, required skills, and collaboration matrix.                                                             | When assigning tasks, resolving ownership questions, or onboarding new members.         |
| 07  | [Development Roadmap](./docs/07_DEVELOPMENT_ROADMAP.md)     | When things happen       | 18-week timeline across 5 phases with weekly task breakdowns per team member. Includes phase gate criteria and milestone definitions.                                                                     | When planning weekly work, tracking progress, or assessing schedule risk.               |
| 08  | [File Structure](./docs/08_FILE_STRUCTURE.md)               | Where code lives         | Monorepo directory structure for mobile (Flutter), web (Next.js), backend (FastAPI), AI models, datasets, and documentation. Explains every directory's purpose.                                          | When creating new files, navigating the codebase, or setting up the project locally.    |
| 09  | [Risks & Mitigations](./docs/09_RISKS_AND_MITIGATIONS.md)   | What could go wrong      | 19 risks across technical, data, performance, team, deployment, and web categories. Includes severity scoring, mitigation strategies, and a risk registry.                                                | When planning, during retrospectives, or when encountering unforeseen issues.           |
| 10  | [MVP Definition](./docs/10_MVP_DEFINITION.md)               | What ships first         | Defines Minimum Viable Product across mobile, web dashboard, and admin panel. Includes user journeys, technical requirements, quality criteria, and demo day checklist.                                   | When deciding what to build vs. defer, and when preparing for presentation.             |
| 11  | [Future Scalability](./docs/11_FUTURE_SCALABILITY.md)       | How it grows             | Long-term scaling plan: backend (Cloud Run → GKE), web frontend (Vercel → multi-region), AI models, data layer, geographic expansion, team growth (6 → 55+), and cost projections.                        | When making architecture decisions that affect future scale.                            |
| 12  | [Design System](./docs/12_DESIGN_SYSTEM.md)                 | How it looks and feels   | Complete design system: philosophy, colors, typography, iconography, components, spacing, motion, accessibility, illustrations, brand identity, web components, and admin panel design.                   | When designing UI, implementing components, or reviewing visual consistency.            |

---

## 🚀 Quick Start for Team Members

### By Role — Your Reading Path

<table>
<tr>
<td width="180"><strong>👨‍💻 Developer<br>(Mobile / Web)</strong></td>
<td>

1. [02 — System Features](./docs/02_SYSTEM_FEATURES.md) → Understand what you're building
2. [03 — System Architecture](./docs/03_SYSTEM_ARCHITECTURE.md) → Understand how components connect
3. [05 — Tech Stack](./docs/05_TECH_STACK.md) → Set up your environment
4. [08 — File Structure](./docs/08_FILE_STRUCTURE.md) → Navigate the codebase
5. [10 — MVP Definition](./docs/10_MVP_DEFINITION.md) → Know what's in scope

</td>
</tr>
<tr>
<td><strong>🧠 AI / ML Engineer</strong></td>
<td>

1. [04 — AI Model Architecture](./docs/04_AI_MODEL_ARCHITECTURE.md) → Your primary reference
2. [02 — System Features](./docs/02_SYSTEM_FEATURES.md) → Feature context for each model
3. [03 — System Architecture](./docs/03_SYSTEM_ARCHITECTURE.md) → Deployment & API integration
4. [05 — Tech Stack](./docs/05_TECH_STACK.md) → ML frameworks and tools
5. [08 — File Structure](./docs/08_FILE_STRUCTURE.md) → Model directory structure

</td>
</tr>
<tr>
<td><strong>🎨 Designer / QA</strong></td>
<td>

1. [12 — Design System](./docs/12_DESIGN_SYSTEM.md) → Your primary reference
2. [01 — Product Vision](./docs/01_PRODUCT_VISION.md) → User context and target audience
3. [02 — System Features](./docs/02_SYSTEM_FEATURES.md) → Feature requirements for design
4. [10 — MVP Definition](./docs/10_MVP_DEFINITION.md) → What needs UI in MVP
5. [09 — Risks & Mitigations](./docs/09_RISKS_AND_MITIGATIONS.md) → QA-relevant risks

</td>
</tr>
<tr>
<td><strong>📋 Project Manager</strong></td>
<td>

1. [00 — Master Blueprint](./docs/00_MASTER_BLUEPRINT.md) → Full project overview
2. [06 — Team Structure](./docs/06_TEAM_STRUCTURE.md) → Roles and responsibilities
3. [07 — Development Roadmap](./docs/07_DEVELOPMENT_ROADMAP.md) → Timeline and milestones
4. [09 — Risks & Mitigations](./docs/09_RISKS_AND_MITIGATIONS.md) → Risk management
5. [10 — MVP Definition](./docs/10_MVP_DEFINITION.md) → Scope boundaries

</td>
</tr>
<tr>
<td><strong>🎓 Evaluator / Jury</strong></td>
<td>

Read all sections **in order** (00 → 12). Start with the [Master Blueprint](./docs/00_MASTER_BLUEPRINT.md) for context, then proceed sequentially for the complete picture.

</td>
</tr>
</table>

---

## 🏗️ System Architecture Snapshot

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           HASAD 360 SYSTEM                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐              │
│   │  Mobile App   │   │ Web Dashboard │   │ Admin Panel  │  ← Clients  │
│   │  (Flutter)    │   │  (Next.js)    │   │  (React)     │              │
│   └──────┬───────┘   └──────┬───────┘   └──────┬───────┘              │
│          │                   │                   │                      │
│          └─────────────┬─────┴───────────────────┘                      │
│                        ▼                                                │
│          ┌─────────────────────────────┐                                │
│          │      API Gateway (FastAPI)   │  ← Shared Backend             │
│          │   REST + WebSocket + Auth    │                                │
│          └──────────┬──────────────────┘                                │
│                     │                                                   │
│     ┌───────────────┼───────────────┐                                   │
│     ▼               ▼               ▼                                   │
│ ┌────────┐   ┌────────────┐   ┌──────────┐                            │
│ │PostgreSQL│  │ AI Services │   │  Redis   │                            │
│ │(Supabase)│  │ (Inference) │   │ (Cache)  │                            │
│ └────────┘   └────────────┘   └──────────┘                            │
│                     │                                                   │
│     ┌───────────────┼───────────────┐                                   │
│     ▼               ▼               ▼                                   │
│ ┌────────┐   ┌────────────┐   ┌──────────┐                            │
│ │ Disease │   │    Pest     │   │  Price   │  ← AI Models              │
│ │Classifier│  │  Detector   │   │Forecaster│                            │
│ └────────┘   └────────────┘   └──────────┘                            │
│     ▼               ▼               ▼                                   │
│ ┌────────┐   ┌────────────┐   ┌──────────┐                            │
│ │  ASR   │   │   Intent    │   │   TTS    │                            │
│ │(Whisper)│  │ Classifier  │   │ (Coqui)  │                            │
│ └────────┘   └────────────┘   └──────────┘                            │
│                                                                         │
│   On-Device (TFLite): Disease + Pest models run offline on mobile      │
│   Cloud (ONNX/PyTorch): All models available via API                   │
└─────────────────────────────────────────────────────────────────────────┘
```

> **Full details →** [03_SYSTEM_ARCHITECTURE.md](./docs/03_SYSTEM_ARCHITECTURE.md)

---

## 📊 Development Status Overview

```
CURRENT PHASE: Phase 0 — Research & Planning
──────────────────────────────────────────────────────────────────

Phase 0 ██████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  ACTIVE
         Research & Planning (Weeks 1–3)

Phase 1 ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  PENDING
         Prototype (Weeks 4–7)

Phase 2 ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  PENDING
         MVP Development (Weeks 8–13)

Phase 3 ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  PENDING
         Testing & Polish (Weeks 14–16)

Phase 4 ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  PENDING
         Production-Ready (Weeks 17–18)
```

| Milestone                | Target Week | Status         |
| ------------------------ | ----------- | -------------- |
| Architecture approved    | Week 3      | 🟡 In Progress |
| Working proof-of-concept | Week 7      | ⚪ Not Started |
| Feature-complete MVP     | Week 13     | ⚪ Not Started |
| Beta-ready build         | Week 16     | ⚪ Not Started |
| Final presentation build | Week 18     | ⚪ Not Started |

> **Full details →** [07_DEVELOPMENT_ROADMAP.md](./docs/07_DEVELOPMENT_ROADMAP.md)

---

## 👥 Team Responsibility Map

| Code     | Role                             | Primary Responsibility                               | Key Deliverables                              |
| -------- | -------------------------------- | ---------------------------------------------------- | --------------------------------------------- |
| **TL**   | Tech Lead / Backend Developer    | System architecture, backend services, DevOps, CI/CD | API Gateway, database, deployment, web setup  |
| **MOB1** | Mobile Developer (Senior)        | Flutter app core, Clean Architecture, on-device AI   | App architecture, TFLite integration, sync    |
| **MOB2** | Mobile Developer (Junior)        | Flutter UI, offline logic, RTL design                | UI screens, offline mode, local storage       |
| **AI1**  | AI/ML Engineer (Vision)          | Disease classifier, pest detector, severity scorer   | Trained models, TFLite export, accuracy ≥ 85% |
| **AI2**  | AI/ML Engineer (NLP/Forecasting) | Voice ASR, intent NLU, price prediction              | Whisper fine-tune, Prophet/LSTM models        |
| **DQA**  | Designer + QA + Documentation    | UI/UX design, testing, Arabic content, documentation | Figma designs, test plans, user guide         |

> **Full details →** [06_TEAM_STRUCTURE.md](./docs/06_TEAM_STRUCTURE.md)

---

## 🎯 MVP Summary

The MVP must satisfy **three audiences**: Graduation Jury, Target Farmers, and Stakeholders/Administrators.

### Mobile App (P0 — Primary)

- ✅ Plant disease diagnosis (camera → on-device AI → result card + treatment)
- ✅ Acoustic pest detection (audio → spectrogram → classification)
- ✅ Crop price prediction (3 crops, 7-day forecast)
- ✅ Voice commands in Egyptian Arabic (3 intents)
- ✅ Full offline mode (disease + pest detection without internet)
- ✅ Arabic RTL interface with sync queue

### Web Dashboard (P1 — Secondary)

- ✅ Farmer dashboard with farm health overview
- ✅ Diagnosis history (browse, search, filter)
- ✅ Interactive price charts with forecast
- ✅ Responsive RTL design (desktop + tablet)

### Admin Panel (P1 — Secondary)

- ✅ Secure login with 2FA
- ✅ User management dashboard
- ✅ System health monitoring + AI performance stats
- ✅ Diagnosis analytics

### What is NOT in MVP

Smart Crop Calendar, Weather Integration, Community Feed, Farm Sharing, Marketplace, Drone/IoT Integration, Emergency SOS.

> **Full details →** [10_MVP_DEFINITION.md](./docs/10_MVP_DEFINITION.md)

---

## 🗺️ Roadmap Snapshot

```
Week  1  2  3  4  5  6  7  8  9  10  11  12  13  14  15  16  17  18
      ├──────────┤  ├─────────────┤  ├───────────────────┤  ├────────┤  ├───────┤
       Phase 0        Phase 1              Phase 2           Phase 3     Phase 4
       Research       Prototype          MVP Development     Testing    Production
       & Planning                                            & Polish    Ready
      └─── 3 wk ──┘  └─── 4 wk ───┘  └──── 6 wk ────┘  └── 3 wk ─┘  └─ 2 wk ┘
```

| Phase   | Key Focus Areas                                                                           |
| ------- | ----------------------------------------------------------------------------------------- |
| Phase 0 | Feasibility validation, architecture design, dataset collection, Figma wireframes         |
| Phase 1 | First working models, app skeleton, backend API design, camera + inference prototype      |
| Phase 2 | Full feature development, model optimization, API integration, web dashboard, admin panel |
| Phase 3 | End-to-end testing, performance tuning, bug fixing, UI polish, documentation finalization |
| Phase 4 | Production deployment, demo preparation, presentation slides, final video recording       |

> **Full details →** [07_DEVELOPMENT_ROADMAP.md](./docs/07_DEVELOPMENT_ROADMAP.md)

---

## 🧭 How to Navigate This Project

Understanding how the 13 documents connect helps you find what you need efficiently.

```
                    ┌─────────────────────────┐
                    │  00 — MASTER BLUEPRINT   │  ← Start Here (you're reading it)
                    │  (Central Index)         │
                    └─────────┬───────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
     ┌────────────┐  ┌──────────────┐  ┌──────────────┐
     │ 01 Product  │  │ 06 Team      │  │ 10 MVP       │
     │    Vision   │  │    Structure │  │    Definition │
     │  (The Why)  │  │  (The Who)   │  │  (The Scope) │
     └──────┬─────┘  └──────┬───────┘  └──────┬───────┘
            │               │                  │
            ▼               ▼                  ▼
     ┌────────────┐  ┌──────────────┐  ┌──────────────┐
     │ 02 System   │  │ 07 Roadmap   │  │ 09 Risks     │
     │   Features  │  │  (The When)  │  │ (What Could  │
     │ (The What)  │  │              │  │  Go Wrong)   │
     └──────┬─────┘  └──────────────┘  └──────────────┘
            │
    ┌───────┼────────────────┐
    ▼       ▼                ▼
┌────────┐ ┌──────────┐ ┌──────────┐
│ 03 Arch│ │ 04 AI    │ │ 05 Tech  │
│(How It │ │  Models  │ │   Stack  │
│ Works) │ │(The Brain│ │(The Tools│
└───┬────┘ └──────────┘ └──────────┘
    │
    ▼
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ 08 File      │  │ 11 Future    │  │ 12 Design    │
│   Structure  │  │   Scalability│  │    System    │
│ (Where Code  │  │ (How It      │  │ (How It      │
│  Lives)      │  │  Grows)      │  │  Looks)      │
└──────────────┘  └──────────────┘  └──────────────┘
```

### Reading Flows by Concern

| If You're Asking...             | Follow This Path  |
| ------------------------------- | ----------------- |
| "What are we building?"         | 01 → 02 → 10      |
| "How does it work technically?" | 03 → 04 → 05 → 08 |
| "What's my job?"                | 06 → 07           |
| "What could go wrong?"          | 09 → 11           |
| "How should it look?"           | 12 → 01 → 02      |
| "What ships in the demo?"       | 10 → 02 → 07      |
| "How do we scale later?"        | 11 → 03 → 05      |

---

## 📝 Contribution Guide

### Document Editing Rules

| Rule                    | Description                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------- |
| **No deletions**        | Never remove existing content. Mark as deprecated with strikethrough if outdated.  |
| **Mark changes**        | Add `[UPDATED]` or `[UPDATED FOR WEB SUPPORT]` tags to modified sections.          |
| **Preserve formatting** | Maintain existing markdown structure, table alignment, and heading hierarchy.      |
| **Professional tone**   | Write as a senior technical writer. No informal language in documentation.         |
| **Cross-reference**     | When adding content that relates to another document, add a link to that document. |
| **Date stamp**          | Update the `Last Updated` field in the document header when making changes.        |

### Code Contribution Rules

| Rule                | Description                                                                          |
| ------------------- | ------------------------------------------------------------------------------------ |
| **Branch naming**   | `feature/<name>`, `bugfix/<name>`, `hotfix/<name>`                                   |
| **Commit messages** | Use conventional commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`             |
| **Pull requests**   | All PRs require TL code review before merge.                                         |
| **Testing**         | All critical-path code must have unit tests (≥ 50% coverage target).                 |
| **File placement**  | Follow the structure defined in [08_FILE_STRUCTURE.md](./docs/08_FILE_STRUCTURE.md). |
| **Documentation**   | Every new feature must update relevant documentation sections.                       |

### File Naming Conventions

```
Documents:    XX_DOCUMENT_NAME.md     (e.g., 09_RISKS_AND_MITIGATIONS.md)
Dart files:   snake_case.dart          (e.g., disease_repository.dart)
Python files: snake_case.py            (e.g., disease_classifier.py)
Components:   PascalCase.tsx           (e.g., DiagnosisCard.tsx)
Directories:  snake_case/              (e.g., data_sources/)
```

---

## 🏷️ Versioning

| Attribute             | Value                                  |
| --------------------- | -------------------------------------- |
| **Project Version**   | Pre-release (0.0.0)                    |
| **Blueprint Version** | 2.0 — Multi-Platform Edition           |
| **Total Documents**   | 13 files (00–12)                       |
| **Documents Updated** | 5 updated for web support (00, 09–12)  |
| **Last Updated**      | February 15, 2026                      |
| **Maintained By**     | Hasad 360 Development Team (6 members) |

### Change Log

| Version | Date       | Changes                                                                                       |
| ------- | ---------- | --------------------------------------------------------------------------------------------- |
| v1.0    | 2026-02-15 | Initial blueprint — all 12 sections completed (mobile-only scope)                             |
| v2.0    | 2026-02-15 | Multi-Platform Edition — Web Dashboard + Admin Panel support added to docs 00, 09, 10, 11, 12 |

---

<div align="center">

**Built with 🌱 by the Hasad 360 Team**

_A graduation project demonstrating production-grade AI for Egyptian agriculture._

[Master Blueprint](./docs/00_MASTER_BLUEPRINT.md) · [Features](./docs/02_SYSTEM_FEATURES.md) · [Architecture](./docs/03_SYSTEM_ARCHITECTURE.md) · [MVP](./docs/10_MVP_DEFINITION.md) · [Design System](./docs/12_DESIGN_SYSTEM.md)

</div>

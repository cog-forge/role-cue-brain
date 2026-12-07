---
title: RoleCue Domain Brain
tags:
  - brain
  - documentation
  - architecture
  - domain-knowledge
aliases:
  - RoleCue Brain
  - SEP490 Domain Brain
---

# RoleCue Domain Knowledge Base

Welcome to the **RoleCue Domain Knowledge Base** (Brain). This repository serves as the single canonical source of durable business domain knowledge, concepts, invariants, and long-lived product decisions for the RoleCue platform.

---

## 1. Brain Philosophy

This repository is intentionally maintained as a **durable domain knowledge base**, not an operational project management tracker or a code mirror.

### What This Brain Answers
* **What is RoleCue?** The purpose, value proposition, and boundaries of the platform.
* **What problem does it solve?** Pain points in modern technical interview preparation and technical hiring practice.
* **What are its business domains?** The functional boundaries separating identity, job descriptions, job postings & applications, interview simulation, avatar & voice synthesis, evaluation, payment, and administration.
* **What are the core concepts?** Unambiguous definitions of Target JDs, Job Postings, Blueprints, Sessions, Voice Profiles, and Avatars.
* **How do those concepts relate?** Entity relationships, data flows, and conceptual cardinality.
* **What are the important product invariants and long-lived decisions?** Immutable rules that govern how the platform behaves.

### What This Brain Does NOT Answer
* Operational task progress ("What task are we doing today?", "What sprint are we in?") $\rightarrow$ Managed in **Jira**.
* Execution dependencies ("What KAN ticket depends on what?") $\rightarrow$ Managed in **Jira**.
* Git implementation state ("What PR is merged?", "What code file currently exists?") $\rightarrow$ Managed in the **Code Repository**.
* Working academic deliverables ("What report section is being edited?") $\rightarrow$ Managed in **Google Drive**.

---

## 2. Platform Summary

**RoleCue** is an AI-powered virtual technical interview simulation platform. It delivers realistic, personalized technical interview practice tailored to target Job Descriptions through:
* **AI-based JD Extraction & Refinement:** Ingestion of text or PDF job descriptions, deterministic validation of technical competencies, and natural-language candidate refinement.
* **Internal Interview Blueprint Generation:** Autonomous generation of a single core-question bank (`core_questions`, conceptual Blueprint) per JD following human confirmation of extracted requirements; hidden from Candidates, but editable by Recruiters for their own Job Postings.
* **Real-Time 3D Virtual Interviewer:** Interactive WebGL avatar with real-time speech-to-text (STT), text-to-speech (TTS), and synchronized blend-shape viseme lip-sync.
* **Adaptive Technical Questioning:** Simulation conducts a random selection of core questions from the bank with bounded follow-ups; question-loop decisions and follow-up generation remain decoupled without premature vendor or single-model lock-in.
* **Post-Interview Evaluation:** Barem grades core questions and their follow-ups against rubric criteria. Go computes metric and overall scores, using posting weights in recruitment. Candidates see detailed reports for their own practice and status only for recruitment.
* **Lightweight Job Posting & CV-First Application:** A Recruiter company-JD board requiring Admin moderation approval → successful wallet-coin funding (which opens intake) before discovery and unlimited CV submissions. Persistence mapping settled 2026-10-29 without schema change: intake open = `status = 'open' AND interview_slot IS NOT NULL`; enforced for the job board, detail and application submission since PR #73 (Decisions 13/16). Uses locked company interview presentation, 24-hour interview deadlines, hard-gated final reviews at `MAX(interview_deadline)` consolidated in View Application Detail, and terminal auto-close with unused slot refunds.
* **Personal 3D Avatar Inventory:** An embedded free Avaturn iframe experience whose final GLB is converted by RoleCue to a persisted VRM avatar. Every Candidate and Recruiter starts with **3 personal avatar storage slots** (Decision 7, ratified 2026-10-20); Admin has no inventory. Creating an avatar is free while a storage slot is available; there is no separate generation fee. When full, users delete an avatar or buy more capacity at 1 coin per slot; the frontend reads actual capacity from the authoritative API.
* **Coin Wallets, PayOS & Unified Transactions:** Coin wallets for Candidates and Recruiters. Real-money coin packages purchased via PayOS; unified `transactions` ledger records checkout orders and internal coin movements (practice starts, slot funding, avatar storage slot purchases, and terminal auto-close unused slot refunds).

---

## 3. Repository Map

The knowledge base is structured into four core directories:

```text
role-cue-brain/
├── README.md
├── 00_Project/                 # Product definition, actors, flows, and terminology
│   ├── Overview.md             # Core problem, value proposition, and boundaries
│   ├── Actors-and-Capabilities.md # Actor model and finalized capability boundaries
│   ├── Core-Flows.md           # End-to-end user journeys (Practice, Application, Avatar)
│   └── Glossary.md             # Locked domain terminology and distinction rules
├── 01_Domains/                 # Deep domain specifications & invariants
│   ├── Auth/README.md          # Identity, credentials, and access control
│   ├── Job-Description/README.md # Ingestion, extraction, review, and refinement
│   ├── Job-Posting-Application/README.md # Recruiter job postings, intake management, CV screening, and candidate applications
│   ├── Interview/README.md     # Real-time simulation, configuration, and question-bank blueprint engine
│   ├── Avatar-Voice/README.md  # 3D avatar rendering, Candidate/Recruiter avatar inventory, and TTS voices
│   ├── Avatar-Marketplace/    # Moderated coin-only Marketplace (API and UI merged; acceptance open)
│   │   ├── README.md
│   │   └── Avatar-Marketplace-Spec.md
│   ├── Evaluation/
│   │   ├── README.md          # Metrics, rubrics, posting weights, result disclosure
│   │   └── Scoring-Rubrics-Spec.md # Agreed rubric design and worked scoring example
│   ├── Learning-Roadmap/       # Per-profile Roadmap and topic evidence (API and UI merged; browser acceptance open)
│   │   ├── README.md
│   │   └── Learning-Roadmaps-Spec.md
│   ├── Payment/README.md       # Coin packages, wallets, transactions, and interview/avatar slot funding
│   └── Administration/README.md # Platform governance, moderation, voice profiles, payment audits, and operational oversight
├── 02_System/                  # System-level models and architectural boundaries
│   ├── Context.md              # External actors and service boundaries
│   ├── Domain-Model.md         # Conceptual entity-relationship diagram
│   ├── Integrations.md         # LLM, STT, TTS, Payment Gateway, and Email integration
│   └── Data-Relationships.md   # Cardinalities, ownership, and cascading rules
└── 03_Decisions/               # Long-lived product and architectural decisions
    └── Product-Decisions.md    # Ratified foundational decisions 1–36 and unresolved rules
```

---

> [!note] Scoring design agreed 2026-11-07 — implemented 2026-11-11 to 2026-11-12; grader calibration open
> Read [[01_Domains/Evaluation/Scoring-Rubrics-Spec|Barem/metric scoring spec]] for rubric reuse, per-question expected answers, recruiter-owned rubrics and the worked crit → metric → overall example. Metric weights remain authoritative; question totals are explanatory. Spec section 13 lists what is on `main` and what remains open (calibration, criterion-evidence retention).

---

> [!note] Learning Roadmap on main — API and UI merged; browser acceptance pending KAN-357
> Read [[01_Domains/Learning-Roadmap/Learning-Roadmaps-Spec|Roadmap spec]] for the three-table design, linear topics, focused practice, five-question window, threshold 80 and reversible learning status. One Roadmap belongs to one Role Profile; only practice results contribute.

> [!note] Avatar Marketplace on main — API and UI merged; acceptance pending KAN-375
> [[01_Domains/Avatar-Marketplace/Avatar-Marketplace-Spec|Approved spec]] supersedes the old exclusion (Decision 10→26): two new tables, owned copies sharing assets, coin-only purchase with existing transaction description. No purchase table/new transaction columns, free restore, per-listing sales analytics or cash-out.

## 4. Reading Guide

* **New to the project?** Start with [[00_Project/Overview|Project Overview]], review [[00_Project/Actors-and-Capabilities|Actors & Capabilities]], and read [[00_Project/Core-Flows|Core Flows]].
* **Confused about terminology?** Consult the [[00_Project/Glossary|Domain Glossary]] for strict definitions (e.g., Target JD vs. Job Posting, Extracted JD vs. Blueprint).
* **Designing or understanding a feature?** Explore the relevant domain in [[01_Domains/Auth/README|01_Domains]].
* **Examining system boundaries & integrations?** See [[02_System/Context|Context Diagram]] and [[02_System/Integrations|External Integrations]].
* **Understanding foundational architectural constraints?** Read [[03_Decisions/Product-Decisions|Product Decisions]].

---

> [!note] Final feature set reconciled 2026-12-07 (application main c0b374fb, PRs #200 to #231; migrations up to 000044)
> Decisions 28 to 36 record what changed after the 2026-12-01 reconciliation: Admin business settings, the early-open final decision with on-demand AI hiring advice, the interviewer's spoken reaction, the recruitment interview time limit, AI video analysis of recordings (Azure Content Understanding), the posting input check, 27 state-change emails, Azure Foundry routing in production, and smaller refinements. Product behaviour is frozen from here: only documentation and minor fixes remain before the defense. The test registers (272 cases, 259 passed, 13 manual cases pending) live in Google Drive, not in this brain.

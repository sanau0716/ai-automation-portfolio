# Portfolio & Mainstream Job Listings Tracker

![Portfolio & Mainstream Job Listings Tracker — Architecture & Technology Stack](assets/workflow-overview.svg)

[← Portfolio Home](../../README.md) · [All Case Studies](../../PROJECTS.md) · [SerpKit Meta-Router](../serpkit/README.md) · [Architecture & Scoring Schema](docs/ARCHITECTURE_AND_SCHEMA.md) · [Sanitized n8n Workflow JSON](workflow/portfolio-mainstream-job-listings-tracker.json) · [High-Res PNG Showcase](assets/architecture-showcase.png) · [Taglish Social Captions](SOCIAL_POST_CAPTIONS.md)

**Stage:** Active operational workflow (`25` nodes) running **every 1 hour** on the developer's self-hosted n8n instance—upgraded on December 7, 2026 from a 21-node / 12-hour Serper prototype (`7 / 7` passing Nov 23–30 baseline runs; `238` deduplicated listings) to an **11-branch zero-token-limit pipeline** powered by [**SerpKit**](../serpkit/README.md) + local **SearXNG**.

---

## Problem & Engineering Motivation

Checking 35+ remote and Philippines-friendly job boards every day wastes hours on duplicate cross-posts, boilerplate recruiter listings, and roles locked to US-only or EU-only applicants—while commercial SERP APIs (such as Serper's 2,500 one-time starter credits) burn out quickly on hourly polling, and LLM-based job scrapers waste tokens scoring off-target descriptions.

**Portfolio & Mainstream Job Listings Tracker** replaces manual job board sweeps with a **zero-LLM-token, zero-SERP-credit-limit, 11-branch parallel discovery and deterministic scoring pipeline**:

1. **11-Branch Parallel Multi-Source Ingestion (`40+` Total Feeds, Boards & ATS Portals):**
   - **10 Zero-Cost Direct API & RSS Branches:** Polls `n8n Community` (Discourse JSON), `Remotive` (REST API), `We Work Remotely` (XML RSS), `RemoteOK` (JSON API), `Jobicy — n8n` (API v2), `Jobicy — Automation` (API v2), `Himalayas` (Jobs JSON API), `Working Nomads` (JSON API), `AI-Jobs.net` (XML RSS), and `NoDesk` (XML RSS) in parallel at `$0` API cost.
   - **1 Grouped Mainstream & ATS Search Branch (`10` SerpKit Queries / Run):** Routes through self-hosted [**SerpKit**](../serpkit/README.md) (`http://127.0.0.1:8787/search`) backed by local **SearXNG** + SQLite TTL caching to sweep **35+ PH-friendly & global remote sites**:
     - *Philippines & APAC:* `LinkedIn PH`, `OnlineJobs.ph`, `JobStreet PH`, `Kalibrr`, `Bossjob PH`, `VirtualStaff.ph`, `Indeed PH`, `Glints`, `Outsourcely`
     - *Global Remote Boards:* `We Work Remotely`, `Remotive`, `RemoteOK`, `Himalayas`, `Jobicy`, `Dynamite Jobs`, `Working Nomads`, `Remote.co`, `NoDesk`, `DailyRemote`, `Remote Rocketship`, `JustRemote`, `RemoteHub`, `Hubstaff Talent`
     - *Startups, AI & ATS Direct:* `Wellfound`, `YC Work at a Startup`, `AI-Jobs.net`, `Crossover`, `PowerToFly`, `The Muse`, `Welcome to the Jungle`, `Built In`, `Simplify`, `Contra`, `Greenhouse ATS`, `Ashby ATS`, `Lever ATS`, `Workable ATS`, `Recruitee ATS`
2. **Zero-Token-Limit Failover & Resilience:** `Search Mainstream Boards (SerpKit)` uses `3500 ms` batch spacing, `onError: continueRegularOutput`, and SerpKit's circuit-breaker + non-empty cache guard so all 10 direct feeds continue seamlessly even if an upstream search engine throttles.
3. **Canonical URL & Dual-Layer Deduplication:** Strips HTML entities, product/docs URLs (`n8n.io`, `docs.n8n.io`), directory pages, and tracking query parameters (`utm_*`, `ref`, `source`, `trk`, `trackingId`), deduplicates within the live batch via `Set()`, and enforces cross-run idempotency against a 14-column **n8n Data Table (`Portfolio_Job_Listings`)** via `rowNotExists(job_key)`.
4. **Deterministic `0–100` Fit Rubric & PH/Worldwide Geo-Filter (`0` AI Tokens):** Scores listings in pure ES6+ JavaScript across Core (`n8n`, `AI Automation Specialist`, `AI Agents`, `AI Automation`), Specialty (`Voice AI / Retell / Vapi`, `Chatbots`, `Shopify`, `Make / Zapier`), and Stack (`OpenRouter / Groq`, `Claude`, `OpenAI`, `LangChain`, `Supabase / Postgres`, `Webhooks / REST`, `Python`, `JS/TS`) signals—awarding `+15` for Worldwide/Philippines/APAC roles and PH boards, penalizing strict country locks and non-PH subdomains (`in.indeed.com`, `in.linkedin.com`, `uk.indeed.com`, etc. `-35`), and dropping unrelated staffing boilerplate (`-45`).
5. **Automated Resume Variant Routing & Dual Delivery:** Routes each net-new listing to the best-matching resume variant (`n8n & AI Agent`, `Full-Stack AI & Shopify`, `GTM & Business Automation`, or `Master Resume`), appends structured rows to a **Google Sheets** tracker, and sends an XSS-escaped **HTML Email Digest** via SMTP split into *PH / Worldwide Eligible* vs. *Other Regions*.

---

## Technology Stack

| Layer | Technology | Role in System |
|---|---|---|
| **Orchestration** | **n8n (`v1` Execution Engine)** | 25-node workflow with 1-hour cron (`:05`) + manual triggers, 11-way parallel fan-out, `Merge Extra Feeds`, and 10-input `Merge All Sources` |
| **Search Meta-Router** | [**SerpKit**](../serpkit/README.md) + **Local SearXNG** | Self-hosted Serper-compatible REST gateway (`:8787`) routing to local WSL SearXNG (`:8888`) with SQLite caching and zero token limits |
| **Scoring & Parsing** | **JavaScript (ES6+ `Code` Nodes)** | Multi-format JSON/RSS/SERP normalization, URL canonicalization, `0–100` regex rubric, and HTML digest builder |
| **Direct Job Feeds** | **REST JSON & XML RSS** | Direct integrations with Discourse (`community.n8n.io`), Remotive, We Work Remotely, RemoteOK, Jobicy v2, Himalayas, Working Nomads, AI-Jobs.net, and NoDesk |
| **State & Deduplication** | **n8n Data Tables** | `Portfolio_Job_Listings` (14 columns) enforcing `rowNotExists` idempotency and persistent job history |
| **Application Tracker** | **Google Sheets API v4 (OAuth2)** | 11-column live tracker with automated Priority (`1 / 2 / 4`) and Resume Variant recommendations |
| **Alert Delivery** | **Purelymail SMTP** | Dispatches clean HTML email digests only when net-new qualifying roles are discovered |

---

## Verified Execution & Upgrade Evidence

- **Nov 23–30, 2026 Baseline (`Oap0mrahoMWyDCtN`):** **7 / 7 passing runs (`0` errors)** (`#1447`, `#1448`, `#1459` manual + `#1546`, `#1755`, `#1927`, `#2381` 12-hour scheduled runs) persisting **238 deduplicated job listings** in `Portfolio_Job_Listings` across `12+` source boards at `0` LLM tokens.
- **Dec 7, 2026 Upgrade (Active Published Version):**
  - Replaced Serper (`google.serper.dev`) with self-hosted **SerpKit + local SearXNG** (`http://127.0.0.1:8787/search`), updated the schedule trigger from 12 hours to **Every 1 Hour**, added **Working Nomads API**, **AI-Jobs.net RSS**, and **NoDesk RSS**, expanded search queries across **35+ PH & remote boards/ATS portals**, and validated `0` warnings via `n8n-mcp` before publishing.
  - Verified live SerpKit + SearXNG search queries returning targeted **AI Automation Specialist + n8n** listings across LinkedIn PH, OnlineJobs.ph, Indeed, Himalayas, and Remotive, with **20 / 20** `pytest` unit/integration checks passing in SerpKit.

---

## Repository Contents

- [`assets/workflow-overview.svg`](assets/workflow-overview.svg) — Architecture and technology stack visual (baseline v1 diagram).
- [`assets/architecture-showcase.png`](assets/architecture-showcase.png) — High-resolution `3200×2240` PNG showcase image.
- [`docs/ARCHITECTURE_AND_SCHEMA.md`](docs/ARCHITECTURE_AND_SCHEMA.md) — Updated 25-node inventory, `0–100` scoring weights, resume routing rules, and 14-column Data Table / 11-column Google Sheets schemas.
- [`workflow/portfolio-mainstream-job-listings-tracker.json`](workflow/portfolio-mainstream-job-listings-tracker.json) — Sanitized, import-ready 25-node n8n workflow template (`active: false`, credentials and personal identifiers redacted).
- [`SOCIAL_POST_CAPTIONS.md`](SOCIAL_POST_CAPTIONS.md) — Ready-to-post Taglish showcase captions.

---

## Honest Boundaries & Setup Notes

- **Personal Job-Discovery Tooling:** Runs on the developer's own self-hosted n8n instance, local SerpKit + SearXNG stack, Data Table, Google Sheet, and SMTP inbox—it does **not** auto-submit job applications or bypass login walls/anti-bot gates.
- **Public Search & Direct Feeds Only:** Mainstream board queries search publicly indexed pages via SerpKit/SearXNG; upstream public search engines can occasionally throttle back-to-back queries, which SerpKit mitigates via `3.5s` batching, non-empty SQLite caching, and `onError: continueRegularOutput` while all 10 direct feeds keep running.
- **Sanitized Export:** Before importing [`workflow/portfolio-mainstream-job-listings-tracker.json`](workflow/portfolio-mainstream-job-listings-tracker.json), run SerpKit (or update `Search Mainstream Boards (SerpKit)` URL to your host), create a 14-column `Portfolio_Job_Listings` Data Table (see [schema docs](docs/ARCHITECTURE_AND_SCHEMA.md)), and connect your Google Sheets OAuth2 and SMTP credentials.

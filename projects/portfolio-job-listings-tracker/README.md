# Portfolio & Mainstream Job Listings Tracker

![Portfolio & Mainstream Job Listings Tracker — Architecture & Technology Stack](assets/workflow-overview.svg)

[← Portfolio Home](../../README.md) · [All Case Studies](../../PROJECTS.md) · [Architecture & Scoring Schema](docs/ARCHITECTURE_AND_SCHEMA.md) · [Sanitized n8n Workflow JSON](workflow/portfolio-mainstream-job-listings-tracker.json) · [High-Res PNG Showcase](assets/architecture-showcase.png) · [Taglish Social Captions](SOCIAL_POST_CAPTIONS.md)

**Stage:** Active operational workflow (`21` nodes) running every 12 hours on the developer's self-hosted n8n instance (`7 / 7` passing runs from Nov 23–30, 2026; `238` deduplicated job listings persisted across `12+` source boards; `0` errors).

---

## Problem & Engineering Motivation

Checking 15+ remote and mainstream job boards manually every day wastes hours on duplicate cross-posts, boilerplate recruiter listings, and roles quietly locked to US-only or EU-only applicants—while LLM-based job scrapers unnecessarily spend tokens evaluating noisy, off-target descriptions.

**Portfolio & Mainstream Job Listings Tracker** replaces manual job board sweeps with a **zero-LLM-token, 8-branch parallel discovery and deterministic scoring pipeline**:

1. **8-Branch Parallel Multi-Source Ingestion (`18+` Boards):**
   - **7 Zero-Cost Direct API & RSS Branches:** Polls `n8n Community` (Discourse JSON), `Remotive` (REST API), `We Work Remotely` (XML RSS), `RemoteOK` (JSON API), `Jobicy — n8n` (API v2), `Jobicy — Automation` (API v2), and `Himalayas` (Jobs JSON API) in parallel at `$0` API cost.
   - **1 Grouped Mainstream Search Branch (`4` Serper Credits/Run):** Packs `LinkedIn Jobs`, `Indeed` / `PH Indeed`, `OnlineJobs.ph`, `Dynamite Jobs`, `PowerToFly`, `RemoteHub`, `Crossover`, `The Muse`, `Wellfound`, `Working Nomads`, `Remote Hunt`, and `Outsourcely` into just **4 site-scoped Boolean queries** (`tbs: "qdr:w"`, `num: 10`).
2. **Graceful Quota & Outage Resilience:** `Search Mainstream Boards (Serper)` is configured with `onError: continueRegularOutput` and downstream error-payload skipping—if Serper's 2,500 starter credits ever reach `0`, the workflow continues operating seamlessly across all 7 free direct API/RSS feeds without crashing.
3. **Canonical URL & Dual-Layer Deduplication:** Strips HTML entities and tracking query parameters (`utm_*`, `ref`, `source`, `trk`, `trackingId`), deduplicates within the live batch via `Set()`, and enforces cross-run idempotency against a 14-column **n8n Data Table (`Portfolio_Job_Listings`)** via `rowNotExists(job_key)`.
4. **Deterministic `0–100` Fit Rubric & PH/Worldwide Geo-Filter (`0` AI Tokens):** Scores listings in pure ES6+ JavaScript across Core (`n8n`, `AI Agents`, `AI Automation`), Specialty (`Voice AI / Retell / Vapi`, `Chatbots`, `Shopify`, `Make / Zapier`), and Stack (`OpenRouter / Groq`, `Claude`, `OpenAI`, `LangChain`, `Supabase / Postgres`, `Webhooks / REST`, `Python`, `JS/TS`) signals—awarding `+15` for Worldwide/Philippines/APAC roles, penalizing strict single-country locks (`-35`), and dropping unrelated staffing boilerplate (`-45`).
5. **Automated Resume Variant Routing & Dual Delivery:** Routes each net-new listing to the best-matching resume variant (`n8n & AI Agent`, `Full-Stack AI & Shopify`, `GTM & Business Automation`, or `Master Resume`), appends structured rows to a **Google Sheets** tracker, and sends an XSS-escaped **HTML Email Digest** via SMTP split into *PH / Worldwide Eligible* vs. *Other Regions*.

---

## Technology Stack

| Layer | Technology | Role in System |
|---|---|---|
| **Orchestration** | **n8n (`v1` Execution Engine)** | 21-node workflow with 12-hour cron + manual triggers, 8-way parallel fan-out, and 8-input `Merge` |
| **Scoring & Parsing** | **JavaScript (ES6+ `Code` Nodes)** | Multi-format JSON/RSS/SERP normalization, URL canonicalization, `0–100` regex rubric, and HTML digest builder |
| **Mainstream Search** | **Serper.dev Google Search API** | Site-scoped weekly search (`tbs: qdr:w`) across LinkedIn, Indeed, OnlineJobs.ph, Dynamite Jobs, Wellfound & 8+ boards |
| **Direct Job Feeds** | **REST JSON & XML RSS** | Direct integrations with Discourse (`community.n8n.io`), Remotive, We Work Remotely, RemoteOK, Jobicy v2, and Himalayas |
| **State & Deduplication** | **n8n Data Tables** | `Portfolio_Job_Listings` (14 columns) enforcing `rowNotExists` idempotency and persistent job history |
| **Application Tracker** | **Google Sheets API v4 (OAuth2)** | 11-column live tracker with automated Priority (`1 / 2 / 4`) and Resume Variant recommendations |
| **Alert Delivery** | **Purelymail SMTP** | Dispatches clean HTML email digests only when net-new qualifying roles are discovered |

---

## Verified Execution Evidence (November 23–30, 2026)

Read-only verification against the live n8n instance (`workflowId: Oap0mrahoMWyDCtN`, `dataTableId: MvDJBoceQAwAEGB7`) on November 30, 2026:

- **Execution Reliability:** **7 / 7 successful runs (`0` errors)** — 3 initial manual verification runs on Nov 23 (`#1447`, `#1448`, `#1459`) followed by automated 12-hour schedule trigger executions through Nov 30 (`#1546`, `#1755`, `#1927`, `#2381`).
- **Persisted Unique Roles:** **238 deduplicated job listings** stored in `Portfolio_Job_Listings` across **12+ distinct source boards** (including `OnlineJobs.ph`, `Working Nomads`, `Remotive`, `n8n Community`, `Indeed`, `We Work Remotely`, `LinkedIn`, `RemoteOK`, `Wellfound`, and `Jobicy`).
- **Token & Quota Footprint:** **0 LLM tokens** consumed across all runs; metered external usage is strictly bounded to **4 Serper credits per execution** (~240 credits/month at 12-hour intervals).

---

## Repository Contents

- [`assets/workflow-overview.svg`](assets/workflow-overview.svg) — Crisp vector architecture and technology stack map.
- [`assets/architecture-showcase.png`](assets/architecture-showcase.png) — High-resolution `3200×2240` (2x Retina) PNG showcase image for social posts and presentations.
- [`docs/ARCHITECTURE_AND_SCHEMA.md`](docs/ARCHITECTURE_AND_SCHEMA.md) — Node-by-node inventory, complete `0–100` scoring weights, resume routing rules, and 14-column Data Table / 11-column Google Sheets schemas.
- [`workflow/portfolio-mainstream-job-listings-tracker.json`](workflow/portfolio-mainstream-job-listings-tracker.json) — Sanitized, import-ready n8n workflow template (`active: false`, credentials and personal identifiers redacted).
- [`SOCIAL_POST_CAPTIONS.md`](SOCIAL_POST_CAPTIONS.md) — Ready-to-post Taglish showcase captions for LinkedIn, Facebook, and short-form posts.

---

## Honest Boundaries & Setup Notes

- **Personal Job-Discovery Tooling:** Runs on the developer's own self-hosted n8n instance, Data Table, Google Sheet, and SMTP inbox—it does **not** auto-submit job applications or bypass site login walls/anti-bot gates.
- **Public Search Snippets Only:** Mainstream board discovery (`LinkedIn`, `Indeed`, `OnlineJobs.ph`, etc.) queries publicly indexed Google search results via Serper (`site:` operators) rather than scraping authenticated user sessions; location fields on web-search snippets default to `Check listing` unless specified in the title/URL/snippet.
- **Sanitized Export:** Before importing [`workflow/portfolio-mainstream-job-listings-tracker.json`](workflow/portfolio-mainstream-job-listings-tracker.json), create a 14-column `Portfolio_Job_Listings` Data Table (see [schema docs](docs/ARCHITECTURE_AND_SCHEMA.md)) and connect your own Serper Header Auth, Google Sheets OAuth2, and SMTP credentials.

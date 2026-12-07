# Projects & Technical Case Studies

[← Portfolio home](README.md) · [Visual proof gallery](VISUAL_PROOFS.md) · [Project folders](projects/README.md) · [n8n workflow audit](N8N_WORKFLOW_AUDIT.md)

This catalog is organized around the business problem and engineering capability each project demonstrates. Every entry distinguishes implemented behavior, verified evidence, and remaining limitations.

## Featured systems

### 1. CommercePilot — Shopify AI Shopping Assistant

[**Technical case study**](projects/commercepilot) · [**Architecture visual**](projects/commercepilot/assets/workflow-overview.svg)

A Shopify-first AI shopping assistant that uses the merchant's own catalog, store-scoped conversation context, and live Shopify variant availability when stock questions require it. The wider platform includes Shopify App Proxy HMAC validation, Redis replay/rate controls, n8n orchestration, catalog sync, conversation persistence, and operational monitoring.

**Stack:** Shopify Admin GraphQL · Shopify App Proxy · Shopify Theme App Extension · React Router · TypeScript · Prisma · Supabase/PostgreSQL · n8n · Groq · Upstash Redis · Vercel.

**Evidence snapshot (November 1–21, 2026):** 44 successful assistant execution records. The current n8n draft has 42 nodes and the published active version has 37; the graphs differ. Catalog sync has 26 successes and 1 error across 27 records and is development-store-only. The health monitor has 277 execution records; the 200 most recent records retrieved were successful.

**Stage and limits:** Shopify app Preview deployment was marked READY in the November 20 project snapshot. This is a development-store project, not a paid-merchant production deployment. Location-level inventory still requires end-to-end acceptance testing.

### 2. AI Lead Qualification & Automation Platform

[**Technical case study**](projects/lead-management/n8n) · [**Architecture visual**](projects/lead-management/n8n/assets/workflow-overview.svg)

The active AwtomateAI website workflow captures inquiries, normalizes lead data, uses an OpenRouter-connected AI agent to qualify the lead, parses structured results, records the lead in Google Sheets, and routes high-value, qualified, and lower-value paths to Gmail actions and status updates.

**Stack:** n8n · Webhooks · OpenRouter · JavaScript · Gmail · Google Sheets.

**Evidence snapshot (November 1–21, 2026):** Current active workflow is 18 nodes and recorded 18 successful executions. Its active version matches the current draft. The public 14-node Phase 3 JSON is an older inactive variant; the current website workflow is separate. The follow-up monitor is also separate and inactive: its current 16-node graph differs from the older 15-node export.

**Stage and limits:** Operational on the developer's own business website, not a paid-client deployment. No conversion, revenue, or guaranteed uptime claim is made.

### 3. PropertyFix AI 2.0 — Maintenance Intelligence

[**Technical case study**](projects/propertyfix-ai) · [**Architecture and test visual**](projects/propertyfix-ai/assets/workflow-overview.svg)

A human-supervised maintenance intake and triage proof of concept. It preserves the original request, uses AI to suggest a category and priority, applies deterministic safety and confidence overrides, routes manager notifications, and persists a manager's approval/rejection decision.

**Stack:** n8n · n8n Form Trigger · Data Tables · OpenRouter · JavaScript · Gmail · Slack.

**Evidence snapshot (November 1–21, 2026):** Current connected workflow is 17 nodes and recorded 10 successful executions using synthetic test data. Regression tests include a negated-hazard case (#405) that remained routine and a sparks/smoke case (#406) that remained emergency.

**Stage and limits:** Internal proof of concept, not a tenant-facing service. Gmail/Slack notifications and approval responses were pinned or simulated in documented tests; a separate Slack credential delivery test succeeded, but delivery through the actual PropertyFix notification nodes still needs dedicated verification. It does not dispatch contractors or call emergency services.

### 4. Smart Scheduler V1 — AI-Assisted Email-to-Calendar

[**Technical case study**](projects/smart-scheduler) · [**Architecture and test visual**](projects/smart-scheduler/assets/workflow-overview.svg)

An AI-assisted Gmail-to-Google-Calendar workflow with structured event extraction, date/time and timezone validation, duplicate screening, calendar conflict checks, explicit approval, a final ledger/calendar recheck, and event persistence.

**Stack:** n8n · Gmail · Google Calendar · OpenRouter · JavaScript · Data Tables.

**Evidence snapshot (November 1–21, 2026):** Current connected workflow is 30 nodes and recorded 20 successful executions. Real event creation and ledger persistence were verified in execution #395; rejection stopped before writing in #385; a simulated post-approval conflict was blocked in #390.

**Stage and limits:** Active on the developer's own Gmail and Google Calendar account. The alert email node delivered successfully in test #398, but the actual Error Trigger was not fired. Sustained polling, concurrency, and load testing remain unverified.

### 5. SaaS CRM Suite — Multi-Workflow Revenue, Churn & Support Operations

[**Technical case study**](projects/saas-crm-suite) · [**Architecture visual**](projects/saas-crm-suite/assets/workflow-overview.svg)

An 8-workflow (`158`-node) operational SaaS CRM suite unifying inbound lead intake & AI qualification, daily follow-up sequences, customer onboarding & automatic lead conversion, churn risk monitoring, support ticket triage, an Admin Command Portal SPA & Header-Auth JSON mutation API, an executive daily KPI digest, and a suite-wide error alert handler around 4 shared n8n Data Tables and a 4-tab Google Sheets mirror.

**Stack:** n8n · n8n Data Tables · Webhooks & Forms · Tailwind + Alpine.js SPA · OpenRouter (`google/gemini-3.1-flash-lite`) · Google Sheets · Slack · Purelymail SMTP.

**Evidence snapshot (November 23, 2026):** All 8 active workflows match their current drafts and recorded 17 successful runs (`0` failures) using synthetic CRM records—including graceful deterministic fallback handling during an OpenRouter `402` credit-concurrency error (`#1474`). Follow-up execution `#1477` exited cleanly on `0` due leads, so overdue follow-up copy/SMTP dispatch still needs a live overdue-lead test.

**Stage and limits:** Active on the developer's self-hosted n8n instance with synthetic test records, not a paid-client deployment. Live `GET /crm/portal` currently embeds `crm-seed` in HTML prior to token entry and should be auth-gated before multi-tenant client use.

### 6. Zero-Leak Revenue & Executive Guardrail Suite

[**Technical case study**](projects/zero-leak-executive-guardrail) · [**Animated architecture visual**](projects/zero-leak-executive-guardrail/assets/AwtomateAI_Zero_Leak_Visual.gif)

A 5-workflow (`118`-node) revenue protection and executive approval suite built around 4 isolated n8n Data Tables (`ZL_Leads_Vault`, `ZL_Retry_Queue`, `ZL_Bookings`, `ZL_Audit_Log`). It persists raw inquiries before calling any LLM, runs Gemini primary triage with automatic OpenRouter failover and 15-minute DLQ self-healing retries, applies deterministic emergency keyword overrides, enforces a bot-safe two-phase approval gate (`GET /decision` read-only confirmation + `POST /commit` dispatch) to defeat Slackbot and email link-scanner prefetches, re-checks booking collisions immediately prior to email dispatch, and delivers a daily 7:30 AM `Asia/Manila` KPI brief.

**Stack:** n8n · n8n Data Tables · Webhooks & Forms · Google Gemini (`models/gemini-3-flash-preview`) · OpenRouter (`google/gemini-3.1-flash-lite`) · Purelymail SMTP · Slack · Python verification CLI.

**Evidence snapshot (November 24, 2026):** All 5 active workflows match their current drafts and passed 18 end-to-end test scenarios using synthetic prospect records (`10` vault leads, `0` dropped, `2/2` DLQ recoveries via execution `#1741`, `6` confirmed bookings, `4` security/conflict blocks, executive morning brief `#1754` delivered cleanly via SMTP and Slack, and `5/5` live checks passing in `verify_endpoints.py`).

**Stage and limits:** Active on the developer's self-hosted n8n instance with synthetic test records and developer-controlled notification sinks; not a paid-client deployment. Shared error handler `00` was verified via manual run `#1686`.

### 7. Portfolio & Mainstream Job Listings Tracker

[**Technical case study**](projects/portfolio-job-listings-tracker) · [**SerpKit Meta-Router**](projects/serpkit) · [**Architecture & tech visual (SVG)**](projects/portfolio-job-listings-tracker/assets/workflow-overview.svg) · [**High-res showcase (PNG)**](projects/portfolio-job-listings-tracker/assets/architecture-showcase.png)

An active 25-node multi-source remote job discovery and scoring pipeline running every 1 hour across 11 parallel ingestion branches (`10` free direct JSON/RSS APIs—n8n Community, Remotive, We Work Remotely, RemoteOK, Jobicy `n8n` & `automation`, Himalayas, Working Nomads, AI-Jobs.net, and NoDesk—plus `1` grouped SerpKit + local SearXNG search branch sweeping 35+ PH-friendly and global remote job boards & ATS portals including LinkedIn PH, OnlineJobs.ph, JobStreet PH, Kalibrr, Bossjob PH, VirtualStaff.ph, Indeed PH, Wellfound, Dynamite Jobs, Greenhouse, Ashby, and Lever). Strips HTML, product/directory URLs, and tracking query params (`utm_*`, `ref`, `trk`), evaluates deterministic `0–100` portfolio fit scores and Philippines/Worldwide geo-eligibility at `0` LLM token cost, enforces idempotency via `rowNotExists` in a 14-column n8n Data Table (`Portfolio_Job_Listings`), assigns a recommended resume variant in Google Sheets, and sends an XSS-escaped HTML SMTP digest.

**Stack:** n8n · JavaScript (ES6+ Code Nodes) · SerpKit + SearXNG · n8n Data Tables · REST JSON & XML RSS APIs · Google Sheets OAuth2 · Purelymail SMTP.

**Evidence snapshot (November 23–December 7, 2026):** Baseline 21-node workflow recorded `7 / 7` successful runs (`0` errors: `#1447`, `#1448`, `#1459`, `#1546`, `#1755`, `#1927`, `#2381`) and persisted **238 deduplicated job listings** across `12+` boards. On December 7, 2026, it was upgraded to 25 nodes on an hourly trigger, wired to local **SerpKit (`:8787`) + SearXNG (`:8888`)** with `0` Serper credit limits, and expanded to 10 direct feeds + 35+ boards/ATS portals with `0` validation warnings.

**Stage and limits:** Operational personal job-discovery pipeline on the developer's self-hosted n8n instance; does not auto-submit applications or scrape behind login walls. Supersedes the earlier inactive JobSpy/Airtable prototype under [`autonomous-job-sourcing`](projects/autonomous-job-sourcing) for live job tracking.

### 8. SerpKit — Open-Source Serper-Compatible AI Search Meta-Router

[**Technical case study**](projects/serpkit)

An MIT-licensed, Serper.dev-compatible search meta-router, SSRF-safe HTML-to-Markdown `/scrape` API, Web Playground & API Key Dashboard, Typer CLI, Python SDK, and MCP 2.x server (`MCPServer`), designed with an Open-Core `serpkit.plugins` boundary for commercial Pro extensions. Routes across `SearXNG`, `Brave Search`, `Tavily`, `Google Custom Search`, `Serper` passthrough, and `DuckDuckGo` fallback with SQLite TTL caching, SHA-256 hashed API keys, per-key RPM/credit limits, and circuit-breaker failover.

**Stack:** Python 3.12 · FastAPI · Pydantic v2 · httpx · BeautifulSoup4 · SQLite · Typer · Rich · MCP 2.x · SearXNG.

**Evidence snapshot (December 7, 2026):** **20 / 20** `pytest` unit & integration tests passing (mocked upstream HTTP transport) across API parity, batch limits, auth/key lifecycle, cache/TTL, failover, SSRF blocking, embedded SDK, and MCP tool registration; verified live on `:8787` backed by local WSL2 SearXNG (`:8888`) powering `Portfolio & Mainstream Job Listings Tracker`.

**Stage and limits:** Active local MIT developer runtime powering the developer's n8n job tracker; Pro capabilities (`batch > 5`, stealth proxy browser pools, Postgres/Redis) are defined as external `serpkit.plugins` extension interfaces.

---

## Leads, sales, and business research

### Pre-Call Account Intelligence & Signal Engine

[**Explore the project**](projects/account-intelligence-engine) · [**Try live demo**](https://www.awtomateai.com/tools/account-intel)

A live B2B pre-call research system for sales reps, agencies, and consultants. Accepts any company domain or work email, enforces DNS public-IP SSRF checks and Supabase rate limits, crawls public pages (`/`, `/pricing`, `/careers`, `/about`) plus Google News RSS, fingerprints HTML + DNS MX/TXT tech stacks, scores buying signals deterministically, and generates a cited 1-page brief and Slack Block Kit JSON.

**Stack:** Next.js · TypeScript · Node DNS · Groq · Supabase Rate Limiter · n8n · Slack Block Kit.

**Evidence and boundary:** Live public web demo deployed on `awtomateai.com/tools/account-intel`; accompanying n8n export is a sanitized template. Only inspects publicly reachable HTML, DNS, and news RSS (does not bypass authwalls).

### Campaign Research & Drafting Agent

[**Explore the project**](projects/campaign-research-agent) · [Setup](projects/campaign-research-agent/docs/setup.md) · [Validation](projects/campaign-research-agent/docs/validation.md)

A form-driven n8n system that researches supplied business websites with Crawl4AI, prepares evidence-checked outreach drafts using local Ollama, and stores them in a persistent review queue.

**Stack:** n8n Forms · HTTP Request · JavaScript · Serper · Crawl4AI · Python · PowerShell · Ollama · n8n Data Tables.

**Evidence and boundary:** 16 successful recorded executions in the November 1–20 window. Workflows are inactive and do not send messages. Supplied-website research was tested end-to-end; live search-provider acceptance remains a separate validation item.

### AI Business Automation Auditor

[**Explore the project**](projects/business-automation-auditor)

Two connected workflows gather business and website information, analyze possible automation opportunities, calculate an audit score, and prepare a report for human review.

**Stack:** Apify · Firecrawl · OpenRouter · Groq · Ollama · JavaScript · Google Sheets · n8n.

**Evidence and boundary:** In the November 1–20 history window, the parent workflow recorded 23 successes, 2 errors, and 1 cancellation; the website-audit engine recorded 39 successes and 7 errors. This remains a research prototype; recommendations need human verification.

### Business Opportunity Finder

[**Explore the project**](projects/business-opportunity-finder)

A research workflow that discovers businesses, reads websites, and prepares AI-assisted automation opportunity assessments for human review.

**Stack:** n8n · Google Maps discovery · Crawl4AI · OpenRouter · JavaScript · Google Sheets.

**Evidence and boundary:** The current 19-node n8n workflow is inactive and had one recorded error in the November 1–20 window. The public 17-node JSON is an earlier snapshot. Existing Google Sheets output is historical evidence, not proof of a continuously operating service. AI scores and recommendations are research suggestions, not verified business performance measurements.

## Customer support and property operations

### Automated Voice Inquiry & Support Dispatcher

[**Explore the project and workflow**](projects/voice-inquiry-dispatcher)

An authenticated audio request/response pipeline that normalizes uploaded audio, transcribes it with Whisper, prepares a response through an AI Agent with session memory, and synthesizes WAV audio with Piper.

**Stack:** n8n · Whisper · OpenRouter · AI Agent · Window Buffer Memory · Piper · JavaScript.

**Evidence and boundary:** The current source workflow is active. In the November 1–20 window, the 50 most recent retrieved execution records contained 35 successes and 15 errors (68 matching records existed in the full window). A fresh end-to-end audio acceptance test is required. This is not a PSTN telephone or call-transfer system.

### Anna AI — Intelligent Front Desk & Business Operations Agent

[**Explore the project**](projects/anna-omnichannel-receptionist)

A Groq-powered text receptionist prototype with session memory and Supabase conversation logging.

**Stack:** n8n · Groq · LangChain AI Agent · Window Buffer Memory · Supabase · JavaScript.

**Evidence and boundary:** A successful historical end-to-end text/Supabase execution is documented. The portfolio workflow is inactive; 9 of 19 recorded executions in the November 1–20 window succeeded. Calendar, Gmail, and voice actions remain separate validation items.

### Customer Engagement System

[**Explore the project**](projects/customer-engagement)

Two portfolio workflows explore customer-engagement monitoring and response management. Both are inactive and should be treated as design/prototype work unless a project-specific test is documented.

## Personal productivity

### Intelligent Gmail Manager

[**Explore the project**](projects/intelligent-gmail-manager)

A command-driven Gmail assistant for searching and reading messages, summarizing threads, classifying mail, and preparing cleanup proposals.

**Stack:** n8n · Gmail OAuth/API · JavaScript · Webhooks · MCP-assisted development.

**Evidence and boundary:** Three successful recorded tests. Read-only search and a simulated unauthorized Trash command were tested. The workflow is inactive and mailbox mutations remain disabled.

### Autonomous Job Sourcing & Application Drafting

[**Explore the project**](projects/autonomous-job-sourcing)

A research tool that discovers job listings, compares requirements with a candidate profile, scores fit, and prepares application drafts for human review.

**Stack:** n8n · JobSpy API · Airtable · AI scoring/drafting.

**Evidence and boundary:** Prototype; no automatic applications are submitted.

---

## Portfolio standards

- Public workflow exports are sanitized and intended for inspection, not one-click production use.
- Credentials, live webhook paths, private spreadsheet identifiers, and personal execution payloads are not published.
- A workflow marked active in n8n is not automatically a paid-client production deployment.
- Execution counts are dated history snapshots, not uptime or business-outcome metrics.
- Synthetic tests and simulated integrations are labeled.
- Preview deployments and development-store work are separated from production claims.
- The [visual proof gallery](VISUAL_PROOFS.md) distinguishes architecture maps, historical output screenshots, synthetic tests, and promotional artwork.
- The [n8n workflow alignment audit](N8N_WORKFLOW_AUDIT.md) records the connected inventory and known version differences.

[← Back to portfolio](README.md)

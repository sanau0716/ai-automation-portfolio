# Architecture, Scoring Rubric & Persistence Schemas

[← Back to Project Overview](../README.md) · [Sanitized Workflow JSON](../workflow/portfolio-mainstream-job-listings-tracker.json)

## 1. End-to-End Node Inventory (25 Nodes)

| Stage | Node Name | Type | Purpose & Engineering Design |
|---|---|---|---|
| Trigger | `Every 1 Hour` | `scheduleTrigger` | Fires every 1 hour (`:05` past the hour, `Asia/Manila`) for near-real-time discovery |
| Trigger | `Run Manually` | `manualTrigger` | Supports on-demand ad-hoc sweeps |
| Context | `Prepare Run Context` | `set` | Initializes run timestamp context and fans out to **11 parallel ingestion branches** |
| Source 1 | `Fetch n8n Community Jobs` | `httpRequest` | Polls Discourse JSON (`https://community.n8n.io/c/jobs.json`), skipping pinned/guideline threads |
| Source 2 | `Fetch Remotive Jobs` | `httpRequest` | Polls `https://remotive.com/api/remote-jobs` REST API |
| Source 3 | `Fetch We Work Remotely RSS` | `rssFeedRead` | Reads `https://weworkremotely.com/remote-jobs.rss` XML feed |
| Source 4 | `Fetch RemoteOK Jobs` | `httpRequest` | Polls `https://remoteok.com/api` JSON feed |
| Source 5 | `Fetch Jobicy n8n Jobs` | `httpRequest` | Polls Jobicy API v2 (`tag=n8n&count=50`) |
| Source 6 | `Fetch Jobicy Automation Jobs` | `httpRequest` | Polls Jobicy API v2 (`tag=automation&count=50`) |
| Source 7 | `Fetch Himalayas Jobs` | `httpRequest` | Polls `https://himalayas.app/jobs/api?limit=50` |
| Source 8 | `Fetch Working Nomads Jobs` | `httpRequest` | Polls `https://www.workingnomads.com/api/exposed_jobs/` JSON API |
| Source 9 | `Fetch AI-Jobs.net RSS` | `rssFeedRead` | Reads `https://ai-jobs.net/feed/` XML feed |
| Source 10 | `Fetch NoDesk Remote Jobs RSS` | `rssFeedRead` | Reads `https://nodesk.co/remote-jobs/index.xml` XML feed |
| Sub-Merge | `Merge Extra Feeds` | `merge` | Combines `AI-Jobs.net` + `NoDesk` RSS streams (`numberInputs: 2`) into `Merge All Sources` input 10 |
| Source 11a | `Build Mainstream & Niche Queries` | `code` | Packs **35+ PH-friendly & global remote job boards and ATS portals** into **10 site-scoped Boolean queries** (`tbs: "qdr:w"`, `num: 10`) |
| Source 11b | `Search Mainstream Boards (SerpKit)` | `httpRequest` | Executes the 10 SerpKit POST searches (`http://127.0.0.1:8787/search`, `3500 ms` batch interval) routed to local SearXNG with SQLite caching and `onError: continueRegularOutput` |
| Fan-in | `Merge All Sources` | `merge` | Consolidates all 10 input slots (`numberInputs: 10`, covering all 11 upstream branches) |
| Scoring | `Normalize & Score Portfolio Fit` | `code` | Strips HTML, skips generic `n8n.io`/directory pages, canonicalizes URLs (`utm_*`, `ref`, `source`, `trk`, `trackingId`), scores `0–100` deterministically, checks PH/Worldwide geo-eligibility, and drops noise (`< 25` or missing core/specialty match) |
| Dedupe | `Check New Job Listings` | `dataTable` | `rowNotExists` check on `job_key` against `Portfolio_Job_Listings` |
| Persist | `Save New Jobs to Data Table` | `dataTable` | Upserts newly discovered roles into `Portfolio_Job_Listings` |
| Digest | `Build Job Digest Email` | `code` | Escapes HTML safely and builds a two-section digest separating **PH / Worldwide Eligible** matches from **Region-Restricted** roles |
| Notify | `Send Job Alert Digest` | `emailSend` | Sends HTML digest via SMTP only when `jobs.length > 0` |
| Transform | `Map Job for Google Sheet` | `set` | Assigns Priority tier (`1 - Top Match`, `2 - Check Fit`, `4 - Skip / Closed`) and routes the **Recommended Resume** variant |
| Tracker | `Append New Jobs to Google Sheet` | `googleSheets` | Appends structured tracker rows to Google Sheets via OAuth2 |
| Docs | `Sticky Note` | `stickyNote` | Embedded in-canvas documentation |

---

## 2. Deterministic Portfolio Fit Scoring Rubric (`0–100` pts, `0` LLM Tokens)

Unlike LLM-scored job scrapers that burn tokens on every listing (including irrelevant boilerplate), `Normalize & Score Portfolio Fit` evaluates every listing deterministically in JavaScript:

### Core Domain Rules (`+20` to `+30` pts each)
- `n8n` (`\bn8n\b`) → **`+30`**
- `ai automation specialist` / `automation specialist` → **`+20`**
- `ai agent` / `agentic` → **`+25`**
- `ai automation` → **`+25`**
- `workflow automation` / `ai workflow` → **`+20`**

### Specialty Rules (`+10` to `+15` pts each)
- `voice ai` (`voice ai`, `vapi`, `retell`, `whisper`) → **`+15`**
- `ai receptionist` (`receptionist`) → **`+15`**
- `chatbot` / `shopping assistant` → **`+15`**
- `shopify` → **`+12`**
- `make.com` / `integromat` → **`+12`**
- `zapier` → **`+10`**

### Supporting Stack Rules (`+5` to `+8` pts each)
- `openrouter` / `groq` → **`+8`**
- `openai` → **`+6`**
- `claude` / `anthropic` → **`+6`**
- `langchain` / `langgraph` → **`+6`**
- `supabase` / `postgres` → **`+6`**
- `webhooks` / `rest api` → **`+6`**
- `python` → **`+5`**
- `javascript` / `typescript` → **`+5`**

### Modifiers, Noise Penalties & Geo-Eligibility
- **Title Match Bonus (`+15`):** Awarded when `n8n`, `automation`, `ai agent`, `agentic`, `workflow`, `ai engineer`, `chatbot`, `voice ai`, or `specialist` appears alongside AI/automation keywords in the job title.
- **Unrelated Boilerplate Penalty (`-45`):** Penalizes generic staffing boilerplate (e.g., `Lemon.io` non-AI listings) and unrelated roles (`Swift`, `Magento`, `.NET`, `Rails`, `iOS`, `Android`, `Accounting`, `Nurse`, `Recruiter`) that mention "automation" only in company footers.
- **Philippines / Worldwide / APAC Geo Check:**
  - Explicit `Worldwide`, `Anywhere`, `Global`, `Philippines`, `APAC`, `Asia`, `Any time zone`, `Manila`, `Cebu`, or PH-dedicated boards (`ph.linkedin.com`, `ph.indeed.com`, `ph.jobstreet.com`, `onlinejobs.ph`, `kalibrr.com`, `bossjob.ph`, `virtualstaff.ph`, `glints.com/ph`) → **`+15`** (`geo_eligible = true`)
  - Neutral `Remote` without country lock → **`+5`** (`geo_eligible = true`)
  - Strict single-region lock (`US only`, `UK only`, `Canada only`, `EU only`, `LATAM only`, country-locked subdomains such as `in.indeed.com`, `in.linkedin.com`, `uk.indeed.com`, etc.) without global/PH override → **`-35`** (`geo_eligible = false`)
- **Minimum Gate:** Requires at least one Core/Specialty match and `finalScore >= 25` (clamped `0–100`), sorted with `geo_eligible` first, then `fit_score` descending.

### Deterministic Resume Variant Router (`Map Job for Google Sheet`)
- `shopify | next.js | react | full-stack | supabase | python` → **`Full-Stack AI & Shopify Resume`**
- `gtm | outbound | marketing | seo | crm | hubspot | make | zapier` → **`GTM & Business Automation Resume`**
- `n8n | ai agent | voice | receptionist | chatbot` → **`n8n & AI Agent Resume`**
- Fallback → **`Master Resume`**

---

## 3. `Portfolio_Job_Listings` n8n Data Table Schema (14 Columns)

| Column | Type | Role |
|---|---|---|
| `job_key` | `string` | Primary deduplication key (tracking-stripped canonical URL or `source:title:company` fallback) |
| `source` | `string` | Originating board (`n8n Community`, `OnlineJobs.ph`, `JobStreet PH`, `LinkedIn`, `Greenhouse ATS`, etc.) |
| `title` | `string` | Cleaned job title |
| `company` | `string` | Hiring company or board poster |
| `location` | `string` | Normalized location / region text |
| `geo_eligible` | `boolean` | `true` when open to Worldwide / APAC / Philippines |
| `salary` | `string` | Extracted pay range or `Not listed` |
| `url` | `string` | Direct job listing URL |
| `published_at` | `string` | Source publication timestamp / relative date |
| `fit_score` | `number` | Deterministic score (`25–100`) |
| `matched_skills` | `string` | Comma-separated matched rubric keywords |
| `snippet` | `string` | Cleaned 280-char plain-text summary |
| `status` | `string` | Initialized as `new` |
| `found_at` | `date` | ISO-8601 discovery timestamp |

---

## 4. Google Sheets Tracker Columns (11 Columns)

`Priority` · `Application Status` · `Fit Score` · `Job Title` · `Company / Poster` · `Source Board` · `Location / Eligibility` · `Pay / Rate` · `Recommended Resume` · `Direct Job Link` · `Apply Instructions & Notes`

# SerpKit — Open-Source Serper-Compatible AI Search Meta-Router, Scraper & MCP Server

[← Portfolio Home](../../README.md) · [All Case Studies](../../PROJECTS.md) · [Job Tracker Integration](../portfolio-job-listings-tracker/README.md)

**License:** MIT (Open-Core architecture with `serpkit.plugins` extension points for commercial Pro modules) · **Stack:** Python 3.12 · FastAPI · Pydantic v2 · httpx · BeautifulSoup4 · SQLite · Typer · Rich · MCP 2.x (`MCPServer`) · SearXNG

---

## Problem & Engineering Motivation

AI agent workflows and n8n pipelines frequently rely on commercial SERP APIs like Serper.dev—which enforce strict one-time or monthly credit limits (e.g., 2,500 credits) and fail whenever a single upstream provider hits rate limits.

**SerpKit** provides a **100% Serper.dev-compatible drop-in REST API** (`POST /search`, `/news`, `/images`, `/places`, `/scrape`) that sits in front of multiple search backends (`SearXNG`, `Brave Search`, `Tavily`, `Google Custom Search`, `Serper` passthrough, and zero-key `DuckDuckGo` fallback) with **SQLite TTL caching**, **circuit-breaker failover**, **SSRF-safe HTML-to-Markdown scraping**, a **Web Playground & Key Dashboard**, a **CLI / Python SDK**, and a **built-in MCP Server**.

---

## Key Architecture & Capabilities

1. **Drop-In Serper.dev REST Parity + Meta-Router Failover:**
   - Accepts standard Serper payloads (`q`, `gl`, `hl`, `location`, `num`, `page`, `tbs`, `autocorrect`) and `X-API-KEY` / `Authorization: Bearer` headers, returning normalized Serper JSON (`searchParameters`, `organic`, `answerBox`, `news`, `images`, `places`, `credits`) plus observability headers (`X-SerpKit-Provider`, `X-SerpKit-Cache`, `X-SerpKit-Latency-Ms`).
   - Automatically fails over across configured providers in priority order using a configurable consecutive-failure circuit breaker (`SERPKIT_CIRCUIT_BREAKER_THRESHOLD` / cooldown) and avoids caching empty `0`-result responses.
2. **SQLite TTL Cache, Hashed API Keys & Rate Limiting:**
   - Caches search and scrape responses in SQLite (`WAL` mode) via SHA-256 canonical request keys, slashing duplicate upstream calls across retries and scheduled automations.
   - Issues API keys stored strictly as SHA-256 hashes with per-minute sliding-window RPM rate limits, monthly credit quotas, and request logs.
3. **SSRF-Protected `/scrape` Endpoint:**
   - Converts web pages into clean LLM-ready Markdown, plain text, OpenGraph metadata, and outbound links (`BeautifulSoup4` + `html2text`), while blocking `file://`/non-HTTP schemes, `localhost`, loopback, link-local (`169.254.0.0/16`), and private RFC-1918 IP ranges.
4. **Web Playground, Typer CLI, Python SDK & MCP 2.x Server:**
   - Built-in dark-mode **Playground & Key Dashboard** served at `/` with live cURL generation, provider health status, cache purge, API key CRUD, and request logs.
   - **`serpkit` CLI & Python SDK:** `serpkit serve`, `search`, `news`, `images`, `scrape`, `providers`, `keys`, `cache`, plus sync/async `SerpKitClient` / `AsyncSerpKitClient` (HTTP or embedded in-process mode).
   - **Built-in MCP Server (`serpkit mcp`):** Registers `web_search`, `news_search`, `image_search`, `places_search`, and `scrape_url` via `mcp.server.mcpserver.MCPServer`.
5. **Open-Core Pro Extension Boundary:**
   - MIT Core defines `SearchProvider`, `ScraperBackend`, `RouterMiddleware`, `StorageBackend`, and `SerpKitPlugin` entry points (`serpkit.plugins`), gating Pro-scale capabilities (e.g., `batch > 5` queries or external stealth Playwright/proxy scraping) cleanly via `402` responses without restricting core MIT self-hosting.

---

## Verified Test & Production Integration Evidence (December 7, 2026)

- **Automated Test Suite (`pytest -v`):** **20 / 20 tests passing** across API endpoints, Serper schema parity, batch limits, auth & admin key management, SQLite cache/TTL/rate-limits, circuit-breaker failover, HTML-to-Markdown + SSRF blocking, embedded SDK, and MCP 2.x tool registration (upstream HTTP calls mocked via `httpx.MockTransport`).
- **Live Self-Hosted Stack Integration:** Connected to a local WSL2 **SearXNG** instance (`:8888`, JSON API enabled) and wired into [**Portfolio & Mainstream Job Listings Tracker**](../portfolio-job-listings-tracker/README.md) (`Oap0mrahoMWyDCtN`) on `:8787`, replacing Serper.dev with zero token limits and returning live targeted **AI Automation Specialist + n8n** results across LinkedIn PH, OnlineJobs.ph, Indeed, Himalayas, and Remotive.

---

## Honest Boundaries

- **Upstream Search Dependencies:** Without paid BYO API keys (`Brave`, `Tavily`, `Google CSE`, `Serper`), zero-key public search engines (`DuckDuckGo` HTML or public `SearXNG` upstream engines) can enforce anti-bot or rate-limit gates if queried too aggressively; SerpKit mitigates this with SQLite caching and spaced batching, and never attempts CAPTCHA solving/bypassing.
- **Open-Core Scope:** MIT Core includes SQLite storage, HTTP scraping, and sync batching up to `5` queries; distributed Redis/Postgres storage, residential proxy rotation, and async batch queues are designed as external `serpkit.plugins` Pro extensions.

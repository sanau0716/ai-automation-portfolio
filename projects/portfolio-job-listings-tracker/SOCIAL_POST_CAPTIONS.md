# Taglish Showcase Captions — Portfolio & Mainstream Job Listings Tracker

[← Back to Project Overview](README.md) · [High-Res PNG Image to Attach](assets/architecture-showcase.png)

Pair any of the captions below with [`assets/architecture-showcase.png`](assets/architecture-showcase.png) when posting on LinkedIn, Facebook, or X/Threads.

---

## Option 1: LinkedIn / Portfolio Showcase (Relatable + Technical)

Nakakapagod din mag-open ng 15+ job boards araw-araw, tapos pagkabasa mo ng buong job description… *"US-only"* pala. 😅

Kaya instead of manually hunting for roles, I engineered my own **Portfolio & Mainstream Job Listings Tracker** in **n8n** — with **0 AI/LLM token spend**.

Every 12 hours, kusa siyang nagha-hunt, nagfi-filter, at nag-oorganize ng remote **n8n, AI Automation, at AI Agent** roles across **8 parallel branches**:

🔎 **18+ Job Sources in Parallel** — Kumukuha ng fresh listings mula sa 7 free direct APIs/RSS (`n8n Community`, `Remotive`, `We Work Remotely`, `RemoteOK`, `Jobicy`, `Himalayas`) + 4 grouped `Serper` Google queries (`LinkedIn`, `Indeed`, `OnlineJobs.ph`, `Dynamite Jobs`, `Wellfound`, `Working Nomads`, at iba pa).
🎯 **Deterministic Fit Scoring (0–100)** — Pure JavaScript regex rubric na nag-i-score base sa actual portfolio stack ko (`n8n`, `AI Agents`, `Voice AI / Retell`, `Shopify`, `Supabase`, `Python/TS`, `REST APIs`) — `$0` LLM token cost.
🌏 **PH / Worldwide Eligibility Engine** — Automatic `+15` boost sa Worldwide/Philippines/APAC roles, `-35` penalty sa US/UK/EU-only locks, at `-45` filter laban sa unrelated staffing boilerplate.
🧹 **Idempotent Deduplication** — Canonical URL stripping (`utm_*`, `trk`, `ref`) + **n8n Data Table** (`rowNotExists`) para walang paulit-ulit na job post (`238` unique roles tracked across `7/7` passing runs).
📄 **Auto Resume Routing + Dual Delivery** — Automatic na pumipili kung aling Resume Variant ang bagay sa role, sine-save sa **Google Sheets** tracker, at nagpapadala ng clean **HTML Email Digest** via SMTP.

Full architecture breakdown & sanitized n8n workflow JSON on GitHub:
🔗 https://github.com/sanau0716/ai-automation-portfolio/tree/main/projects/portfolio-job-listings-tracker

#n8n #AIAutomation #WorkflowEngineering #RemoteWorkPH #AIAgents #JavaScript #BuildInPublic #PinoyTech

---

## Option 2: Facebook / Tech & Freelancer Communities (Conversational Taglish)

Yung gusto mo lang mag-apply sa remote AI & automation jobs, pero ubos na oras mo kaka-scroll sa LinkedIn, Indeed, OnlineJobs.ph, at iba't ibang remote job boards… tapos kalahati pa hindi open sa Philippines. 💀

So ginawan ko na lang ng sariling 21-node system sa **n8n**: **Portfolio & Mainstream Job Listings Tracker**.

Ganito siya gumana behind the scenes (runs automatically every 12 hours, **0 AI tokens used**):
✅ Sabay-sabay naghahanap across **18+ job boards** (7 free REST/RSS feeds + 4 grouped Serper web searches)
✅ May sariling **0–100 Fit Score** sa JavaScript — sine-check kung match talaga sa stack ko (`n8n`, `AI Agents`, `Voice AI`, `Shopify`, `APIs`)
✅ Auto-filter para unahin ang **PH / Worldwide / APAC** remote listings
✅ Zero duplicates dahil naka-check muna sa **n8n Data Table** (`238` unique roles na yung naka-log!)
✅ Kusa pang namimili kung anong **Resume Variant** ang gagamitin ko bago i-save sa **Google Sheets** + mag-send ng **Email Digest** sa inbox

At kung maubos man yung free Serper search credits? Hindi magka-crash yung workflow dahil may graceful fallback (`continueRegularOutput`)—tuloy-tuloy pa rin yung 7 free job APIs! 🚀

Check out the full architecture & open-source n8n template on GitHub:
👉 https://github.com/sanau0716/ai-automation-portfolio/tree/main/projects/portfolio-job-listings-tracker

#n8n #AIAutomation #RemoteWorkPH #OnlineJobsPH #AutomationPH #PinoyFreelancer #WorkSmarter

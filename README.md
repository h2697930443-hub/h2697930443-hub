# Ye Hong (YG) — One-Person Full-Stack Product, Data/Quant Automation & Industrial QA Engineer

[English](README.md) | [简体中文](README.zh-CN.md)

**One person. Full product lifecycle.** I take digital products from **UI/UX interaction design** and **responsive frontend / WeChat Mini-Programs** through **backend APIs, payment & multi-ledger systems, Python data scraping & quantitative risk engines, Cloudflare edge deployment, and industrial QA automation**—shipping clean, tested, production-ready systems with zero handoff friction.

- **Portfolio & 1-Page PDF Resume**: Hosted in `h2697930443-hub.github.io` (`index.html` + `Ye_Hong_CV_AI_Automation.pdf`)
- **Direct Email**: `h2697930443@gmail.com` · **Timezone**: UTC+8 (Async-first, written-clear collaboration)

---

## Complete Engineering Portfolio (7 Public Repositories)

| Repository | Domain | Core Architecture & Real Code Included | Verified Proof |
| :--- | :--- | :--- | :--- |
| **`hospitality-miniprogram-platform`** | Full-Stack Mini-Program + React/Vite Admin | 19-page Mini-Program, React 18 + Vite ops portal (`Orders.jsx`, `Members.jsx`, `WineStorage.jsx`), WeChat Pay idempotent webhook (`orderService.js`), 4 isolated ledgers, half-unit voucher guard (`voucher-rules.js`), thermal printer bridge, **4 sanitized UI screenshots**. | **91/91** automated tests passing |
| **`quant-market-radar-edge`** | Data Scraping, Quantitative Screening & Edge Caching | Daily scan of **5,388 equities × 18 strategies** (`collect.py`, `indicators.py`, `strategies.py`, `picks.py`, `build.py`), empirical out-of-sample attribution, Cloudflare Workers 600s edge-cache static publishing. | **5,388 × 18** daily pipeline |
| **`quant-risk-gate-engine`** | Quantitative Risk Gates & Statistical Falsification | US equities pre-trade risk gates (`us_risk.py`, NY timezone cutoff, `-2%` daily drawdown breaker, stop-distance sizing, `SPY < MA20` filter), A-share dual-leg 7 risk gates (`etf_state.py`), exact tick math (`limits.py`), Bonferroni falsification. | **30/30** risk-gate tests + **15/15** paper tests |
| **`appstore-intelligence-monitor`** | Data Scraping & Unattended Daemon Ops | Pluggable Python adapter framework (`base.py`, `apps.py`, `appdetail.py`, `appreviews.py`), rank-prioritized 10-page RSS review crawler, `legal_empty` vs `error_empty` coverage auditing, macOS `launchd` fleet. | **77/77** automated tests passing |
| **`automotive-cockpit-adb-qa`** | Industrial Automotive QA Automation | 3 years at Megatronix (C673/S07 smart cockpit): ADB + `uiautomator` XML hierarchy parser, **4-language overseas localization** (Danish, Russian, etc.) glossary audit & truncation detector (`adb_ui_auditor.py`). | 3 yrs industrial production QA |
| **[`venue-booking-qa-demo`](https://github.com/h2697930443-hub/venue-booking-qa-demo)** | Full-Stack Booking + Concurrency QA | Mobile-first venue booking web application paired with deterministic double-booking & edge-case QA test suite. | Live public repo |
| **[`exposure-report`](https://github.com/h2697930443-hub/exposure-report)** | Python Data Pipeline & Reporting | Automated public-asset ingestion, deduplication, normalization, and structured report generation. | Live public repo |

---

## Core Technical Stack

- **Frontend & UI/UX**: React, Next.js, TypeScript, Vite, Tailwind CSS, HTML5/CSS3, WeChat Mini-Programs, interactive prototypes, motion product demos.
- **Backend, Payments & Edge**: Python, Node.js, REST APIs, WeChat Pay webhook idempotency, multi-ledger accounting schemas, Cloudflare Workers, SQLite/SQL, ETL & scraping pipelines.
- **AI, Automation & Orchestration**: LLM workflow engineering, n8n / Make automation, macOS `launchd` daemon fleets (20+ unattended services).
- **Quality Assurance & Testing**: Pytest, Node test runner, concurrency & risk-gate harnesses, Android ADB + `uiautomator` multi-language UI verification.

---

*B.S. in Computer Science (Harbin Finance University, 2019–2023) · Incoming M.S. in Software Engineering (Universiti Putra Malaysia, early 2027).*

# Ye Hong (YG) — One-Person Full-Stack Product, Quantitative Engineering & Multi-Agent Systems Builder

[English](README.md) | [简体中文](README.zh-CN.md) | [Live Portfolio](https://h2697930443-hub.github.io) | [Live Market Radar](https://fukuan.online)

I design, code, test, and ship complete production systems end-to-end as a one-person full-stack team — spanning **A-Share & US Quantitative Execution/Verification Engines**, **Commercial WeChat Mini-Programs + React/Vite Admin Consoles**, **Multi-Agent Orchestration Hubs**, **Cloudflare Edge Data Pipelines**, and **Industrial Automotive QA Automation** (3 years at Megatronix).

---

## Flagship Crown-Jewel Repositories (Sanitized Production Code + Tests + Visuals)

| Flagship Repository | Domain | Verified Production Metrics & Real Code Included |
|---|---|---|
| [**a-share-short-term-quant-engine**](https://github.com/h2697930443-hub/a-share-short-term-quant-engine) | Quantitative Trading & ML | **19 real Python modules + 25/25 tests** · 5-pillar selection logic · 6-dim Walk-Forward Radar (**AUC 0.888, Hit@5 83.3%**) · 50k MTM **+18.93% vs +13.82%** (-6.74% DD) · 500x Monte Carlo placebo |
| [**hospitality-miniprogram-platform**](https://github.com/h2697930443-hub/hospitality-miniprogram-platform) | Full-Stack Mini-Program & React | **50 real sanitized files + 5 Retina UI screenshots** · AA Poker Bar + UNO Bar · 4 isolated asset ledgers · WeChat Pay idempotency · Dual-end voucher guard · **91/91 + 13 regression suites** |
| [**multi-agent-orchestration-hub**](https://github.com/h2697930443-hub/multi-agent-orchestration-hub) | Multi-Agent AI Systems | **13 real Node.js/Python modules** · Cloud+Local Zero-Copy Drive Bus · Task-ID State Machine · Adversarial Red-Team Dual-Audit · Feishu 60s Bridge · **45 macOS LaunchAgents** |
| [**quant-market-radar-edge**](https://github.com/h2697930443-hub/quant-market-radar-edge) | Data Pipeline & Edge Web | **11 real Python modules** · **5,388 equities × 18 screening strategies** · 488×260d walk-forward falsification · Live Cloudflare Worker (`600s` TTL) at [fukuan.online](https://fukuan.online) |

## Additional Production Engineering Repositories

| Repository | Focus | Highlights |
|---|---|---|
| [**quant-risk-gate-engine**](https://github.com/h2697930443-hub/quant-risk-gate-engine) | Multi-Market Risk Gates | **13 real Python modules + 30/30 tests** · US ORB + Alpaca Paper 15/15 PASS + A-Share 7-layer dual-leg ETF risk gates |
| [**appstore-intelligence-monitor**](https://github.com/h2697930443-hub/appstore-intelligence-monitor) | Scraping & Observability | **21 real Python modules + 8 test suites (77/77 PASS)** · Adapter architecture · Silent-failure & 15% legal-empty coverage audit |
| [**automotive-cockpit-adb-qa**](https://github.com/h2697930443-hub/automotive-cockpit-adb-qa) | Industrial QA Automation | Android ADB + `uiautomator` XML parser for 4-language smart cockpit localization QA (C673/S07) |
| [**venue-booking-qa-demo**](https://github.com/h2697930443-hub/venue-booking-qa-demo) | Concurrency QA | Booking race-condition verification & automated regression harness |
| [**exposure-report**](https://github.com/h2697930443-hub/exposure-report) | Data Deduplication | Python public-asset deduplication & exposure-surface reporting pipeline |

---

## Core Tech Stack
- **Languages**: Python, JavaScript / TypeScript, SQL, Bash
- **Frontend & Mini-Program**: React 18, Vite, Tailwind CSS, WeChat Mini-Program (WXML/WXSS/JS), HTML5/CSS3
- **Backend & Cloud**: Node.js (ESM/CloudBase), Cloudflare Workers, Serverless SCF, REST APIs, WeChat Pay Callbacks
- **Quant & AI Systems**: Pandas, NumPy, LightGBM / Scikit-Learn, Multi-Agent Orchestration, LLM Semantic Pipelines, Adversarial Auditing
- **QA & Automation**: Pytest, `node --test`, Android ADB / `uiautomator`, Browser CDP, macOS `launchd` Watchdogs

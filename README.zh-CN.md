# 洪晔（Ye Hong / YG）— 单人全栈产品、数据量化自动化与工业级 QA 工程师

[English](README.md) | [简体中文](README.zh-CN.md)

**一个人，跑通完整产品闭环。** 我独立覆盖从 **UI/UX 交互设计、响应式前端 / 微信小程序开发** 到 **后端 API、支付与多账本系统、Python 数据采集与量化风控引擎、Cloudflare 边缘部署及工业级自动化测试** 的全链路交付，减少跨角色沟通损耗，确保交付即可上线。

- **在线作品集与一页英文 PDF 简历**：托管于 `h2697930443-hub.github.io`（含 `index.html` 与 `Ye_Hong_CV_AI_Automation.pdf`）
- **联系邮箱**：`h2697930443@gmail.com` · **时区**：UTC+8（纯文字异步高效协作）

---

## 全部核心工程项目矩阵（7 个公开仓库）

| 仓库名称 | 赛道领域 | 核心架构与已脱敏真实源码 | 实测验证指标 |
| :--- | :--- | :--- | :--- |
| **`hospitality-miniprogram-platform`** | 商业小程序全栈 + React/Vite 后台 | 双门店 19 页小程序、React 18 + Vite 运营后台（`Orders.jsx`、`Members.jsx`、`WineStorage.jsx`）、微信支付幂等入账（`orderService.js`）、四套独立流水账本、酒券半张整数防刷引擎（`voucher-rules.js`）、热敏小票打印联动、**4 张前后端脱敏截图**。 | **91/91** 回归测试全通过 |
| **`quant-market-radar-edge`** | 市场数据抓取、策略筛选与边缘缓存 | 日频 **5,388 股 × 18 策略** 抓取与评分流水线（`collect.py`、`indicators.py`、`strategies.py`、`picks.py`、`build.py`）、样本外真实归因结论、Cloudflare Workers 600s 边缘静态缓存。 | **5,388 × 18** 日频全量扫描 |
| **`quant-risk-gate-engine`** | 量化硬风控闸门与统计证伪 | 美股下单前硬风控（`us_risk.py`，纽约时区切日、`-2%` 日亏熔断、止损定量、`SPY < MA20` 过滤）、A 股双腿 7 道硬风控（`etf_state.py`）、精确涨跌停十进制算法（`limits.py`）、51 组 Bonferroni 统计证伪。 | **30/30** 风控单测 + **15/15** 模拟盘测试 |
| **`appstore-intelligence-monitor`** | 数据采集与无人值守守护进程 | 插件化 Python 采集适配器架构（`base.py`、`apps.py`、`appdetail.py`、`appreviews.py`）、按排名优先的 10 页 RSS 评论抓取、`legal_empty` 与 `error_empty` 覆盖率审计、macOS `launchd` 服务集群。 | **77/77** 自动化测试全通过 |
| **`automotive-cockpit-adb-qa`** | 车载智能座舱工业级 QA 自动化 | 镁佳科技 3 年车载测试实战（C673/S07 出海座舱）：ADB + `uiautomator` 控件树解析、**海外四国语言**（丹麦语、俄语等）翻译表核验与文本截断检测（`adb_ui_auditor.py`）。 | 3 年车机量产测试沉淀 |
| **[`venue-booking-qa-demo`](https://github.com/h2697930443-hub/venue-booking-qa-demo)** | 全栈预约流 + 并发边界测试 | 移动端优先的场馆预约应用，配套防重复预订与并发状态不变量 QA 测试脚本。 | 已公开仓库 |
| **[`exposure-report`](https://github.com/h2697930443-hub/exposure-report)** | Python 数据清洗与报告流水线 | 自动化公网资产采集、去重标准化与结构化报告生成流水线。 | 已公开仓库 |

---

## 核心技术栈

- **前端与 UI/UX**：React、Next.js、TypeScript、Vite、Tailwind CSS、HTML5/CSS3、微信小程序、交互原型与动效演示。
- **后端、支付与边缘计算**：Python、Node.js、REST API、微信支付回调幂等、多账本财务设计、Cloudflare Workers、SQLite/SQL、数据抓取与 ETL。
- **AI 与自动化编排**：LLM 工作流工程、n8n / Make 自动化、macOS `launchd` 后台服务编排（20+ 无人值守服务）。
- **质量保障与自动化测试**：Pytest、Node 原生测试框架、并发/风控闸门测试套件、Android ADB + `uiautomator` 多语种 UI 自动化核验。

---

*哈尔滨金融学院 计算机科学与技术 本科（2019–2023）· 马来西亚博特拉大学（UPM）软件工程硕士拟入学（2027 年初）。*

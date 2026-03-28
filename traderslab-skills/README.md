# 🧠 TradersLAB Skills

A collection of custom AI skills built for [Claude](https://claude.ai) (Anthropic) — designed for trading, investment analysis, financial modeling, and community management.

These skills power the **TradersLAB** ecosystem: a Brazilian trading and investment education community focused on B3 (Brazilian exchange), US equities, and crypto markets.

> Each skill is a self-contained `SKILL.md` file that can be used as a system prompt in any LLM or loaded directly into Claude Cowork / Claude Desktop.

---

## Skills Overview

### 🔴 Trading & Market Analysis

| Skill | Description |
|-------|-------------|
| [**aspone**](skills/aspone/) | Multi-agent trade decision pipeline (B3, US, crypto). Analyzes charts, sentiment, news, and fundamentals. Bull vs Bear debate → BUY/SELL/HOLD with entry, TP, SL, and position sizing. |
| [**price-action**](skills/price-action/) | Chart reading — price action, supply/demand zones, moving averages, reversal patterns. Formats community updates for WhatsApp. |
| [**pdf-trading**](skills/pdf-trading/) | Analyzes trading and investment PDFs (reports, earnings, research, minutes) and extracts what matters most for investment decisions and risk management. |

### 📊 Quantitative & Financial Modeling

| Skill | Description |
|-------|-------------|
| [**quant-analyst**](skills/quant-analyst/) | Full quantitative analyst toolkit that orchestrates all financial skills. Maestro for multi-analysis workflows (fundamental + technical + statistical + risk). |
| [**financial-modeling**](skills/financial-modeling/) | Complete financial modeling suite: DCF, Monte Carlo, sensitivity analysis, scenarios, and LBO. Works for B3, US stocks, and investment projects. |
| [**equity-research**](skills/equity-research/) | Institutional-grade equity research reports. Wall Street / sell-side style with 8 standardized sections. BUY/SELL/HOLD ratings with price targets. |
| [**quant-statistics**](skills/quant-statistics/) | Statistical analysis and time series for financial markets: ARIMA, GARCH, regression, correlation, VaR, PCA, cointegration, seasonality, and more. |
| [**backtesting**](skills/backtesting/) | Complete backtesting framework for trading strategies. 8 built-in strategies, performance metrics, parameter optimization, and risk management. |

### 📁 Data & Spreadsheets

| Skill | Description |
|-------|-------------|
| [**data-analysis**](skills/data-analysis/) | End-to-end financial data analysis assistant with 6 specialized modes: exploration, visualization, code, report, quality, and hypothesis testing. |
| [**excel-financial**](skills/excel-financial/) | Professional financial models in Excel with real formulas, IB-grade formatting, and zero errors. Comps tables, sensitivity, cap tables, 3-statement models. |
| [**csv-summarizer**](skills/csv-summarizer/) | Automatic CSV analyzer. Detects data type (prices, trades, portfolio, fundamentals), generates descriptive stats, identifies patterns, and reports data quality. |

### 🎓 Education & Community

| Skill | Description |
|-------|-------------|
| [**tutor-estudos**](skills/tutor-estudos/) | Transforms any content (textbooks, articles, slides, notes) into complete study packages for Capital Markets MBA and financial certifications (CPA-20, CEA, CNPI, CFP, CFA). |
| [**atendimento-comunidade**](skills/atendimento-comunidade/) | WhatsApp community support assistant: subscription renewals, churn recovery, new member onboarding, and escalation to human agents. |

### 🛠️ Content & Productivity

| Skill | Description |
|-------|-------------|
| [**wolowitz**](skills/wolowitz/) | Expert prompt engineer. Creates, rewrites, and optimizes high-performance prompts for any LLM. The Wolowitz Template ensures structured, testable outputs. |
| [**video-editing**](skills/video-editing/) | Video production for TradersLAB: clip cutting from livestreams, auto-captioning with Whisper, FFmpeg/moviepy scripts, CapCut/DaVinci Resolve guidance, multi-platform pipeline. |

---

## How to Use

### Claude Cowork / Desktop
Copy any `skills/[skill-name]/SKILL.md` file into your Claude skills directory. The skill will activate automatically based on your requests.

### Standalone (Any LLM)
Paste the content of any `SKILL.md` as a system prompt in Claude, ChatGPT, Gemini, or any other model.

### As Reference
Each skill is a battle-tested prompt engineering artifact. Study the structure and adapt for your own use cases.

---

## Repository Structure

```
traderslab-skills/
├── README.md
├── LICENSE
└── skills/
    ├── aspone/
    │   └── SKILL.md
    ├── price-action/
    │   └── SKILL.md
    ├── pdf-trading/
    │   └── SKILL.md
    ├── quant-analyst/
    │   └── SKILL.md
    ├── financial-modeling/
    │   └── SKILL.md
    ├── equity-research/
    │   └── SKILL.md
    ├── quant-statistics/
    │   └── SKILL.md
    ├── backtesting/
    │   └── SKILL.md
    ├── data-analysis/
    │   └── SKILL.md
    ├── excel-financial/
    │   └── SKILL.md
    ├── csv-summarizer/
    │   └── SKILL.md
    ├── tutor-estudos/
    │   └── SKILL.md
    ├── atendimento-comunidade/
    │   └── SKILL.md
    ├── wolowitz/
    │   └── SKILL.md
    └── video-editing/
        └── SKILL.md
```

---

## About TradersLAB

**TradersLAB (TLABS)** is a Brazilian trading and investment education community with presence on [X](https://x.com/traderslabpro), Instagram, YouTube, and WhatsApp. We focus on price action, fundamental analysis, and building tools that make traders more effective.

---

## Author

**Diego** — Founder @ [TradersLAB](https://x.com/traderslabpro)

---

## License

[MIT](LICENSE)

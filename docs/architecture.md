# SignalSense AI — System Architecture

## 1. System Overview

SignalSense AI is an autonomous, multi-agent financial analysis platform that detects high-probability trading patterns across NSE (NIFTY 50) stocks using a combination of rule-based technical analysis, statistical backtesting, and LLM-powered insight generation.

The system operates as a **sequential pipeline** — each agent processes data independently and passes results forward, ensuring modular fault tolerance.

---

## 2. Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ORCHESTRATOR                                 │
│                   (Pipeline Controller)                              │
│                                                                     │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐        │
│  │ Market   │──▶│ Pattern  │──▶│ Backtest │──▶│ Insight  │──┐     │
│  │ Data     │   │ Detection│   │ Agent    │   │ Agent    │  │     │
│  │ Agent    │   │ Agent    │   │          │   │ (LLM)    │  │     │
│  └────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘  │     │
│       │              │              │              │         │     │
│       ▼              ▼              ▼              ▼         ▼     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    SUPABASE (PostgreSQL)                     │   │
│  │  ohlcv │ stock_summary │ signals │ backtest │ insights │...│   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                          │         │
│                                                    ┌─────▼──────┐  │
│                                                    │  Alerts    │  │
│                                                    │  Agent     │  │
│                                                    └─────┬──────┘  │
└──────────────────────────────────────────────────────────┼──────────┘
                                                           │
                    ┌──────────────────────────────────────┐│
                    │                                      ││
              ┌─────▼─────┐  ┌───────────┐  ┌─────────────▼┐
              │ Streamlit  │  │ Console   │  │ Telegram     │
              │ Dashboard  │  │ Alerts    │  │ Bot (opt.)   │
              └────────────┘  └───────────┘  └──────────────┘
```

**External Services:**
```
  ┌───────────────┐         ┌───────────────┐
  │   SerpAPI     │         │   Groq Cloud  │
  │ Google Finance│         │  Llama 3.3 70B│
  │  (Market Data)│         │  (LLM Insights)│
  └───────┬───────┘         └───────┬───────┘
          │                         │
          ▼                         ▼
     Market Data Agent         Insight Agent
```

---

## 3. Agent Roles

| Agent | File | Role | Input | Output |
|-------|------|------|-------|--------|
| **Market Data** | `market_data_agent.py` | Fetches OHLCV data via SerpAPI Google Finance for all NIFTY 50 symbols. Caches in Supabase with 24hr freshness checks. | Stock symbols | OHLCV DataFrame |
| **Pattern Detection** | `pattern_agent.py` | Runs 4 rule-based technical detectors: Breakout, Golden Cross, RSI Divergence, Double Bottom. Assigns confidence scores (50–100%). | OHLCV DataFrame | Signal records |
| **Backtest** | `backtest_agent.py` | Replays each detected pattern across full history. Computes win rate, average return, max drawdown, risk/reward ratio. | OHLCV DataFrame | Backtest metrics |
| **Insight (LLM)** | `insight_agent.py` | Sends signal + backtest data to Groq (Llama 3.3 70B) to generate structured JSON: action, sentiment, summary, risk, horizon. Falls back to rule-based logic on failure. | Signal + Backtest | AI Insight JSON |
| **Alerts** | `alerts.py` | Filters high-confidence signals (≥65% confidence, ≥55% win rate). Pushes to console, Supabase, and optionally Telegram. | Full alert record | Notifications |
| **Orchestrator** | `orchestrator.py` | Coordinates all agents sequentially per symbol. Handles errors per-symbol without breaking the full pipeline. Logs all activity. | Symbol list | All alerts |

---

## 4. Data Flow (Step-by-Step)

1. **User triggers scan** via Streamlit sidebar or automated schedule
2. **Orchestrator** iterates over NIFTY 50 symbols (or user-specified list)
3. **Per symbol:**
   - Market Data Agent checks freshness → fetches from SerpAPI if stale (>24hrs) → upserts OHLCV into Supabase
   - Pattern Agent runs 4 detectors on the OHLCV DataFrame → saves detected signals
   - Backtest Agent scans full history for each pattern → computes statistical metrics → saves to `backtest_results`
   - Insight Agent checks cache → if miss, calls Groq LLM → saves structured insight JSON
4. **After all symbols:** Alerts Agent filters and pushes high-confidence signals
5. **Dashboard** reads all data from Supabase and renders 4 views

---

## 5. Database Schema (8 Tables)

| Table | Purpose | Key Fields |
|-------|---------|------------|
| `ohlcv` | Historical price data | symbol, date, open, high, low, close, volume |
| `stock_summary` | Latest quote snapshot | symbol, price, change_pct, market_cap, pe_ratio |
| `last_updated` | Freshness tracking | symbol, timestamp |
| `signals` | Detected technical patterns | symbol, date, pattern, confidence, details |
| `backtest_results` | Pattern performance stats | symbol, pattern, win_rate, avg_return, max_drawdown |
| `insights` | AI-generated analysis (JSON) | symbol, pattern, date, insight_json |
| `alerts` | Pushed notifications | symbol, pattern, confidence, win_rate, summary |
| `activity_log` | Pipeline execution log | timestamp, level, message |

---

## 6. API Integrations

| Service | Purpose | Rate Limit | Fallback |
|---------|---------|------------|----------|
| **SerpAPI** (Google Finance) | OHLCV data, stock summaries | 100/month (free tier), 2s delay between calls | Load cached data from Supabase |
| **Groq** (Llama 3.3 70B) | Natural language insight generation | Token-based | Rule-based fallback (win rate thresholds) |
| **Supabase** (PostgreSQL) | Persistent storage for all pipeline data | Generous free tier | N/A (required) |
| **Telegram Bot API** | Optional push notifications | No hard limit | Console output (always available) |

---

## 7. Error Handling Strategy

The system uses **graceful degradation** at every layer:

- **Per-symbol isolation**: If one stock fails (API error, insufficient data), the orchestrator catches the exception, logs it, and continues to the next symbol
- **Data freshness gate**: Market Data Agent skips API calls for recently-updated stocks, reducing API usage and failure surface
- **LLM fallback**: If Groq returns invalid JSON or errors out, the Insight Agent switches to a deterministic rule-based classifier (win rate > 65% → Buy, > 50% → Watch, else → Avoid)
- **Logging resilience**: Activity log writes are wrapped in try/except — logging failures never break the pipeline
- **Dashboard resilience**: All database reads return empty DataFrames on failure, ensuring the UI always renders

---

## 8. Technology Stack Summary

| Layer | Technology |
|-------|-----------|
| Frontend | Streamlit (Python, Plotly charts, custom CSS) |
| Backend/Pipeline | Python 3.10+, multi-agent architecture |
| Database | Supabase (PostgreSQL) |
| LLM Provider | Groq Cloud (Llama 3.3 70B Versatile) |
| Market Data | SerpAPI (Google Finance engine) |
| Notifications | Console + Telegram Bot API (optional) |
| Deployment | Local / any Python environment |

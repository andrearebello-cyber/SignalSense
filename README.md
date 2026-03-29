<div align="center">

# 📡 SignalSense AI

**Autonomous Multi-Agent Stock Pattern Intelligence for Indian Markets**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.32+-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)
[![Groq](https://img.shields.io/badge/Groq-Llama_3.3-F55036?style=for-the-badge)](https://groq.com)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

*An AI-powered pipeline that scans NIFTY 50 stocks, detects technical patterns, backtests them against history, and generates LLM-powered trade insights — all in under 3 minutes.*

</div>

---

## 🎯 Problem Statement

Retail investors in India face a critical disadvantage:

- **No institutional tools** — Bloomberg Terminal costs $24,000/year
- **Manual analysis is slow** — scanning 50 stocks takes ~41 hours manually
- **No statistical validation** — most traders never backtest the patterns they spot
- **Information overload** — hundreds of stocks, dozens of indicators, no clear signal

**Result:** Retail investors trade on gut feeling, not data. They lose money.

---

## 💡 Solution

SignalSense AI is an **autonomous multi-agent pipeline** that brings institutional-grade analysis to every retail investor — **for free**.

```
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│ Market   │──▶│ Pattern  │──▶│ Backtest │──▶│ Insight  │──▶│ Alerts   │
│ Data     │   │ Detection│   │ Agent    │   │ Agent    │   │ Agent    │
│ Agent    │   │ Agent    │   │          │   │ (LLM)    │   │          │
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
   SerpAPI        4 Patterns     Historical     Groq/Llama     Console +
   Google Finance  Detection      Win Rate       3.3 70B       Telegram
```

5 agents work in sequence to:
1. **Fetch** live market data for all NIFTY 50 stocks
2. **Detect** 4 high-impact technical patterns with confidence scores
3. **Backtest** every pattern against historical data (win rate, drawdown, risk/reward)
4. **Generate** plain-English AI insights with Buy/Watch/Avoid recommendations
5. **Alert** on the highest-confidence signals

---

## ✨ Features

### 📡 Market Radar
- Live signal feed with filtering by pattern, action, and confidence
- Glassmorphism UI with animated confidence bars
- Pattern distribution charts

### 🔬 Deep Analysis
- Interactive Plotly candlestick charts with SMA overlays
- Signal markers directly on price charts
- Side-by-side backtest metrics + AI insights per signal

### 💼 Portfolio Simulator
- Simulate returns if you followed every SignalSense signal
- Compare against NIFTY 50 benchmark performance
- Track alpha generation, win/loss ratio, best/worst trades

### 📋 Activity Log
- Terminal-style live pipeline log
- Tracks every agent action across the pipeline

### 🤖 AI Insight Engine
- Powered by Groq (Llama 3.3 70B) — sub-second inference
- Structured JSON output: action, sentiment, risk, time horizon
- Rule-based fallback if LLM fails — never crashes

---

## 🏗️ Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Streamlit + Plotly | Interactive dashboard with 4 pages |
| **Backend** | Python 3.10+ | Multi-agent pipeline architecture |
| **Database** | Supabase (PostgreSQL) | Cloud-native persistent storage (8 tables) |
| **LLM** | Groq (Llama 3.3 70B) | AI-powered insight generation |
| **Market Data** | SerpAPI (Google Finance) | Real-time stock data for NSE |
| **Notifications** | Console + Telegram Bot | Alert delivery |

---

## 🚀 Setup Instructions

### Prerequisites
- **Python 3.10+** installed
- Free accounts on [Supabase](https://supabase.com), [SerpAPI](https://serpapi.com), and [Groq](https://console.groq.com)

### 1. Clone the Repository
```bash
git clone https://github.com/andrearebello-cyber/SignalSense.git
cd SignalSense
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Set Up Supabase Database
1. Create a free project on [Supabase](https://supabase.com)
2. Go to **SQL Editor** and run the entire contents of [`supabase_schema.sql`](supabase_schema.sql)
3. This creates all 8 required tables

### 4. Configure Environment
```bash
cp .env.example .env
```
Edit `.env` with your API keys:
```env
SERPAPI_KEY=your_serpapi_key
GROQ_API_KEY=your_groq_api_key
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your_supabase_service_role_key
```

### 5. Launch Dashboard
```bash
python -m streamlit run dashboard/app.py
```

The dashboard opens at `http://localhost:8501`. Click **"🚀 Scan Market"** in the sidebar to run your first analysis.

---

## 📦 Project Structure

```
SignalSense/
├── agents/                     # Multi-agent pipeline
│   ├── market_data_agent.py    # Agent 1: Fetch OHLCV via SerpAPI
│   ├── pattern_agent.py        # Agent 2: 4 pattern detectors
│   ├── backtest_agent.py       # Agent 3: Historical validation
│   ├── insight_agent.py        # Agent 4: LLM insight generation
│   ├── alerts.py               # Agent 5: Alert dispatch
│   └── orchestrator.py         # Pipeline controller
├── dashboard/
│   └── app.py                  # Streamlit UI (1300+ lines)
├── data/
│   ├── database.py             # Supabase read helpers
│   └── supabase_client.py      # Client singleton
├── utils/
│   └── config.py               # Central configuration
├── docs/
│   ├── architecture.md         # System architecture document
│   ├── impact_model.md         # Quantified business impact
│   └── pitch_script.md         # 3-minute video script
├── supabase_schema.sql         # Database migration script
├── requirements.txt            # Python dependencies
├── .env.example                # Environment template
├── LICENSE                     # MIT License
└── README.md                   # This file
```

---

## 📊 Demo Usage

**Quick scan (3 stocks):**
1. Open the dashboard → sidebar
2. Enter: `RELIANCE,TCS,INFY`
3. Click **"🚀 Scan Market"**
4. Watch the pipeline execute in real-time
5. Explore results across all 4 dashboard pages

**Full NIFTY 50 scan:**
1. Leave the symbols field empty
2. Click **"🚀 Scan Market"**
3. The pipeline scans all 50 stocks (~3 minutes)

---

## 📈 Impact

| Metric | Value |
|--------|-------|
| ⏱️ Time saved per cycle | 41 hours → 3 minutes (**99.7% reduction**) |
| 💰 Cost vs Bloomberg Terminal | $24,000/yr → **$0/yr** |
| 📊 Stock coverage | 5-10 stocks manually → **50 stocks automated** |
| ✅ Signals backtested | 0% → **100%** |
| 🧠 AI insights generated | Structured Buy/Watch/Avoid with risk analysis |

---

## ⚠️ Disclaimer

SignalSense AI is a **research and educational tool**. It is **not financial advice**. Past performance of detected patterns does not guarantee future results. Always do your own research and consult a financial advisor before making investment decisions.

---

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">

**Built with ❤️ for the hackathon**

*SignalSense AI — Because retail investors deserve institutional-grade tools.*

</div>

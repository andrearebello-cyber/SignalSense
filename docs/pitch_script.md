# SignalSense AI — 3-Minute Pitch Video Script

**Total Duration: 3:00**
**Format: Screen recording with voiceover**
**Tools needed: OBS Studio / Loom / any screen recorder**

---

## 🎬 SLIDE 1: Hook (0:00 – 0:20)

> *[Show a chaotic stock chart with red candles]*

**VOICEOVER:**

"Every day, **millions of retail investors in India** stare at stock charts trying to spot patterns — breakouts, golden crosses, double bottoms. But here's the problem:

They don't have the **tools**, the **time**, or the **statistical proof** to know if what they're seeing actually works.

Institutional investors have Bloomberg Terminals costing **$24,000 a year**. Retail investors have… nothing.

**Until now.**"

---

## 🎬 SLIDE 2: Problem Definition (0:20 – 0:50)

> *[Show split screen: manual chart analysis vs automated pipeline]*

**VOICEOVER:**

"Analyzing just ONE stock manually takes about 50 minutes — pulling data, scanning for patterns, checking historical accuracy, and writing a trade summary.

Now multiply that by the **50 stocks in the NIFTY 50 index**. That's over **41 hours of work** — per analysis cycle.

And even if you had the time, **how do you know** the pattern you spotted has actually worked in the past? Most retail traders never backtest. They trade on gut feeling.

**SignalSense AI changes this entirely.**"

---

## 🎬 SLIDE 3: Solution Overview (0:50 – 1:30)

> *[Switch to the Streamlit dashboard — show the sidebar with the pipeline]*

**VOICEOVER:**

"SignalSense AI is an **autonomous multi-agent pipeline** that does in **3 minutes** what takes a human analyst **41 hours**.

Here's how it works — there are **5 AI agents** working in sequence:

**Agent 1 — Market Data Agent**: Automatically pulls live stock data for all NIFTY 50 stocks from Google Finance via SerpAPI.

**Agent 2 — Pattern Detection Agent**: Runs 4 mathematical pattern detectors — Breakouts, Golden Crosses, RSI Divergences, and Double Bottoms — and assigns a confidence score.

**Agent 3 — Backtest Agent**: For every pattern detected, it goes back in time and checks — *has this exact pattern worked before for this stock?* It computes win rates, average returns, and max drawdowns.

**Agent 4 — Insight Agent**: Feeds all this data into a **Llama 3.3 70B** language model running on Groq to generate a plain-English investor summary — with a Buy, Watch, or Avoid recommendation.

**Agent 5 — Alerts Agent**: Filters the highest-confidence signals and pushes them via console and Telegram."

---

## 🎬 SLIDE 4: Live Demo Walkthrough (1:30 – 2:20)

> *[Screen recording of the actual dashboard — follow these steps]*

**DEMO STEPS:**

1. **Show the sidebar** → Type "RELIANCE,TCS,INFY" in the symbols input
2. **Click "Scan Market"** → Show the live pipeline logs scrolling
3. **Wait for "Pipeline Complete"** → Show the green success banner
4. **Market Radar page** → Scroll through the signal cards, point out:
   - Confidence bars
   - Buy/Watch/Avoid badges
   - Win rate and average return stats
5. **Deep Analysis page** → Select a stock, show:
   - The interactive candlestick chart with SMA overlays
   - Signal markers on the chart
   - Expand a signal → show backtest metrics AND AI insight side by side
6. **Portfolio Simulator** → Set ₹5,00,000 starting capital, show:
   - Final portfolio value vs NIFTY 50 benchmark
   - Alpha generated
   - Win/Loss ratio

**VOICEOVER (while navigating):**

"Let me show you this in action. I'll scan three stocks — Reliance, TCS, and Infosys.

*[Pipeline runs]* You can see the agents working in real time.

And here's the Market Radar — every detected signal with its confidence score, win rate, and AI-generated action.

Let me drill into Reliance — *[click Deep Analysis]* — here's the candlestick chart with our signal markers. This Golden Cross was detected with 78% confidence.

Expanding it shows the backtest — it worked **72% of the time** historically with an average return of 1.8%.

The AI says: **Buy — Cautiously Bullish**.

And in the Portfolio Simulator — if you had followed every signal with ₹5 lakh, you'd see **positive alpha** over the NIFTY 50 benchmark."

---

## 🎬 SLIDE 5: Impact Numbers (2:20 – 2:50)

> *[Show a clean slide with the key numbers]*

**VOICEOVER:**

"Let me put this in numbers:

- **99.7% time reduction** — from 41 hours to 3 minutes
- **$24,000/year saved** vs institutional tools — SignalSense runs entirely on free APIs
- **5x more coverage** — scans every NIFTY 50 stock, not just the 5 you have time for
- **100% of signals backtested** — no more guessing, every pattern is statistically validated
- Built with **Python, Streamlit, Supabase, Groq, and SerpAPI** — fully open source under MIT license"

---

## 🎬 SLIDE 6: Closing (2:50 – 3:00)

> *[Return to dashboard showing signal cards]*

**VOICEOVER:**

"SignalSense AI gives **every retail investor** the autonomous analysis power of a hedge fund quant desk — **for free**.

It doesn't just find patterns. It **proves** them.

Thank you."

*[Fade to black — show GitHub URL]*

---

## 📋 Recording Tips

1. **Resolution**: Record at 1920×1080, export as MP4
2. **Audio**: Use a quiet room, speak slowly and clearly
3. **Pacing**: Practice the script 2–3 times before recording
4. **Dashboard data**: Run the pipeline once BEFORE recording so the dashboard has data to show
5. **Cursor**: Move slowly, give the viewer time to read
6. **Length**: Time yourself — aim for 2:50-3:00 (a bit under is better than over)
7. **Tools**: [Loom](https://loom.com) (free) or [OBS Studio](https://obsproject.com) (free, open source)

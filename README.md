# 📊 WIN Stock Analysis Framework Dashboard

Hey girls! 👋

Welcome to the **WIN Stock Analysis Framework** — a structured, step-by-step approach to researching any stock using Claude AI. This repo has everything you need to run your own professional-grade equity research and get a beautiful interactive dashboard at the end.

No finance degree needed. Just curiosity and a Claude account. 💪

---

## What is this?

The WIN framework walks you through 4 steps of stock analysis — from a quick qualitative gut-check all the way to a full valuation deep-dive. At the end, Claude builds you a live, interactive research dashboard that you can open in any browser, bookmark, and revisit anytime.

**What you get at the end — a 4-tab interactive dashboard:**

| Tab | What's inside |
|---|---|
| **Company Overview** | Summary hero (logo, price, 1M to All-time chart, scorecard, verdict, next catalyst) · History timeline · Leadership cards · Segment revenue vs margin chart · Revenue by type (donut chart) · Revenue by geography · How each segment makes money (collapsible) · Economic moat by segment · Competitors table |
| **Financials** | 8-point scorecard with PASS/FAIL per metric · 10-year Chart.js charts for each metric · Data notes for distortion years · Total score (X out of 8) |
| **Valuation** | Current P/E, forward P/E, EV/EBITDA snapshot · Peer comparison table · Relative multiple bar charts · **Technical analysis** (1Y / 5Y / 10Y / All: moving averages, Bollinger Bands, RSI, MACD, support and resistance, plain-words trend read-out) · **EMA 50 / 100 / 200 trend chart** (6M to All, with golden and death cross arrows) · Bear/base/bull scenarios · Multi-bagger test · Verdict 🟢🟡🔴 · Risk register |
| **Latest News** | Earnings call hero card · Segment performance · Management Q&A · Recent news items (newest first) · Analyst consensus |

**Live example — SPGI (S&P Global):**
🔗 [Open SPGI Dashboard](https://claude.ai/artifact/N1zmzeKhMdp8k4mfgchKFb)

---

## What's in this repo

| File | What it is |
|---|---|
| `stock-analysis-dash.skill` | The Claude skill — **install this first** |
| `refresh-stock-dash.skill` | Full refresh of an existing dashboard (latest results, prices, peers and news), updating the same link (`/refresh-stock-dash NVDA`) |
| `daily-refresh-stock-dash.skill` | Optional: daily price and multiples refresh of any dashboard (`/daily-refresh-stock-dash SPGI`), can be scheduled |
| `spgi_dashboard_v10.html` | The SPGI reference dashboard, latest version, with the technical analysis blocks (open in any browser) |
| `quick-start-prompts.md` | Copy-paste prompts to get started immediately |
| `HOW-TO.md` | Step-by-step guide: build, check and share your own dashboard |
| `COMMUNITY-DASHBOARDS.md` | Index of dashboards built by members |
| `README.md` | This guide |

---

## New: technical analysis built into every dashboard

Every dashboard now includes two price-trend blocks, calculated from the stock's own price history, so there is nothing extra to fill in:

- **Technical analysis** (Valuation tab, under Part B): price chart with 50/200-day averages (1Y view) or 10/40-month averages (5Y, 10Y, All), Bollinger Bands, support and resistance lines, RSI and MACD charts, and a plain-words read-out of the trend.
- **EMA 50 / 100 / 200** (Valuation tab, right after it and before Part C): the price with three exponential moving averages, four cards showing how far the price is above or below each, and green ▲ / red ▼ arrows where the fastest average crosses the slowest (golden cross / death cross).

Good to know:
- Daily views (6M, 1Y) use real daily closes. Longer views (3Y, 5Y, 10Y, All) use month-end closes with month-based averages, and each chart's footnote says which it is.
- These are descriptions of past price moves, not predictions. They never change the Part E valuation verdict.
- To get these, **re-download `stock-analysis-dash.skill` and reinstall it** (Settings → Skills). Dashboards you built earlier don't change; build a new one, or ask Claude to add them using the SPGI dashboard as the reference.

---

## How to get started

### Step 1 — Install the skill into Claude
1. Download `stock-analysis-dash.skill` from this repo
2. Open **claude.ai** in your browser
3. Go to your profile icon (bottom left) → **Settings** → **Skills**
4. Click **Add skill** → upload the `.skill` file
5. The skill is now active in all your Claude conversations ✅

### Step 2 — Pick your stock and type this in a new Claude chat

```
/stock-analysis-dash DBS.SI
```

Replace `DBS.SI` with any ticker. Works for SGX, US, and HK stocks:

```
/stock-analysis-dash OCBC.SI      ← Singapore
/stock-analysis-dash NVDA         ← US
/stock-analysis-dash 0700.HK      ← Hong Kong
```

### Step 3 — Let it run

Claude now runs all 4 steps by itself, with no stops, and replies when your dashboard is ready:

```
You: /stock-analysis-dash DBS.SI

Step 1 → Qualitative scorecard (5 criteria, pass/caution/fail)
Step 2 → 8-point financials (10-year charts, PASS/FAIL per metric)
Step 3 → BB deep dive (business model, moat, leadership, TAM)
Step 4 → Valuation and full 4-tab dashboard built and published 🎉
```

You get the dashboard link plus a short summary: the Step 1 and Step 2 scores, the Step 3 takeaway and the verdict. It takes a few minutes, so leave the chat open.

**Want to check each step before it moves on?** Say "step by step" (for example `/stock-analysis-dash DBS.SI step by step`), or ask for one step only (`Run Step 2 on DBS.SI`). Claude then stops after each step and waits for you to say "continue".

### Step 4 — Keep it up to date

Once your dashboard is built, add `refresh-stock-dash.skill` (see the file list above), then refresh it anytime in a new chat with:

```
/refresh-stock-dash NVDA (paste your dashboard link)
```

Claude will update prices, recalculate all peer multiples, add new news items and the technical charts, and update the same link. It runs all the way through without stopping.

---

## Tips from the community 💡

**Start with stocks you own or follow** — the analysis hits differently when you have skin in the game.

**Read the Step 3 section in your dashboard** — the qualitative deep dive is where the real edge is. P/E ratios are public. Understanding *why* a business has pricing power isn't.

**The verdict is a starting point** — always cross-reference with your own risk tolerance, portfolio sizing, and time horizon.

**Bookmark your dashboard link** — it's permanent. Check back after each quarterly earnings.

**Test on a stock you already know well** — DBS, OCBC, or a US stock you follow. You'll be able to spot immediately if something looks off.

---

## Tickers cheat sheet

| Market | Format | Examples |
|---|---|---|
| Singapore (SGX) | TICKER.SI | `DBS.SI` `OCBC.SI` `MIT.SI` |
| US (NYSE/NASDAQ) | Just ticker | `NVDA` `AAPL` `MSCI` |
| Hong Kong (HKEX) | NUMBER.HK | `9988.HK` `0700.HK` |
| UK (LSE) | TICKER.L | `SHEL.L` `HSBA.L` |

---

## Questions or issues?

Maintained by **Faustine** — drop me a message in the group if something doesn't look right or you have ideas to make this better. 🙌

The skill will be updated as the framework evolves — just re-download `stock-analysis-dash.skill` from this repo and reinstall it in Claude Settings to get the latest version.

---

*Built with Claude AI · WIN Women Investors Network*

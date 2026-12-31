# ⚡ Quick-start prompts — WIN Stock Analysis Framework

Copy and paste any of these directly into Claude to get started.

---

## Run the full 4-step framework (automatic, no stops)

```
/stock-analysis-dash DBS.SI
```
```
/stock-analysis-dash OCBC.SI
```
```
/stock-analysis-dash NVDA
```
```
/stock-analysis-dash AAPL
```
```
/stock-analysis-dash 9988.HK
```

---

## Run individual steps only

```
Run Step 1 on MSFT
```
```
Run Step 2 on OCBC.SI
```
```
Do the BB Framework deep dive for DBS.SI
```
```
Calculate the latest valuations for GOOGL
```

---

## Run it step by step (optional)

By default Claude runs all 4 steps straight through. To review each step before it goes on, add "step by step":
```
/stock-analysis-dash DBS.SI step by step
```

In step-by-step mode, reply with this after each step:
```
Yes, continue
```
After Step 3, when Claude asks about valuations:
```
Yes, please calculate the latest valuations and build the full dashboard
```

---

## Refresh an existing dashboard

Add `refresh-stock-dash.skill` first, then in a new chat:
```
/refresh-stock-dash NVDA (paste your dashboard link)
```
Or, in plain words:
```
Refresh the dashboard with the latest data
```
```
Update the dashboard — stock price and peers have changed
```
```
Please update the peer comparison with the latest prices too
```

---

## If your dashboard is missing sections

If the dashboard doesn't show all 4 tabs or is missing sections, use this:

```
The dashboard is missing some sections. Please rebuild it with ALL mandatory
sections: 4 tabs (Company Overview, Financials, Valuation, Latest News),
the segment dual-bar chart, revenue by type (donut), revenue by geography,
collapsible segment deep-dives, economic moat grid, 8-point PASS/FAIL
scorecard with 10-year charts, peer comparison table with relative bars,
earnings hero card, news items sorted newest-first, and the Technical analysis and EMA 50/100/200 blocks on the Valuation tab. Use the SPGI
dashboard at https://claude.ai/artifact/N1zmzeKhMdp8k4mfgchKFb as the
reference for layout and visual style.
```

---

## Technical analysis (already in new dashboards)

On the Valuation tab, scroll below Part B for **Technical analysis** (1Y / 5Y / 10Y / All buttons), then the **EMA 50 / 100 / 200** chart just after it, before Part C (6M / 1Y / 3Y / 5Y / All buttons).

To get it on a dashboard you built before the update:
```
Add the Technical analysis block and the EMA 50/100/200 chart to my dashboard, using the SPGI dashboard at https://claude.ai/artifact/N1zmzeKhMdp8k4mfgchKFb as the reference. Keep everything else unchanged.
```

To ask about it:
```
In plain words, what do the moving averages, RSI and MACD say about this stock right now?
```
```
When was the last golden cross or death cross on the EMA chart?
```

These describe past price moves. They are not predictions or advice.

---

## Add-ons after the dashboard is built

```
Add the latest earnings call highlights to the Latest News tab
```
```
Update the news items — sort them newest date first
```
```
What is the current analyst consensus and mean price target?
```
```
Compare this stock to its top 3 competitors in the Valuation tab
```

---

## Tickers cheat sheet

| Market | Format | Example |
|---|---|---|
| Singapore (SGX) | TICKER.SI | `DBS.SI`, `OCBC.SI`, `MIT.SI` |
| US (NYSE/NASDAQ) | Just ticker | `NVDA`, `AAPL`, `MSCI` |
| Hong Kong (HKEX) | NUMBER.HK | `9988.HK`, `0700.HK` |
| UK (LSE) | TICKER.L | `SHEL.L`, `HSBA.L` |

---

*WIN Stock Analysis Framework · github.com/enitsuaf-k/WIN-Investing*

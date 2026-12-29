# How to build and share your own stock research dashboard (WIN framework)

**You need:** a Claude account that can use Skills and create web pages (artifacts), and 15 to 20 minutes per stock.

## Part 1: One-time setup
1. Go to the WIN-Investing repo on GitHub and click `stock-analysis-dash.skill`.
2. Click the download button (the icon with the down arrow) on the file page.
3. Open **claude.ai**, click your profile icon (bottom left), then **Settings**, then **Skills**.
4. Click **Add skill** and upload the `.skill` file you downloaded. You only do this once.

## Part 2: Analyse a stock
1. Start a **new chat** (one chat per stock keeps things clean).
2. Type `/stock-analysis-dash` followed by the ticker, then send. Examples: `/stock-analysis-dash NVDA`, `/stock-analysis-dash DBS.SI`, `/stock-analysis-dash 0700.HK`.
3. Claude runs all 4 steps by itself, with nothing to approve in between. This takes a few minutes, so leave the chat open.
4. When it finishes, Claude gives you the dashboard link and a short summary (scores and verdict). Open the link.
5. Claude will ask for the **company logo**. Save the logo image from the company's official website and attach it in the chat; Claude adds it to the same dashboard.
6. Want to check each step before it moves on? Type `step by step` after the ticker (for example `/stock-analysis-dash DBS.SI step by step`). Claude then stops after each step and waits for you to reply **continue**.

## Part 3: Check before you share
- Look through all four tabs: Company Overview, Financials, Valuation, Latest News.
- On Company Overview, check the **Technical analysis** block (try 1Y, 5Y, 10Y, All). On Valuation, check the **EMA 50 / 100 / 200** chart (try 6M to All). Prices and dates should match the stock you built, and the footnotes should not mention another company.
- Confirm the date shown at the top is today's or very recent, and that no other company's name or logo is left.
- Spot-check two or three numbers (price, market cap, a margin) against the company's own filings or website. The data is gathered from web pages and can be stale or wrong.

## Part 4: Share it with the community
1. Name your chat and dashboard using the community rule: **TICKER dashboard, Mon YYYY** (for example, `NFLX dashboard, Dec 2026`).
2. In claude.ai, open your dashboard and use its **share** setting to let people with the link view it. A shared link is visible to anyone who has it, and it shows you as the owner. To stop sharing, switch it back to private.
3. Post the link in the community chat with the ticker and the date, for example: `NFLX dashboard, Dec 2026 (data as of 28 Dec close): <link>`.
4. **Add your dashboard to the index** (`COMMUNITY-DASHBOARDS.md`): either click the pencil icon on that file on GitHub and propose a change (a new row), or send your link to the group admin. Rows appear only after the admin approves them.
5. **Update the date before re-sharing.** Dashboards don't update by themselves. If you refresh yours, post the new date. If the data is more than a few weeks old, say so in your post.

## Part 4b: Update your skill when the repo changes
When the repo says a new version is out (for example the technical analysis update), download `stock-analysis-dash.skill` again and add it the same way as in Part 1. Dashboards you already built don't change.

## Part 5 (optional): Keep it fresh
Download `daily-refresh-stock-dash.skill`, add it like Part 1 (it also keeps the technical analysis charts up to date, because they use the same price data), then in a new chat type `/daily-refresh-stock-dash` plus your ticker and paste your dashboard link.

## If something goes wrong
- Dashboard empty or link won't open: reply in the same chat, "the dashboard didn't load, please check it".
- Numbers look off: ask Claude which source and date it used, and check against the company's filings.

*This is research support, not financial advice. Do your own checks before investing.*

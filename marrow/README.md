# Marrow — Personal AI Investment Terminal

A self-hosted, single-file take on AI stock-research apps like [Barebone AI](https://barebone.ai/):
live market data, a four-pillar quality rating, smart-money tracking from public filings, an AI
analyst you can chat with about any ticker, and a private portfolio tracker — with no subscription,
no account, and no data leaving your browser except to APIs you hold the keys for.

## What's inside

| Tab | What it does | Data source |
|---|---|---|
| **Dashboard** | Index ETFs (SPY/QQQ/DIA/IWM), a watchlist that auto-refreshes every 30s, market headlines | Finnhub (your free key) |
| **Research** | Live quote + 52-week range, **Marrow Quality Rating** (Growth / Business Quality / Financial Health / Valuation, each 0–100 with a composite), an **About & Why This Rating** section (Wikipedia company description + plain-English pillar-by-pillar score explanation + a smart-money callout when tracked investors/insiders are in the stock), key TTM stats, Wall Street analyst consensus, EPS-vs-estimate history, company news, and an **AI analyst chat** that knows all the data on screen — a built-in data analyst answers instantly with no key; adding an Anthropic key upgrades to Claude answers streaming in the same chat (nothing ever opens a new tab) | Finnhub + Wikipedia (+ optional Anthropic key) |
| **Research → Marrow Score** | Top of every analysis. **Overall score** 0–100 = business quality & value (the Quality Rating, 40%) + 5-year upside (doubling odds, 35%) + Wall Street view (15%) + news tone (10%). **Buy/Sell score** = the modeled chance the stock is worth 2× in 5 years, banded Strong Sell <8% · Sell 8% · Hold 18% · Buy 33% · Strong Buy 50%+, and compared with an S&P 500 index fund's ~22% | Finnhub |
| **Research → Market Backdrop** | Reads the market the stock trades in: today's S&P/Nasdaq/Dow/Russell moves, a risk-on/risk-off read, the stock's move vs the S&P, and today's market headlines with an upbeat/downbeat tag, putting any that mention the company first. The AI analyst, the built-in analyst ("How is the market today?") and every skill get this backdrop too | Finnhub |
| **Research → Will it double in 5 years?** | Modeled odds the stock is worth 2× today's price in five years: expected return built from its own growth record (fading toward ~5%), dividend and a valuation drift, volatility from beta and size, run through a lognormal model. Shows the 14.9%/yr hurdle, the inputs, and the middle-80% price range | Finnhub |
| **Research → Analyst Skills** | **Buffett Lens** (computed): seven business-quality tests from Buffett's Berkshire letters (sustained ROE, little debt, moat margins, profitability, consistent earnings growth, real owner earnings, compounding book value) plus an owner-earnings intrinsic value and margin of safety. **DCF** and **Comps** (computed): unlevered-FCF DCF with WACC × terminal-growth sensitivity and editable assumptions; live peer comps with quartiles and implied value. **Claude-written**: Owner's Memo (Buffett's principles), Initiating Coverage, Earnings Analysis, Earnings Preview, Thesis Tracker, Catalyst Calendar, Competitive Analysis, Sector Overview, Morning Note. Claude skills use your Anthropic key; without one, "Copy prompt for Claude" hands you the full prompt with live data to paste into Claude | Finnhub (+ Anthropic key for Claude skills) |
| **Smart Money** | Superinvestor 13F holdings (Buffett, Ackman, Burry), insider Form 4 activity with parsed buy/sell summaries (Musk, Trump, Buffett — extend via `INSIDERS` in the script; each CIK is name-verified against EDGAR before use), and the latest House congress-trade reports (PTRs) with high-profile members starred (Pelosi, Greene, Gottheimer, …) and a link to the Senate's separate EFD search | SEC EDGAR + House Clerk, refreshed daily by GitHub Actions |
| **Portfolio** | Manual positions with live market value, day P&L, total P&L, return %, and allocation bars | localStorage + Finnhub |
| **Top 10** | The strongest 12-month-outlook stocks from an editable candidate pool, ranked by outlook score (analyst consensus 45% + Marrow quality rating 35% + revenue growth 20%). Remove a stock with ✕ when something changes and the next-ranked candidate fills in (restorable); add candidates anytime; "Pressure-test with AI" hands the list to Claude for per-stock risks and removal triggers. Rankings cache for the day; re-rank on demand | Finnhub (your key) |

## Setup

1. Open JARVIS from My Apps and tap its **STOCKS** tab; Marrow runs there in full. (Opening
   `marrow/index.html` directly still works too, from `file://` or any static host.)
2. Tap **SET API KEY** and paste a free [Finnhub](https://finnhub.io/register) key (60 calls/min).
   A key saved earlier by the retired Stock Analysis or Signal Scout apps is reused automatically.
3. The AI analyst works out of the box (built-in, answers from the loaded data). Optionally paste an
   [Anthropic](https://console.anthropic.com/) key to upgrade it to Claude — answers stream inside the
   same chat; nothing opens in new tabs.

Keys live only in your browser's localStorage. Nothing is uploaded anywhere.

## Smart-money data pipeline

`scripts/fetch-smart-money.py` writes `marrow/smartmoney.json` from:

- **SEC EDGAR 13F-HR** — latest holdings for each configured manager (edit `INVESTORS` in the script).
- **SEC EDGAR Form 4** — recent insider filings with transaction summaries (edit `INSIDERS`).
- **House Clerk financial disclosures** — latest periodic transaction reports with PDF links.

The existing `update-holdings.yml` workflow runs it every day at 08:00 UTC and commits changes. Run it
manually anytime with `python3 scripts/fetch-smart-money.py` (SEC asks for a real contact in the
`User-Agent` — update it in the script).

## Analyst skills: sources

- The DCF, Comps, Initiating Coverage, Earnings Analysis, Earnings Preview, Thesis Tracker, Catalyst
  Calendar, Competitive Analysis, Sector Overview and Morning Note skills are adapted from Anthropic's
  [Claude for Financial Services](https://github.com/anthropics/financial-services-plugins) skills,
  licensed under the Apache License 2.0. Changes: methods condensed into in-app prompts and
  calculations, retargeted from Word/Excel deliverables to a single in-app report, and grounded in
  Finnhub's free data (no web access, so unverifiable claims are labeled `[UNVERIFIED]`).
- The Buffett Lens and Owner's Memo are built from the principles Warren Buffett sets out in his
  Berkshire Hathaway shareholder letters. They are a screen in his style, not his own process.
- "Will it double in 5 years?" and the Buy/Sell score built on it are a probability model, not a forecast or advice.

## Notes

- Marrow is a research and education tool for personal use — not investment advice, and it never
  executes trades.
- Free Finnhub covers US-listed symbols; candles/charts are premium-only, which is why Marrow
  sticks to quotes, fundamentals, news, and estimates.
- The AI analyst has no web access; it grounds itself in the live JSON pulled seconds earlier and
  labels anything it can't verify.

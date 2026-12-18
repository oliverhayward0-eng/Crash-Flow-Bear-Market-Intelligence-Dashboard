# Crash Flow & Bear Market Intelligence (2000–2026)

A lightweight, single-file HTML/JS dashboard wired directly to a published Google Sheets data engine (`GOOGLEFINANCE`) to track:

1. **Event Registry (`Event_Registry`)** — Major S&P 500 drawdowns from 2000–2026 classified by market regime (*Deflationary/Growth Shock* vs. *Inflation/Rate Shock*).
2. **Crash Scorecard (`Crash_Scorecard`)** — Peak-to-trough performance of defensive ETFs, Treasuries, Gold, T-Bills, and sectors across every drawdown.
3. **Flow Ratios (`Flow_Ratios`)** — Early-warning capital rotation signals (`XLP/XLY`, `TLT/HYG`, `GLD/SPY`, `IEF/SHY`, `XLU/SPY`).
4. **Overbought Put Scanner (`Overbought_Scanner`)** — Watchlist tracker for identifying extended stocks and put-spread breakdown setups.

## Running Locally
Because browsers can restrict `fetch()` requests from `file://` URLs, run a quick local server or host on GitHub Pages:

```bash
python3 -m http.server 8000
```
Then open `http://localhost:8000`.

## Deploying on GitHub Pages
1. Create a new GitHub repository and push `index.html` and `README.md`.
2. Go to **Settings → Pages**.
3. Under **Source**, choose `Deploy from a branch`, select `main` / `/ (root)`, and click **Save**.
4. Your live dashboard will be available at `https://<your-username>.github.io/<repo-name>/`.

## Notes
- Data automatically refreshes whenever the source Google Sheet recalculates (`Automatically republish when changes are made`).
- This tool is for historical research and risk-management analysis, not financial advice.
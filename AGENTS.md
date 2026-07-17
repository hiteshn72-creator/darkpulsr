# AGENTS.md

## Cursor Cloud specific instructions

DarkPulsr is a single-product app: a static frontend (`index.html`, `js/`) plus a small
Node.js/Express server (`server.js`) that serves the static files and proxies Yahoo Finance
(`/api/yahoo-chart`, `/api/yahoo-search`, `/api/health`) to avoid browser CORS. There is no
database, no build step, and no test/lint tooling in the repo.

### Running

- Start the dev server with `npm start` (alias `npm run dev`); both run `node server.js`.
- The server serves the UI and API on the same port, default `3000` (override with `PORT`).
- Live market data and the embedded chart require outbound HTTPS to Yahoo Finance,
  TradingView (`s3.tradingview.com/tv.js`), and the Tailwind CDN. These are reachable in this
  environment; confirm data flows with `curl "http://localhost:3000/api/yahoo-chart?symbol=AAPL&interval=1d&range=5d"`.

### Notes / gotchas

- `api/*.js` are Vercel serverless functions and `render.yaml` targets Render — they are
  deployment paths, not needed for local dev. Local dev uses only `server.js`.
- Several modules under `js/` (custom Lightweight Charts engine, Binance/CoinGecko feeds,
  symbol-search/indicators modals) are present but not wired into the current `index.html`.
- Known pre-existing app bug (not environment-related): clicking Mundane Grid market cards does
  not switch the TradingView chart symbol; the console shows
  `this.widget.onChartReady is not a function`. The chart renders when a Watchlist symbol is clicked.

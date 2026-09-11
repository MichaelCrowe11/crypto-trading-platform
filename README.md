# crypto-trading-platform

CryptoCrowe: a Node.js server and browser dashboard that connects to crypto exchanges through ccxt and places orders when given exchange API keys.

## Status

`experimental`

All 28 commits fall between 2025-09-14 and 2025-09-18. Nothing has been committed since. On 2026-09-10 the server installed and started in demo mode, so the code is not dead, but it is untested and unfinished.

What does not work:

- `npm test` fails. jest is not a dependency and there are no test files.
- `npm run build` calls webpack, which is not a dependency.
- The server crashes on start unless `SUPABASE_URL` and `SUPABASE_SERVICE_KEY` are set, even in demo mode.
- The Fly.io app `crowe-crypto` (fly.toml) no longer answers. `curl https://crowe-crypto.fly.dev/health` got a connection reset on 2026-09-10.
- The Railway files (`railway.json`, `railway.toml`, `.env.railway`) point at placeholder URLs. Nothing is deployed there.
- `backtestStrategy` in `src/services/StrategyManager.js` is a placeholder that returns fixed numbers. There is no backtesting.

## Install and first run

Run on 2026-09-10 with Node v26.5.0 and npm 11.17.0. The lockfile installed clean.

```
git clone https://github.com/MichaelCrowe11/crypto-trading-platform
cd crypto-trading-platform
npm ci
PORT=18088 SUPABASE_URL=https://placeholder.supabase.co SUPABASE_SERVICE_KEY=placeholder node server.js
```

Output, trimmed:

```
Loading secrets from environment...
Coinbase trading credentials not found or incomplete
warn: Running in DEMO mode
info: CryptoCrowe server running on port 18088
info: Health check: http://localhost:18088/health
```

In a second shell:

```
$ curl -s http://127.0.0.1:18088/health
{"status":"healthy","timestamp":"2026-09-11T04:52:10.700Z","app":"CryptoCrowe","version":"2.0.0","services":{"mongodb":false,"redis":false}}
$ curl -s http://127.0.0.1:18088/api/status
{"status":"online","version":"1.0.0","timestamp":1789102330713,"services":{"exchanges":"connected","database":"disconnected","redis":"disconnected","websocket":"active"}}
```

`GET /` returned the dashboard HTML with status 200.

Steps not run: MongoDB, Redis, a real Supabase project, exchange API keys, OpenAI or Anthropic keys, `npm run db:migrate`, the Docker build, `fly deploy`, and any Railway command. No order was placed.

## What runs today

- `server.js`: Express server with `/health`, `/api/status`, auth routes that call Supabase, trade and portfolio routes, Socket.io, and a cron that runs active strategies every minute. Serves `public/index.html`.
- `src/exchanges/ExchangeManager.js`: ccxt wrappers for Coinbase Pro, Binance, Kraken, FTX, and KuCoin. FTX no longer exists as an exchange.
- `src/services/StrategyManager.js`: five strategy templates (dca, smaGrid, meanReversion, momentum, arbitrage) with parameter schemas and signal logic.
- `src/services/AITradingOrchestrator.js`: calls the OpenAI and Anthropic HTTP APIs for trade decisions when keys are set. Not run.
- `config/live-trading-config.js`: hardcoded live settings. `mode: 'PRODUCTION'`, `paperTrading: false`, `autoTrade: true`, $10 minimum trade, $100 assumed balance.
- `public/`: dashboard, TradingView widgets, MetaMask and WalletConnect connectors.

## Roadmap

None committed. The only open item is a Dependabot pull request bumping `validator`.

## Limits

- This is not financial advice. Nothing in the repository shows that a real-money trade was ever completed or that any strategy was validated. Treat the trading code as untested.
- With exchange API keys present, `server.js` starts `SimpleLiveTrading` with `paperTrading: false` and will place real orders. Do not run it with funded exchange keys.
- The backtest endpoint returns canned numbers. Do not use them as performance evidence.
- `deploy-to-railway.sh`, `railway-deploy-cli.sh`, `DEPLOY_NOW.md`, and `DEPLOY_RAILWAY_NOW.md` contain fixed `JWT_SECRET`, `SESSION_SECRET`, and `INTERNAL_API_KEY` values. They are public. Generate new ones with `npm run generate:secrets` before any deploy.
- No tests exist. The CI workflow tolerates missing lint, test, and build steps.

## License and contact

MIT (see LICENSE).

Contact: michael@crowelogic.com

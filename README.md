# Trading MCP Server

MCP server for **Binance market data** and **Polymarket prediction markets**, deployable to Netlify in minutes.

## Tools included

### Binance (no API key needed)
| Tool | What it does |
|---|---|
| `binance_price` | Current price(s) — one symbol or all USDT pairs |
| `binance_ticker_24h` | 24h stats: change %, volume, high/low |
| `binance_klines` | OHLCV candlestick data (1m → 1w) |
| `binance_orderbook` | Live bid/ask book |
| `binance_top_movers` | Top gainers & losers in 24h |

### Polymarket
| Tool | Needs API key? | What it does |
|---|---|---|
| `polymarket_markets` | No | Search/list active markets |
| `polymarket_market` | No | Full market details + token IDs |
| `polymarket_orderbook` | No | Live order book for an outcome |
| `polymarket_trades` | No | Recent trade history |
| `polymarket_place_order` | **Yes** | Place a limit order |
| `polymarket_positions` | **Yes** | View open positions |

---

## Deploy to Netlify

### Option A — Netlify CLI (recommended)

```bash
npm install -g netlify-cli
cd trading-mcp
netlify login
netlify init        # create a new site
netlify deploy --prod
```

### Option B — GitHub → Netlify

1. Push this folder to a GitHub repo
2. Go to [app.netlify.com](https://app.netlify.com) → **Add new site → Import from Git**
3. Select your repo, leave build settings as-is, click **Deploy**

---

## Set environment variables (for Polymarket trading)

In Netlify → your site → **Site configuration → Environment variables**, add:

```
POLYMARKET_API_KEY      = <from polymarket.com → Profile → API>
POLYMARKET_API_SECRET   = <from polymarket.com → Profile → API>
POLYMARKET_PASSPHRASE   = <chosen when creating the API key>
```

Market data (Binance + Polymarket read-only) works without any keys.

---

## Add to Claude.ai as a connector

1. Open **Claude.ai → Settings → Connectors → Add custom connector**
2. Enter your Netlify URL:
   ```
   https://<your-site-name>.netlify.app/mcp
   ```
3. Click **Connect** — done! Claude will now have access to all tools above in every conversation.

---

## Get Polymarket API credentials

1. Go to [polymarket.com](https://polymarket.com) and sign in
2. Click your profile → **API**
3. Generate a new key — save the key, secret, and passphrase
4. Add them to Netlify env vars (see above)

> Note: Polymarket trading uses the CLOB (Central Limit Order Book) API. 
> Your account needs USDC deposited on Polygon to place orders.

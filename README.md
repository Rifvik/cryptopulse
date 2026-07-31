# CryptoPulse ⚡

> Real-time cryptocurrency price tracker powered by **Binance WebSocket** — sub-second live updates, zero API key required.

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen?style=flat-square)](https://rifvik.github.io/cryptopulse)
[![Binance API](https://img.shields.io/badge/data-Binance%20WebSocket-f0b90b?style=flat-square)](https://binance.com)
[![No API Key](https://img.shields.io/badge/API%20key-not%20required-blue?style=flat-square)]()
[![Single File](https://img.shields.io/badge/build-single%20HTML%20file-purple?style=flat-square)]()

---

## Screenshots

### Live Price Grid
![CryptoPulse main grid — 11 assets with real-time WebSocket ticks, sparkline charts, 24h stats](assets/screenshot-grid.png)

### Search & Add Any Coin
![Search dropdown showing BNB results with + Add buttons](assets/screenshot-search.png)

---

## Features

| Feature | Detail |
|---|---|
| ⚡ **Real-time WebSocket** | Binance `wss://` stream — sub-second price ticks |
| 📊 **Sparkline charts** | Pre-seeded from 24 × 5m Binance klines, live-updated |
| 🔍 **Search 300+ coins** | Instant autocomplete across all Binance USDT pairs |
| ➕ **Dynamic watchlist** | Add / remove coins live, persisted in `localStorage` |
| 📈 **24h Stats** | High, Low, Volume shown per card |
| 🔴🟢 **Price flash** | Green ▲ / Red ▼ flash on every tick |
| 🌐 **Scrolling ticker** | Horizontal strip with all watched prices, pauses on hover |
| 💀 **Skeleton loaders** | Shimmer placeholders while fetching initial data |
| 🔁 **Auto-reconnect** | Exponential backoff on WebSocket disconnect |
| 💾 **localStorage** | Your watchlist survives page reload |
| 🚀 **Zero dependencies** | Single `index.html` — no build step, no API key |

---

## Quick Start

```bash
# Clone
git clone https://github.com/Rifvik/cryptopulse.git
cd cryptopulse

# Open directly in browser
start index.html

# Or serve locally
python -m http.server 8080
# then open http://localhost:8080
```

---

## Deploy

### GitHub Pages
1. Go to **Settings → Pages**
2. Source: **Deploy from branch → main → / (root)**
3. Visit `https://rifvik.github.io/cryptopulse`

### Vercel (one command)
```bash
npx vercel --yes
```

---

## Tech Stack

- **HTML5** — semantic structure
- **Tailwind CSS** (CDN) — utility-first styling
- **Vanilla JavaScript** — zero frameworks
- **Binance WebSocket API** — `wss://stream.binance.com:9443/ws`
- **Binance REST API** — initial 24h ticker + 5m klines
- **Google Fonts** — Inter + JetBrains Mono

---

## API Usage

| Endpoint | Purpose | Rate Limit |
|---|---|---|
| `wss://stream.binance.com:9443/ws` | Live price ticks | No limit (push) |
| `GET /api/v3/ticker/24hr` | Initial price + stats | 1200 req/min |
| `GET /api/v3/klines` | Sparkline seed data | 1200 req/min |
| `GET /api/v3/ticker/price` | Search index (lazy) | 1200 req/min |

> No API key required for any of the above.

---

## License

MIT — free to use, fork, and deploy.

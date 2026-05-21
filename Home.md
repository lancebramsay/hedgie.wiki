# Open Hedgie

**Hedgie is a household budget planner that belongs entirely to you.**

No account. No subscription. No company holding your data. Just a single file you open in a browser — on any device, any time, fully offline if you want it to be.

When you're ready for more, Hedgie connects to free services you already trust: GitHub, Dropbox, and others for cloud sync; CoinGecko, Finnhub, and more for live prices. Nothing proprietary, nothing locked in. Every feature is built on open tools that stay free.

**Stable:** [hedgie.pages.dev](https://hedgie.pages.dev) — Cloudflare Pages, fully tested releases<br>
**Pilot:** [lancebramsay.github.io/hedgie](https://lancebramsay.github.io/hedgie) — GitHub Pages, latest updates<br>
**Current stable:** v2.5.9 | **Pilot:** v2.5.9<br>
**GitHub:** [github.com/lancebramsay/hedgie](https://github.com/lancebramsay/hedgie)

---

## Quick links

| Topic | Wiki page |
|---|---|
| First time setup | [[Getting Started]] |
| Setting up cloud sync | [[Cloud Sync]] |
| Logging purchases | [[Log Receipt]] |
| Monthly budget report | [[Monthly Report]] |
| Custom notifications | [[Notifications]] |
| Install to home screen | [[PWA Install]] |
| Backing up your data | [[Data Management]] |
| Multi-user households | [[Multi-User Households]] |
| Payload encryption | [[Encryption]] |
| Den feature set | [[Den]] |
| NFT licensing & Den unlock | [[NFT Licensing]] |
| Community app (marketplace, staking, signals) | [[Community App]] |
| Native Hedgie app | [[Native Hedgie]] |
| Roadmap overview | [[Roadmap]] |

---

## What is Open Hedgie?

**Hedgie is a household budget planner that belongs entirely to you.**

No account. No subscription. No company holding your data. Just a single file you open in a browser — on any device, any time, fully offline if you want it to be.

When you're ready for more, Hedgie connects to free services you already trust: GitHub, Dropbox, and others for cloud sync; CoinGecko, Finnhub, and more for live prices. Nothing proprietary, nothing locked in. Every feature is built on open tools that stay free.

---

## App structure

Four primary tabs, accessible by tapping or swiping left/right:

| Tab | Purpose |
|---|---|
| **Log receipt** | Log purchases, manage receipts, view this month's activity |
| **Den** *(Preview)* | Liabilities, investment portfolio, savings goals, and net worth chart |
| **Monthly report** | Budget vs actual breakdown, user attribution, Hibernation View |
| **Budget planner** | Set income, expense lines, categories, and rainy day buffer |

The Den tab requires **Den Preview** to be enabled in Settings → Den.

Settings are accessed via the **gear icon** in the bottom corner. Notifications via the **bell icon** in the top bar.

---

## Settings

Settings are organized into sections:

| Section | Contents |
|---|---|
| **Identity** | Display name, signature color, shared key, encryption |
| **Data** | Backup, restore, export, archived receipt export, data retention |
| **Sync** | Cloud provider, credentials, pull/push/force refresh, payload health |
| **Den** | Den Preview toggle, price feed, API keys |
| **Wallet** | Etherscan key, transaction import direction, auto-import, gas fees |
| **Notifications** | Built-in notification toggles, custom rule builder |
| **Appearance** | Dark mode, dark mode button visibility, left-hand mode |
| **Danger zone** | Targeted clears (receipts, vendor memory, Den data) and full resets |

---

## Den Preview

An optional **Den Preview** toggle in Settings → Den unlocks the full **Den tab**:

- **Liabilities** — loan, credit, lease, and other financing accounts with balance, interest rate, payoff estimate, and budget line linking
- **Portfolio** — stock, ETF, crypto, CD/Savings, and other investment positions with units, cost basis, current price, and gain/loss
- **Performance chart** — aggregate portfolio value over 1D / 1W / 1M / 3M / 6M / 1Y; purchase-date-aware
- **Savings goals** — named targets with progress bar and budget line link
- **Net worth summary** — donut pie chart; total assets, liabilities, and net worth
- **Live price feed** — CoinGecko (free), Finnhub, Twelve Data, Alpha Vantage
- **Wallet balances** — connect a public 0x address or browser wallet; pulls ETH, POL, USDC, USDT, and DAI across Ethereum, Arbitrum, Base, and Polygon
- **Transaction import** — Etherscan API key optional; fetches transaction history into a review queue before logging as receipts

All Den data is stored and synced in the shared payload immediately — no retagging needed when future phases arrive.

→ [[Den]] for full documentation

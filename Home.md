# Open Hedgie

> A free, open-source household budget planner — no accounts, no subscriptions, no dependencies. One HTML file that works anywhere.

**Stable:** [hedgie.pages.dev](https://hedgie.pages.dev) — Cloudflare Pages, fully tested releases<br>
**Pilot:** [lancebramsay.github.io/hedgie](https://lancebramsay.github.io/hedgie) — GitHub Pages, latest updates<br>
**Current stable:** v1.8.4 | **Pilot:** v2.5.0<br>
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

It is designed to be:

- **Private** — your data never touches a third-party server unless you explicitly configure a sync provider
- **Portable** — works in any modern browser on any device, including as an installable PWA
- **Lightweight** — the entire app is one file under 200KB
- **Household-ready** — multi-user receipt attribution, shared sync, and conflict resolution built in

---

## App structure

Four primary tabs, accessible by tapping or swiping left/right (Den tab requires Den Preview to be enabled in Settings):

| Tab | Purpose |
|---|---|
| **Log receipt** | Log purchases, manage receipts, view this month's activity |
| **Monthly report** | Budget vs actual breakdown, user attribution, Hibernation View |
| **Budget planner** | Set income, expense lines, categories, and rainy day buffer |
| **Den** *(Preview)* | Liabilities, investment portfolio, savings goals, and net worth chart |

Settings are accessed via the **⚙ gear icon** in the bottom-right corner. Notifications via the **🔔 bell** in the top-right.

---

## Den Preview

An optional **Den Preview** toggle in Settings unlocks the full **Den tab** for tracking long-term assets and liabilities alongside the monthly budget:

- **Liabilities** — loan, credit, lease, and other financing accounts with balance, interest rate, payoff estimate, and budget line linking
- **Portfolio** — stock, ETF, crypto, and other investment positions with units, cost basis, current price, and gain/loss
- **Savings goals** — named targets with progress bar, remaining balance, and budget line link
- **Net worth summary** — donut pie chart breaking down asset classes; total assets, liabilities, and net worth
- **Live price feed** — optional price API for current stock and crypto prices (CoinGecko, Finnhub, Twelve Data, Alpha Vantage)
- **Category types** — assign each category as Expense, Savings, or Investment; affects income remaining and notifications

All Den data is stored and synced immediately in the shared schema. The native Hedgie app will read it natively without requiring users to retag anything.

→ [[Den]] for full documentation

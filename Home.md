# Open Hedgie

> A free, open-source household budget planner — no accounts, no subscriptions, no dependencies. One HTML file that works anywhere.

**Stable:** [hedgie.pages.dev](https://hedgie.pages.dev) — Cloudflare Pages, fully tested releases<br>
**Pilot:** [lancebramsay.github.io/hedgie](https://lancebramsay.github.io/hedgie) — GitHub Pages, latest updates<br>
**Current stable:** v1.8.4 <br>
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

Open Hedgie is the open-source, web-based edition of the Hedgie budgeting tool. It runs entirely from a single `index.html` file — no server, no build step, no dependencies. Budget data is held in memory and pushed to your cloud sync provider automatically; without cloud sync, data must be exported as a local backup to survive tab closes.

It is designed to be:

- **Private** — your data never touches a third-party server unless you explicitly configure a sync provider
- **Portable** — works in any modern browser on any device, including as an installable PWA
- **Lightweight** — the entire app is one file under 200KB
- **Household-ready** — multi-user receipt attribution, shared sync, and conflict resolution built in

---

## App structure

Three primary tabs, accessible by tapping or swiping left/right:

| Tab | Purpose |
|---|---|
| **Log receipt** | Log purchases, manage receipts, view this month's activity |
| **Monthly report** | Budget vs actual breakdown, user attribution, Hibernation View |
| **Budget planner** | Set income, expense lines, categories, and rainy day buffer |

Settings are accessed via the **⚙ gear icon** in the bottom-right corner. Notifications via the **🔔 bell** in the top-right.

---

## Den Preview

An optional **Den Preview** toggle in Settings enables early Den data features that will carry forward to the native Hedgie app:

- **Financing account tagging** — tag receipts as payments towards a loan, credit line, lease, or other.
- **Category types** — assign each category a type: Expense, Savings, or Investment

All Den Preview data is stored and synced immediately. When the native Hedgie app launches, it will read this data natively without requiring users to retag anything.

Category types also affect Open Hedgie directly: income remaining excludes savings contributions (savings stays liquid) but still counts investment receipts (CDs, retirement, etc.) since that money is genuinely unavailable; budget-warning notifications skip savings and investment categories.

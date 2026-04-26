# Open Hedgie

> A free, open-source household budget planner — no accounts, no subscriptions, no dependencies. One HTML file that works anywhere.

**Live:** [lancebramsay.github.io/hedgie](https://lancebramsay.github.io/hedgie)<br> 
**Mirror:** [hedgie.pages.dev](https://hedgie.pages.dev)<br>
**Current stable:** v1.7.1 <br>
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
| Future plans | [[Roadmap]] |

---

## What is Open Hedgie?

Open Hedgie is the open-source, web-based edition of the Hedgie budgeting tool. It runs entirely from a single `index.html` file — no server, no build step, no dependencies. Data lives in browser `localStorage` with optional cloud sync across household devices.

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

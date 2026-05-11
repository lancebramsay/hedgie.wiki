# Roadmap

---

## Phase 1 — Now: Open Hedgie

Open Hedgie is the stable, free, open-source web edition. It is a complete household budgeting tool and will continue to receive maintenance updates and bug fixes.

Current stable: **v1.8.4** | Pilot: **v2.3.1**

Ongoing focus areas:
- Stability and performance
- Sync reliability improvements
- Notification and reporting enhancements
- Schema additions that maintain backward compatibility

**Den Preview** — an opt-in toggle in Settings unlocks the full Den tab today: liabilities, investment portfolio, savings goals, a net worth pie chart, and an optional live price feed (CoinGecko, Finnhub, Twelve Data, Alpha Vantage). All data is stored and synced immediately in the shared schema, ready for future phases to read natively on day one. See [[Den]] for details.

---

## Phase 2 — Next: NFT ecosystem

The NFT ecosystem is the next major phase, building out the Hedgehog Den collection and community infrastructure before the native app.

### Hedgehog Den NFT collection

A generative hedgehog NFT collection that doubles as a self-sovereign Den license — no account, no subscription. Each NFT unlocks Den features on Open Hedgie and is valid across Ethereum, Arbitrum, Base, and Polygon.

→ [[NFT Licensing]]

### Den on the web

With an NFT in hand, Den features unlock directly in Open Hedgie. The full Den feature set — financing accounts, debt tracking, special event planning, surplus allocation — becomes available in the browser app users already have.

→ [[Den]]

### Community app

A separate web application serving as the Hedgehog Den ecosystem hub: NFT marketplace (swap or sell), staking hub (stake NFTs to earn `$HEDGE` participation tokens), and a non-binding community signal board for charitable giving, development fund direction, open polls, and a budgeter's idea exchange.

→ [[Community App]]

---

## Phase 3 — Later: Native Hedgie (iOS / macOS)

With the NFT ecosystem and community established, the native Hedgie app follows — bringing the full Den feature set to iOS and macOS with deeper Apple ecosystem integration.

- **SwiftUI** — native iOS and macOS app
- **CloudKit sync** — background sync across Apple devices
- **Sign in with Apple** — identity layer for App Store authentication and wallet access
- **iCloud Keychain** — seed phrase backup tied to Apple identity
- **Paid App Store download** — Den features included in the purchase price; NFT ownership used for Den unlock on the web

→ [[Native Hedgie]]

---

## Product summary

| Phase | Product | Platform | Cost | Den unlock |
|---|---|---|---|---|
| 1 | **Open Hedgie** | Web (any browser) | Free, open-source | Den Preview (partial, free) |
| 2 | **Open Hedgie + Den** | Web (any browser) | NFT (Ethereum / Arbitrum / Base / Polygon) | Full Den via NFT |
| 2 | **Community App** | Web | Free to use | — |
| 3 | **Native Hedgie** | iOS / macOS | Paid App Store download | Full Den included |

---

**→ Back to:** [[Home]]

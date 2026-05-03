# Roadmap

---

## Open Hedgie (current)

Open Hedgie is the stable, free, open-source web edition. It is a complete household budgeting tool and will continue to receive maintenance updates and bug fixes.

Current stable: **v1.8.4**

Ongoing focus areas:
- Stability and performance
- Sync reliability improvements
- Notification and reporting enhancements
- Schema additions that maintain backward compatibility

**Den Preview** — an opt-in toggle in Settings enables early Den data features today. All data is stored and synced immediately, ready for the native app to read on day one. See [[Den]] for details.

---

## Den

Den is the expanded financial planning feature set — financing accounts, debt tracking, special event planning, and surplus allocation. It ships in full with the native Hedgie app and is partially available today via Den Preview in Open Hedgie.

→ [[Den]]

---

## Native Hedgie (planned)

A native app for iOS and macOS built with SwiftUI. Ships the full Den feature set alongside deeper Apple ecosystem integration: CloudKit sync, Sign in with Apple, iCloud Keychain wallet backup, seed phrase management, and NFT-based Den unlock across Ethereum, Arbitrum, Base, and Polygon.

→ [[Native Hedgie]]

---

## NFT licensing

Den feature unlocking on Open Hedgie (web) uses Ethereum NFT ownership — a self-sovereign, account-free license in the form of a generative hedgehog collection. The native app uses Apple In-App Purchase on iOS.

→ [[NFT Licensing]]

---

## Community app (planned)

A separate web application serving as the hub for the Hedgehog Den NFT ecosystem — NFT marketplace (swap or sell), staking hub (stake NFTs to earn `$HEDGE` participation tokens), and a non-binding community signal board for charitable giving, development fund signals, open polls, and a budgeter's idea exchange.

→ [[Community App]]

---

## Product summary

| Product | Platform | Cost | Sync |
|---|---|---|---|
| **Open Hedgie** | Web (any browser) | Free, open-source | JSONBin, Gist, Dropbox, self-hosted |
| **Open Hedgie + Den** | Web (any browser) | NFT unlock (Ethereum / Arbitrum / Base / Polygon) | Same as above |
| **Native Hedgie** (planned) | iOS / macOS | Paid (App Store IAP) | CloudKit |

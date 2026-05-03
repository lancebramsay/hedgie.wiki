# Native Hedgie

Native Hedgie is the planned iOS and macOS app built with SwiftUI. It is **Phase 3** of the Hedgie roadmap, following the NFT ecosystem and Community App (Phase 2). It ships the full **Den** feature set alongside deeper Apple ecosystem integration and robust identity and wallet management.

Den features are first delivered on the web via NFT unlock in Phase 2. The native app brings the same feature set to iOS and macOS with native Apple infrastructure — CloudKit sync, Sign in with Apple, and iCloud Keychain wallet management. Den features are included in the paid App Store download price — no separate unlock needed on iOS.

---

## Den features

The native app delivers the complete Den feature set — financing accounts, debt tracking, special event planning, and surplus allocation. See [[Den]] for the full feature breakdown.

All data logged in Open Hedgie with Den Preview enabled carries forward to the native app on day one via the shared sync payload schema.

---

## Cloud sync

The native app uses **CloudKit** as its primary sync provider, giving households seamless background sync across all Apple devices with no configuration required. The existing sync providers (GitHub Gist, Dropbox, JSONBin, self-hosted) remain available for cross-platform households where one member uses Open Hedgie on the web.

---

## Identity management

### Sign in with Apple

The native app uses **Sign in with Apple** for authentication. This provides a stable, anonymous user identifier tied to the user's Apple account — no email, no password, no separate Hedgie account.

Sign in with Apple serves two roles:
- Authenticates the user for App Store purchase validation and wallet access
- Scopes the iCloud Keychain item that stores the Ethereum wallet seed phrase

### Wallet and seed phrase

The native app manages an Ethereum wallet on behalf of the user, used for NFT ownership verification and wallet-derived sync encryption.

#### The seed phrase is the root

The app stores the **BIP-39 seed phrase** (12 or 24 words) rather than the raw private key. The private key and wallet address are always derived from it via BIP-32/BIP-44 derivation — the full wallet can always be reconstructed from the phrase alone, independent of any Apple infrastructure.

#### Generate or import

On first launch the user chooses:

- **Generate** — the app creates a fresh seed phrase. Recommended for new users with no existing wallet.
- **Import** — the user pastes an existing seed phrase from MetaMask or any BIP-39-compatible wallet. Users who already hold a Hedgie Den NFT on an existing wallet use this path — the same wallet works on both Open Hedgie (web) and the native app without minting again.

#### iCloud Keychain backup

The seed phrase is stored in the **iOS Keychain with iCloud sync enabled**, scoped to the Sign in with Apple identifier:

- iCloud Keychain syncs the item across all of the user's Apple devices, end-to-end encrypted
- Access requires **Face ID / Touch ID** — physical device possession is required even after sync

The full access chain: **Apple ID proves identity → Keychain item scoped to that identity → biometrics gate the read.**

#### MFA-gated seed phrase reveal

The seed phrase is never displayed by default. To reveal it the user must pass:

1. **Re-authenticate with Sign in with Apple** — confirms Apple identity
2. **Face ID / Touch ID** — confirms physical device possession
3. **App PIN** (optional, user-configured) — third factor for users who want it

All required factors must pass before the phrase is shown.

#### Recovery matrix

| Scenario | Recovery path |
|---|---|
| New device, Apple ID intact | Sign in with Apple → iCloud Keychain syncs → Face ID → wallet restored automatically |
| Apple ID lost | Enter seed phrase manually → wallet restored, no Keychain needed |
| Forgot seed phrase, Apple ID intact | MFA flow → app reveals seed phrase → write it down |
| Both Apple ID and seed phrase lost | Unrecoverable — inherent to self-custody |

### Wallet-derived sync encryption

With the wallet present, Hedgie's sync encryption key can be derived from a **wallet signature** rather than a manually shared secret — eliminating the AirDrop key-sharing step entirely.

- The app presents a fixed challenge string (e.g. `"hedgie-sync-v1"`)
- The user's wallet signs it — producing a deterministic signature for that wallet
- The signature is hashed to produce the AES-256 encryption key
- Any device with the same wallet produces the same key independently

For multi-user households where both partners hold wallets, a shared household key is derived by signing a common challenge that incorporates both wallet addresses in canonical order. Both partners arrive at the same key without ever transmitting it.

The sync providers (CloudKit, GitHub Gist, Dropbox, etc.) and payload format are unchanged — only the key derivation source changes. Users without a wallet continue to use the existing manual key model.

---

## NFT system

Den feature unlocking uses a **platform-appropriate approach** on each surface:

| Platform | Unlock method |
|---|---|
| **Open Hedgie** (web) | Ethereum NFT ownership |
| **Native Hedgie** (iOS / macOS, App Store) | Paid App Store download |

Both deliver the same Den feature set. On iOS, Den features are included in the paid download — no separate unlock needed. On the web, NFT ownership is the unlock mechanism.

### Supported networks

The Hedgie Den NFT contract is deployed across four networks, giving users flexibility in gas cost and preferred ecosystem:

| Network | Type | Gas cost | Notes |
|---|---|---|---|
| **Ethereum** | L1 mainnet | Highest | Most decentralized and prestigious; suitable for users who already hold ETH |
| **Arbitrum** | Ethereum L2 | Very low | Full EVM compatibility; strong DeFi ecosystem |
| **Base** | Ethereum L2 | Very low | Built by Coinbase; accessible onramps for non-crypto-native users |
| **Polygon** | Ethereum sidechain | Lowest | Widest wallet support; best entry point for first-time NFT buyers |

All four networks share the same NFT contract standard (ERC-721). The Hedgie verification backend accepts proof of ownership from any of the four — minting on any one network unlocks Den features on Open Hedgie.

### The collection — Hedgehog Den

Rather than a plain license token, the NFT is a **generative hedgehog collection** — each one unique, each one a Den license. See [[NFT Licensing]] for the full collection design, on-chain SVG architecture, signature color seeding, achievement-based trait evolution, and verification flow.

---

**→ Next:** [[Roadmap]] — Roadmap overview

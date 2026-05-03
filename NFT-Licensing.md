# NFT Licensing — Den Feature Unlock

This page documents the planned approach for unlocking Den features in Open Hedgie using Ethereum NFT ownership as a self-sovereign, account-free license.

---

## Philosophy

Open Hedgie has no accounts, no backend, and no dependencies. The NFT licensing model is chosen specifically because it preserves that philosophy:

- The user holds their own private key — no Hedgie account, no email, no password
- Proof of ownership is cryptographically verifiable without a Hedgie server in the loop (after initial verification)
- The NFT is portable, transferable, and permanently owned by the user
- It differs meaningfully from traditional account-based licensing

---

## Hybrid model

Den feature unlocking uses a **platform-appropriate approach** on each surface:

| Platform | Unlock method |
|---|---|
| **Open Hedgie** (web) | Ethereum NFT ownership |
| **Hedgie** (iOS / macOS, App Store) | Paid App Store download |

Both deliver the same Den feature set. On iOS, Den features are included in the paid download — no separate unlock needed. On the web, NFT ownership is the primary mechanism.

---

## How it works — web

### Initial unlock flow

1. User taps **Unlock Den** in Settings
2. App prompts wallet connection (MetaMask, WalletConnect, Coinbase Wallet)
3. App generates a challenge string; user signs it with their wallet private key — proves ownership without exposing the key
4. Signed message is sent to a lightweight Hedgie verification endpoint
5. Endpoint queries Ethereum to confirm the wallet holds a Hedgie Den NFT
6. If valid, endpoint returns a **JWT signed with Hedgie's private key** (long expiry — 1 year)
7. JWT is stored in `settings.denLicenseToken` and included in the sync payload

### Ongoing verification (offline-capable)

On every app load, the JWT is verified locally against Hedgie's **public key embedded in the HTML** — no network call, works fully offline.

```javascript
function denUnlocked() {
  const token = settings.denLicenseToken;
  if (!token) return false;
  return verifyJWT(token, HEDGIE_PUBLIC_KEY);
}
```

Den UI blocks render `if (!denUnlocked()) return` — instant, no roundtrip.

### What the backend sees

Only a wallet address and a cryptographic signature. No names, no financial data, no sync payload contents.

### Dependencies added to index.html

- Raw `window.ethereum` calls for wallet connection and message signing (~5 KB, no ethers.js bundle required)
- Hedgie's public key (a few hundred bytes) for JWT verification

---

## The NFT collection — Hedgehog Den

Rather than a plain license token, the NFT is a **generative hedgehog collection** — each one unique, each one a Den license.

### Generative traits

Each hedgehog is assembled from randomized trait layers at mint:

- Spike shape and color
- Eye style and expression
- Accessories (tiny spreadsheet, coin, cloud icon, etc.)
- Background
- Underbelly color
- **Chain badge** — a permanent visual marker identifying the network the NFT was minted on

Rarity tiers emerge naturally from trait combinations.

### Chain badge

Each NFT carries a permanent visual badge in its SVG image identifying the chain it was minted on. The badge is encoded as a trait at mint time and cannot change — it is as immutable as the chain itself.

| Chain | Badge |
|---|---|
| Ethereum | Ξ diamond mark |
| Arbitrum | Blue orbit arc |
| Base | Blue "B" mark |
| Polygon | Purple diamond |

The chain is also stored as a metadata trait (`"chain": "base"`, `"chain": "ethereum"`, etc.), making it filterable in any NFT marketplace. Two hedgehogs with identical generative traits but minted on different chains are visually and metadata-distinct. It honestly represents where the NFT originated and gives each chain's community a recognisable identity within the collection.

### Signature color seeding

The user's chosen **Hedgie signature color** (set in Identity settings or at the welcome screen) seeds the hedgehog's color palette at mint — spike color, underbelly, and background all derive from it. Two people who both pick blue get visually similar but not identical hedgehogs (other traits are still randomized). The result is an NFT that genuinely reflects the owner's Hedgie identity.

### On-chain SVG

The smart contract generates the hedgehog SVG directly from stored trait attributes. The token URI returns a complete, self-contained image with no external dependencies — no IPFS, no server. The hedgehog exists as long as Ethereum does.

```solidity
function tokenURI(uint256 tokenId) public view returns (string memory) {
    Traits memory t = traits[tokenId];
    string memory svg = buildHedgehogSVG(t.spikeColor, t.eyeStyle, t.accessory, ...);
    return string(abi.encodePacked(
        'data:application/json;base64,',
        Base64.encode(bytes(buildMetadata(svg, t)))
    ));
}
```

This approach is considered prestigious in the NFT space ("100% on-chain") and aligns directly with Hedgie's self-contained, dependency-free philosophy.

### Achievement-based trait evolution

Non-financial milestones can unlock new accessories or badges over time:

| Milestone | Trait added |
|---|---|
| Den early adopter (minted before launch) | Founder badge |
| 12 consecutive months synced | Gold cloud icon |
| First local backup | Briefcase accessory |
| Multi-user household | Pair of eyes (second hedgehog peeking) |

No financial data ever touches the chain — only behavioral achievements verified by the Hedgie backend.

---

## Supply and pricing

The exact supply model is TBD, but a tiered approach is worth considering:

| Tier | Supply | Notes |
|---|---|---|
| **Founding Hedgehogs** | Fixed (e.g. 1,000–5,000) | Rarest traits, early-adopter badge, lower mint price |
| **Open edition** | Unlimited (or large cap) | Standard traits, slightly reduced variance |

Scarcity in the founding collection motivates early minting. An open edition ensures Den remains accessible long-term without a secondary market barrier.

---

## Supported networks

The Hedgie Den NFT contract is deployed across four networks. Users mint on whichever network suits their preference — the Hedgie verification backend accepts proof of ownership from any of them.

| Network | Type | Gas cost | Notes |
|---|---|---|---|
| **Ethereum** | L1 mainnet | Highest | Most decentralized and prestigious; for users already holding ETH |
| **Arbitrum** | Ethereum L2 | Very low | Full EVM compatibility; strong DeFi ecosystem |
| **Base** | Ethereum L2 | Very low | Built by Coinbase; accessible onramps for non-crypto-native users |
| **Polygon** | Ethereum sidechain | Lowest | Widest wallet support; best entry point for first-time NFT buyers |

All four share the same ERC-721 standard. Minting on any one network unlocks Den features on Open Hedgie — no need to mint on multiple chains.

---

## Infrastructure components

| Component | What it is |
|---|---|
| ERC-721 smart contract | NFT with on-chain SVG generation and chain badge; identical contract deployed on all four networks |
| ERC-20 (`$HEDGE`) + staking registry | Chain-native participation token and staking registry; identical contracts deployed on all four networks |
| JWT keypair | Generated once; public key embedded in `index.html` |
| Verification endpoint | Queries all four chains for NFT ownership and `$HEDGE` balance; returns signed JWT; no user data stored |
| Mint site | External page for minting (separate from Open Hedgie) |

---

## Wallet-derived sync encryption

The NFT ownership model opens an upgrade to Hedgie's existing sync encryption that eliminates the manual key-sharing step entirely.

### Current model

Hedgie currently uses a manually generated shared secret for HMAC signing and optional AES-256-GCM encryption. Household members share this key out-of-band (AirDrop, iMessage). It works, but the key distribution step is friction and the key has no cryptographic tie to any identity.

### Wallet-derived model

With a connected wallet, the shared secret can be replaced by a **key derived from a wallet signature**:

1. The app presents a fixed, well-known challenge string (e.g. `"hedgie-sync-v1"`)
2. The user signs it with their wallet — produces a deterministic signature for that wallet
3. The signature is hashed to produce the AES encryption key
4. Any device presenting the same wallet produces the same key — no manual sharing required

For multi-user households where both partners hold NFTs, a shared household key can be derived by signing a common challenge that incorporates both wallet addresses in a canonical order. Both partners independently arrive at the same key without ever transmitting it.

### Why this matters

| | Current model | Wallet-derived model |
|---|---|---|
| Key setup | Generate → copy → share via AirDrop | Connect wallet — done |
| Key storage | Stored in `settings.sharedKey` | Derived on demand, never stored |
| Multi-user setup | Both members must receive the same key | Both sign the same challenge independently |
| Key compromise | Must regenerate and redistribute | Requires wallet compromise |
| Tie to identity | None | Cryptographically tied to NFT-holding wallet |

### What doesn't change

The sync providers (GitHub Gist, Dropbox, JSONBin, self-hosted) stay exactly as they are. The payload format doesn't change. The only difference is where the encryption key comes from. Users without a wallet continue to use the existing manual key model.

---

## Native app key management (iOS / macOS)

The native Hedgie app uses Apple's identity infrastructure to tie wallet access to the user's Apple account, with the seed phrase as the recoverable root.

### The seed phrase is the root

Rather than storing the raw private key, the app stores the **BIP-39 seed phrase** (12 or 24 words). The private key and wallet address are always derived from it via standard BIP-32/BIP-44 derivation. This means the full wallet can always be reconstructed from the phrase alone, independent of any Apple infrastructure.

### Generate or import

On first launch the user chooses:

- **Generate** — the app creates a fresh seed phrase. Recommended for new users with no existing wallet.
- **Import** — the user pastes an existing seed phrase from MetaMask or any BIP-39-compatible wallet. This is the path for users who already hold a Hedgie NFT on an existing wallet — the same wallet works across Open Hedgie (web) and the native app without minting again.

### Storage and identity binding

The seed phrase is stored in the **iOS Keychain with iCloud sync enabled**, scoped to the user's **Sign in with Apple** identifier:

- Sign in with Apple establishes identity — the Keychain item is tied to that stable user identifier
- iCloud Keychain syncs the item across all of the user's Apple devices, end-to-end encrypted
- A `SecAccessControl` flag requires **Face ID / Touch ID** to read the item — so physical device possession is required even after Keychain sync

The full access chain: **Apple ID proves identity → Keychain item scoped to that identity → biometrics gate the read.**

### Viewing the seed phrase (MFA-gated)

The seed phrase is never displayed by default. To reveal it the user must pass a multi-factor flow:

1. **Re-authenticate with Sign in with Apple** — confirms Apple identity
2. **Face ID / Touch ID** — confirms physical device possession
3. **App PIN** (optional, user-configured) — third factor for users who want it

All required factors must pass before the phrase is shown. This mirrors how Apple's own password manager reveals stored credentials.

### Recovery matrix

| Scenario | Recovery path |
|---|---|
| New device, Apple ID intact | Sign in with Apple → iCloud Keychain syncs → Face ID → wallet restored automatically |
| Apple ID lost | Enter seed phrase manually → wallet restored, no Keychain needed |
| Forgot seed phrase, Apple ID intact | MFA flow → app reveals seed phrase → write it down |
| Both Apple ID and seed phrase lost | Unrecoverable — inherent to self-custody |

The last row is by design. The MFA-gated seed phrase view exists specifically to prevent the "forgot seed phrase" case from becoming unrecoverable through app design failure rather than user choice.

### Relationship to Sign in with Apple

Sign in with Apple and Keychain storage are separate systems used together:

- **Sign in with Apple** — authenticates the user, provides a stable identifier, validates App Store purchase receipts
- **iCloud Keychain** — stores the seed phrase, scoped to the Sign in with Apple identifier, synced across devices

Neither depends on the other at the infrastructure level, but combining them means wallet recovery requires both Apple ID access and Keychain sync — a meaningful security improvement over Keychain alone.

---

## What this is not

- Not a subscription — the NFT is owned permanently
- Not an account — no Hedgie server holds identity data
- Not a replacement for Open Hedgie — the free, open-source budgeting app remains fully functional without Den features

---

**→ Next:** [[Community App]] — Community app

# Hedgie Community App

The Hedgie Community App is a separate web application — distinct from Open Hedgie — that serves as the hub for the Hedgehog Den NFT ecosystem. It brings together NFT trading, staking, and community participation in one place.

It is not a governance system. Nothing that happens here is binding. It is a community signal board and marketplace — a place for NFT holders and budgeters to trade, earn, and shape the direction of the project through open discussion and non-binding pulse checks.

---

## The three spaces

### 1. Marketplace

Buy, sell, and swap Hedgehog Den NFTs.

Since every Hedgie NFT carries identical utility (a Den license), the value difference between them is purely aesthetic — rarity of traits. Two trading modes coexist:

**1:1 swap** — list your hedgehog for a direct swap with another. No money changes hands. You like someone else's traits more than yours; they feel the same. A swap listing can specify any NFT or filter by trait (e.g. "will swap for any gold-spike hedgehog").

**Crypto sale** — list for a fixed price in ETH or a stablecoin (USDC/DAI). Buyers browse and purchase outright. Useful for rarer trait combinations that carry collectible premium above the baseline license value.

Listings can be open to either mode — the owner chooses. No order book; simple listing and fulfillment.

### 2. Staking hub

Stake your Hedgehog Den NFT to earn `$HEDGE` — the community participation token.

**Non-custodial staking** — the NFT stays in your wallet. The staking contract registers ownership and verifies it on-chain when distributing rewards. Your hedgehog remains visible in your wallet, listed on OpenSea if you choose, and continues to count for Den feature unlock on Open Hedgie.

**`$HEDGE` token** — a chain-native ERC-20 token deployed independently on each of the four supported networks. Staking your NFT on Base earns Base `$HEDGE`; staking on Arbitrum earns Arbitrum `$HEDGE`. Tokens stay on the chain where they were earned — no bridging required. The longer you stake, the more you accumulate. `$HEDGE` is a participation instrument, not a financial return instrument — it determines the weight of your signal in the community board.

**Staking dashboard** — shows current stake status, accumulated `$HEDGE`, emission rate, and estimated time to meaningful signal thresholds.

### 3. Community board

A non-binding signal board where the community expresses preferences, floats ideas, and exchanges knowledge. The team reviews community sentiment to inform decisions — nothing here triggers automatic execution.

#### Topic categories

| Category | What it's for |
|---|---|
| **Charitable giving** | Nominate organizations to receive a portion of mint and treasury proceeds; signal relative priority |
| **Development fund** | Community pulse on how much of the treasury should flow back to Open Hedgie core development |
| **Liquidity targets** | Signal on where to seed liquidity for the NFT collection and `$HEDGE` token |
| **Open polls** | Anything goes — seasonal topics, fun questions, community challenges |
| **Initiatives** | Community-submitted ideas others can rally behind, discuss, and build on |
| **Budgeter's exchange** | Budget strategies, category setups, savings challenges, community templates — no token weighting, open to all |

#### Participation weight

Signal weight is determined by community standing:

| Standing | Source |
|---|---|
| **NFT holder** | Owning any Hedgehog Den NFT — the floor for participation |
| **Staking power** | NFTs currently staked — rewards active, long-term community members |
| **Token balance** | Accumulated `$HEDGE` — rewards consistent participation over time |

All three stack. A long-term staker with accumulated tokens carries more signal weight than a brand new holder — but every NFT holder has a voice. Topics are visible to anyone; participation requires an NFT.

Signal weight is aggregated across all four chains. A user with staked NFTs on multiple chains accumulates weight from each.

Community signals also display a **per-chain breakdown**, color-coded by network:

> 1,486 total signal — 124 Ethereum · 847 Base · 312 Arbitrum · 203 Polygon

This makes each chain's community visible within the platform rather than flattening everything into a single anonymous number.

#### Topic format

Topics are open-ended rather than pass/fail. A topic can be:
- A **poll** — weighted multiple choice, results shown as community sentiment percentage
- A **signal** — open-ended expression of support or interest, not a yes/no question
- A **discussion thread** — community exchange with no quantified outcome
- An **initiative** — a community-submitted idea with a brief description; others can signal support or discuss

No quorum requirements, no binding thresholds, no automatic execution. The team reviews active topics and signals regularly and acts on community sentiment at their discretion.

---

## Technical architecture

The Community App is a separate web application — a standard React/Next.js frontend, not part of the Open Hedgie single HTML file.

### Smart contracts

Identical contracts are deployed independently on all four networks — no canonical chain, no cross-chain messaging required.

| Contract | Deployed on | Purpose |
|---|---|---|
| ERC-721 (Hedgehog Den) | Ethereum, Arbitrum, Base, Polygon | NFT collection with on-chain SVG and chain badge |
| ERC-20 (`$HEDGE`) | Ethereum, Arbitrum, Base, Polygon | Chain-native participation token — tokens stay on their origin chain |
| Staking registry | Ethereum, Arbitrum, Base, Polygon | Non-custodial staking — registers ownership, distributes chain-native `$HEDGE` |

### Cross-chain participation

There is no canonical governance chain. Participation in the community board is chain-agnostic — the Hedgie backend queries NFT ownership and `$HEDGE` balances across all four chains and aggregates them into a single participation weight before any signal is recorded. A user on Base and a user on Ethereum participate identically.

The backend already reads all four chains for Den feature unlock verification. Reading staking registries and `$HEDGE` balances is the same operation extended across all four deployments. No bridges, no cross-chain messaging, no bridge risk.

### Community board

Topic storage and discussion threads are off-chain — a lightweight backend stores post content. Participation weight is computed by the backend from all four chains at signal time. This keeps gas costs entirely out of everyday community interaction.

### Wallet connection

MetaMask, WalletConnect, and Coinbase Wallet supported — the same wallet used to hold the NFT and unlock Den features on Open Hedgie.

---

## Treasury

Mint proceeds flow to a multi-sig treasury wallet. The community board's charitable giving and development fund categories inform how the team allocates treasury funds — the community signals priorities, the team executes. Treasury activity is publicly visible on-chain.

---

## What this is not

- Not a DAO — no binding votes, no automatic contract execution from community outcomes
- Not a financial product — `$HEDGE` is a participation instrument, not an investment
- Not part of Open Hedgie — the budgeting app remains entirely separate; no Web3 dependencies added to `index.html` beyond the Den unlock flow

---

**→ Next:** [[Native Hedgie]] — Native Hedgie app

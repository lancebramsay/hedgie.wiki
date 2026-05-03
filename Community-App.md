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

**`$HEDGE` token** — an ERC-20 token earned at a configurable emission rate per staked NFT. The longer you stake, the more you accumulate. `$HEDGE` is a participation instrument, not a financial return instrument — it determines the weight of your signal in the community board.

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

| Contract | Purpose |
|---|---|
| ERC-721 (Hedgehog Den) | The NFT collection — deployed on Ethereum, Arbitrum, Base, and Polygon |
| ERC-20 (`$HEDGE`) | Governance participation token — earned by staking |
| Staking registry | Non-custodial staking — registers ownership, distributes `$HEDGE` rewards |

### Governance chain

Staking and `$HEDGE` token activity is anchored to a single **canonical governance chain** — Arbitrum is the leading candidate (low gas, mature EVM tooling, strong ecosystem). NFT ownership on all four chains (Ethereum, Arbitrum, Base, Polygon) is recognised for participation; cross-chain ownership is verified via the same Hedgie verification backend used for Den unlock.

### Community board

Topic storage and discussion threads are off-chain — a lightweight backend or decentralised alternative (e.g. Ceramic Network) stores post content. Signal weight is computed on-chain from staking registry and `$HEDGE` balance at time of participation. This keeps gas costs out of everyday community interaction.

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

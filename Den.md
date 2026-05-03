# Den

Den is the expanded financial planning feature set that extends Open Hedgie's budgeting model into debt management, savings goals, and long-term financial planning.

Den features are partially available today in Open Hedgie via the **Den Preview** opt-in toggle. The full feature set unlocks in **Phase 2** via NFT ownership on the web, and ships natively in the **Native Hedgie** app for iOS and macOS in Phase 3.

---

## Feature set

### Financing accounts and debt tracking

Den introduces structured financing accounts — loans, credit lines, leases, and other debt instruments — tracked alongside the monthly budget:

- **Account details** — balance, interest rate, term, and payoff timeline per account
- **Payment linking** — expense lines and recurring bills can be linked to a specific financing account
- **Payment history** — each linked receipt contributes to a running payoff timeline
- **Categories** — any category can be flagged as Den-linkable; the default Debts category is pre-configured

### Special event planning

Budget for vacations, trips, and one-off events separately from the monthly budget:

- Events draw from savings or temporary funding sources
- Planned splurges do not distort regular monthly spending reports
- Event budgets sit alongside the main budget without polluting category totals

### Surplus allocation

Turn consistent under-spending into deliberate wealth building:

- Automatically suggests or applies end-of-month leftover funds toward savings goals and portfolio contributions
- Configurable rules for how surplus is distributed across goals

---

## Den Preview (Open Hedgie — available now)

An optional **Den Preview** toggle in Settings → Den Preview enables early Den data features in Open Hedgie today:

- **Financing account tagging** — tag receipts as payments toward a specific loan, credit line, or lease; editable on existing receipts and recurring bill templates
- **Category types** — assign each category a type: Expense, Savings, or Investment; affects income remaining calculation and notification behavior

All Den Preview data is stored and synced in the cloud payload immediately. When the native Hedgie app launches, it reads this data natively — no retagging required.

**Category types in Open Hedgie today:**
- Income remaining excludes savings contributions — savings receipts stay liquid and do not reduce the figure
- Investment receipts (CDs, retirement, etc.) still count against income remaining — that money is genuinely unavailable
- Budget-warning notifications skip savings and investment categories

---

## Wallet asset tracking

When a wallet is connected for Den unlock, Den can read the wallet's on-chain balances and surface them alongside the household budget — entirely read-only. No transactions, no approvals, no signing beyond what NFT verification already requires.

### Supported assets

| Asset | Type | Display |
|---|---|---|
| **ETH** | Native currency | Balance + fiat equivalent via CoinGecko |
| **USDC** | Stablecoin | Balance + fiat equivalent (pegged to $1.00) |
| **USDT** | Stablecoin | Balance + fiat equivalent (pegged to $1.00) |
| **DAI** | Stablecoin | Balance + fiat equivalent (pegged to $1.00) |
| **`$HEDGE`** | Participation token | Token quantity only — no fiat price attached |

Fiat conversion for ETH uses the **CoinGecko API** (free tier). Stablecoins are displayed at face value. `$HEDGE` is a measure of community participation, not a financial asset — it is shown as a raw balance with no price attached.

Additional ERC-20 tokens can be added by entering a contract address, giving households flexibility to track other holdings relevant to their financial picture.

### Integration with Den features

Wallet balances map onto the existing category type system and inform Den planning features:

| Asset | Category type | How Den uses it |
|---|---|---|
| ETH | Investment | Tracked as a portfolio holding; feeds surplus allocation suggestions |
| USDC / USDT / DAI | Savings | Liquid on-chain savings visible alongside bank-account budget remaining |
| `$HEDGE` | — | Community standing shown in context; not included in budget calculations |

**Savings goals** — goals can be denominated in crypto. "Hold 0.5 ETH by September" tracks live progress against the wallet balance automatically.

**Surplus allocation** — monthly budget surplus can be tagged for crypto purchases. Den tracks the intention; the user executes the trade independently.

**Liquid runway** — stablecoin balances contribute to a household's total liquid position, giving a more complete picture of financial cushion than bank balance alone.

### Sync behaviour

On each sync, the app:

1. Queries live balances from the chain for all tracked assets
2. Compares them to the most recent stored snapshot
3. Surfaces a delta summary — "ETH +0.12 · USDC unchanged · $HEDGE +312"
4. Writes the new snapshot into the sync payload

Snapshots accumulate over time, building a balance history the same way receipts build a spending history. Each snapshot is small — a timestamp plus one entry per tracked asset — so even a year of weekly syncs adds only a few KB to the payload. Old snapshots are pruned by the same auto-prune retention window that applies to archived receipts.

Fiat values from CoinGecko are stored at snapshot time for ETH, creating a rudimentary price history for portfolio tracking. `$HEDGE` stores token quantity only with a null fiat field.

### What it does not do

- Initiate any transaction or move any funds
- Display a price for `$HEDGE`
- Access any asset the wallet has not explicitly been queried for

### Schema additions

| Field | Location | Purpose |
|---|---|---|
| `walletTrackedAssets[]` | Payload `data` | User-configured list of tracked assets (contract address, symbol, label, category type) |
| `walletSnapshots[]` | Payload `data` | Timestamped balance snapshots — one entry per sync; each snapshot contains per-asset balance and fiat value (null for `$HEDGE`) |
| `cryptoGoals[]` | Payload `data` | Savings goals denominated in crypto (asset, target amount, target date) |

Example snapshot entry:

```json
{
  "ts": 1746273600,
  "assets": [
    { "symbol": "ETH",   "balance": "0.38", "fiat": 1240.50 },
    { "symbol": "USDC",  "balance": "500.00", "fiat": 500.00 },
    { "symbol": "HEDGE", "balance": "847",  "fiat": null }
  ]
}
```

---

## Schema compatibility

Open Hedgie already includes forward-compatible schema fields that Den will populate:

| Field | Location | Purpose |
|---|---|---|
| `financing[]` | Payload `data` | Array of financing account objects |
| `savingsGoals[]` | Payload `data` | Array of savings goal objects |
| `category.type` | Category object | Type label: expense, savings, or investment |
| `category.financing` | Category object | Flags a category as Den-linkable |
| `receipt.financeId` | Receipt | Links a logged receipt to a financing account |
| `expense.financeId` | Expense line | Links a planner expense to a financing account |
| `recurringBill.financeId` | Recurring bill | Links a recurring payment to a financing account |

Open Hedgie and the native Hedgie app share sync payloads — a household can have one member on Open Hedgie and another on the native app without data loss or retagging.

---

**→ Next:** [[NFT Licensing]] — NFT licensing & Den unlock

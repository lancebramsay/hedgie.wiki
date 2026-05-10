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

An optional **Den Preview** toggle in Settings → Den Preview unlocks the full Den tab in Open Hedgie. All Den data is stored and synced in the cloud payload immediately and will be read natively by the Hedgie app — no retagging required.

### Liabilities

Track financing accounts (loans, credit lines, leases, and other debt) alongside your budget:

- **Account details** — original balance, current balance, interest rate, term (months), start date
- **Asset value** — optional field for equity-building accounts (mortgage, auto loan). Enter the current market value of the underlying asset; equity shown in the net worth pie = max(0, asset value − current balance). Leave blank for pure liabilities (student loan, personal loan) — these reduce net worth without adding an offsetting asset
- **Payoff estimate** — calculated automatically via amortization formula; simple division for 0% accounts
- **Budget line link** — connect each account to a planner expense line for cross-reference
- **Receipt tagging** — tag receipts as payments toward a financing account from the log form

### Portfolio

Track investment positions grouped by type (Stock, ETF, Crypto, CD/Savings, Other):

- **Symbol and name** — ticker and display label per position
- **Units / shares** — quantity held (manual supplement; receipt-linked purchases add to this automatically)
- **Cost basis** — total amount paid (manual supplement; receipt-linked purchases contribute automatically)
- **Purchase date** — optional; used as the effective start date for performance chart calculations when no receipt dates are available
- **Current price** — updated manually or via price feed; staleness indicator (△) appears when the price hasn't been refreshed today
- **Gain/loss** — shown per position and per group (amount and percentage), incorporating all receipt-derived and manually entered values

**CD / Savings type** — enter principal ($), APY (%), and deposit date instead of units and price. Current value is calculated automatically via compound interest (`principal × (1 + apy/100)^years`). CD entries are excluded from gain/loss calculations.

**Receipt-linked purchases** — tag any receipt as a purchase of a portfolio position from the Log Receipt form. The receipt amount automatically contributes to the position's cost basis; the units field on the receipt captures how many shares or tokens were acquired. Linked receipts appear in a **Purchases from receipts** list under the position's detail fields. When receipts are present, the manual units and cost basis fields are labelled "Additional units" and "Additional basis" — they supplement receipt-derived totals rather than replace them. All portfolio values (position card, group header, Net Worth pie, Portfolio Mix pie, metrics row) reflect the combined effective totals.

### Savings goals

Named savings targets with progress tracking:

- Current saved amount and target amount
- Progress bar, percentage to goal, and remaining balance
- Optional link to a budget expense line

### Net worth summary

Three visual cards appear at the top of the Den tab, followed by the detail sections below.

**Metrics row** — prominent boxes showing Net worth, Total assets, Total debt, and Portfolio G/L (when cost basis is available).

**Net Worth** — donut pie chart summarising total worth by asset class:

| Segment | Source |
|---|---|
| Equity | max(0, asset value − current balance) for equity-building accounts only |
| Stocks | Units × current price |
| ETFs | Units × current price |
| Crypto | Units × current price |
| CD / Savings | Compound interest value of CD/Savings positions |
| Other | Units × current price |
| Savings Goals | Sum of current saved amounts across all savings goals |

Equity-building accounts (mortgage, auto loan) carry an optional **Asset value** field. Only accounts with an asset value set contribute to the asset side of the balance sheet. Pure liabilities — student loans, personal loans — leave this blank and reduce net worth without adding an offsetting asset.

Net worth = total assets − total liabilities.

**Portfolio Mix** — a second donut pie chart showing the composition of the investment portfolio (stocks, ETFs, crypto, CD/savings, other) independently of the net worth chart.

### Price feed

Fetch live stock and crypto prices without leaving the app. Configure in **Settings → Den Preview → Price Feed**:

| Provider | Asset types | Key required | Rate limit |
|---|---|---|---|
| CoinGecko | Crypto only | No | Public API |
| Finnhub | Stocks + crypto | Yes (free at finnhub.io) | 60 req/min |
| Twelve Data | Stocks + crypto | Yes (free at twelvedata.com) | 800 req/day |
| Alpha Vantage | Stocks + crypto | Yes (free at alphavantage.co) | 25 req/day |

When a provider is active, each portfolio position shows a **price ID** field — the CoinGecko coin slug (e.g. `bitcoin`), exchange-prefixed symbol for Finnhub (e.g. `BINANCE:BTCUSDT`), or standard ticker (e.g. `AAPL`) for other providers. Defaults to the position's ticker symbol if left blank.

Click **↺ Refresh prices** in the Portfolio card to fetch all positions at once.

**Security:** API keys are stored in device `localStorage` only. They are never included in cloud sync payloads and are not visible to other household members.

### Performance chart

A trading-style line chart showing aggregate portfolio value over time. Appears automatically when at least one stock, ETF, or crypto position is in the portfolio and a price feed is configured.

- **Aggregate view** — all eligible positions are fetched in parallel and summed by date; the chart shows total portfolio value, not individual positions
- **Range buttons** — 1D, 1W, 1M, 3M, 6M, 1Y; switching between ranges is instant after the first load — data is filtered client-side from a single cached fetch
- **Purchase-date-aware** — every range respects each position's purchase date; a position contributes $0 to the aggregate total before the date it was bought, so the chart accurately reflects when each asset entered the portfolio
- **1D intraday** — the 1D range fetches hourly data (CoinGecko: 5-min intervals; Finnhub: 60-min candles; Twelve Data: 24 hourly bars; Alpha Vantage: intraday for equities, last 2 daily closes for crypto)
- **Caching** — daily history (1W–1Y) and intraday (1D) are cached separately per session; no extra API calls on range switches; cache invalidates on provider change, symbol/price ID edit, purchase date change, position add/delete, or after Refresh Prices
- **Auto-reload** — chart refreshes automatically after Refresh Prices completes

### Category types

Assign each category a type — Expense, Savings, or Investment — to affect budget calculations and notifications:

- **Savings** — receipts in savings categories stay liquid and do not reduce income remaining
- **Investment** — receipts (CDs, retirement, etc.) still count against income remaining; that money is genuinely unavailable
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

## Stock and investment portfolio tracking

Den can track equity holdings alongside crypto wallet balances, feeding the same snapshot model and Investment category type. The data source differs by platform.

### Native app — FinanceKit

The native Hedgie app uses **FinanceKit** (introduced in iOS 17) to read financial account data synced with the Apple Stocks app and Apple Wallet. The user grants access once — the same permission model as HealthKit — and Den reads actual brokerage holdings, balances, and transaction history from linked accounts automatically. No manual ticker entry, no API key, no third-party dependency.

FinanceKit is a native-only framework and is not available to web apps.

### Web app — manual entry + price feed

On Open Hedgie, the user enters ticker symbols and share quantities manually. An optional **Purchase date** field anchors each position in time for the Performance chart's Since purchase range. Live prices are fetched on demand via the **Price Feed** configured in Settings → Den Preview. Four providers are supported: CoinGecko (crypto, free, no key), Finnhub, Twelve Data, and Alpha Vantage. Prices update the position's `currentPrice` field and stamp `lastPriceUpdate` for staleness tracking.

**CD / Savings** positions are a special type: enter principal, APY, and deposit date instead of units and price. Current value is calculated automatically via compound interest and updated on each render — no price feed required.

### Supported holding types

| Type | Examples | Price source |
|---|---|---|
| Equities | Individual stocks | FinanceKit (native) / Alpha Vantage or Finnhub (web) |
| ETFs | Index funds, sector funds | Same as equities |
| Mutual funds | Retirement funds, managed funds | Same as equities |

### Integration with Den features

All equity holdings map to the **Investment** category type:

- **Surplus allocation** — monthly budget surplus can be tagged toward a specific holding or investment account; Den tracks the intention, the user executes independently
- **Savings goals** — goals can be denominated in shares or fiat value ("reach $10,000 in index funds by December")
- **Portfolio snapshot history** — holdings are captured at each sync, building a timeline of portfolio value over time

### A note on market hours

Stock prices only update during trading sessions. A sync outside market hours stores the most recent closing price. The snapshot timestamp makes clear when the price was captured. Crypto prices (via CoinGecko) update continuously since crypto markets run 24/7.

### Sync behaviour

Portfolio snapshots follow the same pattern as wallet snapshots:

1. Fetch current prices for all tracked holdings (FinanceKit or price API)
2. Compare to most recent stored snapshot
3. Surface delta — "AAPL +$42.10 · VTI +$18.30 since last sync"
4. Write new snapshot to payload

FinanceKit data and manually entered holdings are merged into a single snapshot so the sync payload stays unified regardless of platform.

### Schema additions

| Field | Location | Purpose |
|---|---|---|
| `portfolioHoldings[]` | Payload `data` | User-configured or FinanceKit-sourced list of tracked holdings (ticker, quantity, label, account) |
| `portfolioSnapshots[]` | Payload `data` | Timestamped portfolio value snapshots — one entry per sync; each contains per-holding price and fiat value |
| `investmentGoals[]` | Payload `data` | Savings/investment goals denominated in fiat or shares (ticker, target value, target date) |

Example snapshot entry:

```json
{
  "ts": 1746273600,
  "holdings": [
    { "ticker": "AAPL", "shares": 10, "price": 189.50, "fiat": 1895.00 },
    { "ticker": "VTI",  "shares": 5,  "price": 268.20, "fiat": 1341.00 }
  ]
}
```

---

## Schema compatibility

Open Hedgie already includes forward-compatible schema fields that Den will populate:

| Field | Location | Purpose |
|---|---|---|
| `financing[]` | Payload `data` | Array of financing account objects (loan, credit, lease, other) |
| `investments[]` | Payload `data` | Array of investment positions (stock, ETF, crypto, other) |
| `savingsGoals[]` | Payload `data` | Array of savings goal objects |
| `category.type` | Category object | Type label: expense, savings, or investment |
| `category.financing` | Category object | Flags a category as Den-linkable |
| `receipt.financeId` | Receipt | Links a logged receipt to a financing account |
| `receipt.investmentId` | Receipt | Links a logged receipt to a portfolio position (purchase) |
| `receipt.investmentUnits` | Receipt | Units / shares acquired in the linked portfolio purchase |
| `expense.financeId` | Expense line | Links a planner expense to a financing account |
| `recurringBill.financeId` | Recurring bill | Links a recurring payment to a financing account |

Open Hedgie and the native Hedgie app share sync payloads — a household can have one member on Open Hedgie and another on the native app without data loss or retagging.

---

**→ Next:** [[NFT Licensing]] — NFT licensing & Den unlock

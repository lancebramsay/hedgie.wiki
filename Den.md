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

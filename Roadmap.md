# Roadmap

---

## Open Hedgie (current)

Open Hedgie is the stable, free, open-source web edition. It is a complete household budgeting tool and will continue to receive maintenance updates and bug fixes.

Current stable: **v1.8.4**

Feature development on Open Hedgie will continue with a focus on:
- Stability and performance
- Sync reliability improvements
- Notification and reporting enhancements
- Schema additions that maintain backward compatibility

### Den Preview (opt-in)

Open Hedgie includes an optional **Den Preview** toggle in Settings that enables early Den data features:

- **Financing account tagging** — tag receipts as payments toward a specific loan, credit line, or lease
- **Category types** — assign each category a type: Expense, Savings, or Investment

Category types are live in Open Hedgie today — income remaining excludes savings contributions (savings stays liquid) but still counts investment receipts since that money is genuinely unavailable; budget-warning notifications skip savings and investment categories. All Den Preview data is stored and synced in the cloud payload immediately, ready for the native app to read on day one.

---

## Hedgie (native app — planned)

A future **Hedgie** native app is planned for iOS and macOS, built with SwiftUI and CloudKit sync. The native app will target users who want deeper Apple ecosystem integration and expanded financial planning features.

Planned native features include:

### Den — debt and financing tracker

The Den feature set extends Open Hedgie's budgeting model with structured financing accounts:

- **Financing accounts** — loans, lines of credit, leases, and other debt instruments with balance, interest rate, term, and payoff tracking
- **Payment linking** — expense lines and recurring bills in the Debts category (and any custom category with `financing: true`) can be linked to a specific financing account
- **Payment history** — each linked receipt contributes to a payoff timeline for the financing account

### Schema compatibility

Open Hedgie already includes forward-compatible schema fields that Den will populate:

| Field | Location | Purpose |
|---|---|---|
| `financing[]` | Payload `data` | Array of financing account objects (empty until Den Preview is used) |
| `savingsGoals[]` | Payload `data` | Array of savings goal objects |
| `category.type` | Category object | Type label: expense, savings, or investment |
| `category.financing` | Category object | Flags a category as Den-linkable |
| `receipt.financeId` | Receipt | Links a logged receipt to a financing account |
| `expense.financeId` | Expense line | Links an expense to a financing account |
| `recurringBill.financeId` | Recurring bill | Links a recurring payment to a financing account |

This means Open Hedgie and Hedgie native will share sync payloads — a household can have one member on Open Hedgie and another on the native app without data loss.

---

## Naming

| Product | Platform | Cost | Sync |
|---|---|---|---|
| **Open Hedgie** | Web (any browser) | Free, open-source | JSONBin, Gist, self-hosted, Dropbox |
| **Open Hedgie + Den** | Web (any browser) | NFT unlock (Ethereum) | Same as above |
| **Hedgie** (planned) | iOS / macOS native | Paid (App Store IAP) | CloudKit |

Den feature unlocking uses platform-appropriate licensing on each surface — see [[NFT-Licensing]] for the full technical direction.

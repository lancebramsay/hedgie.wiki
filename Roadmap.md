# Roadmap

---

## Open Hedgie (current)

Open Hedgie is the stable, free, open-source web edition. It is a complete household budgeting tool and will continue to receive maintenance updates and bug fixes.

Current stable: **v1.5.8**

Feature development on Open Hedgie will continue with a focus on:
- Stability and performance
- Sync reliability improvements
- Notification and reporting enhancements
- Schema additions that maintain backward compatibility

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
| `financing[]` | Payload `data` | Array of financing account objects (empty in Open Hedgie) |
| `category.financing` | Category object | Flags a category as Den-linkable |
| `expense.financeId` | Expense line | Links an expense to a financing account |
| `recurringBill.financeId` | Recurring bill | Links a recurring payment to a financing account |

This means Open Hedgie and Hedgie native will share sync payloads — a household can have one member on Open Hedgie and another on the native app without data loss.

---

## Naming

| Product | Platform | Cost | Sync |
|---|---|---|---|
| **Open Hedgie** | Web (any browser) | Free, open-source | JSONBin, Gist, self-hosted, Dropbox |
| **Hedgie** (planned) | iOS / macOS native | Paid (App Store) | CloudKit |

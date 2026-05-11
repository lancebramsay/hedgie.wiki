# Budget Planner

The Budget planner tab is where you set up your financial plan — income sources, expense lines, and categories. The monthly report and notifications all derive from what you set here.

---

## Income sources

Tap **+ Add source** to add an income entry with a label and monthly amount. Common examples: salary, freelance income, rental income, side income.

All income sources are summed into your **total monthly income**, shown in the flow summary at the top of the planner.

---

## Expense lines

Expense lines are organized by category. Each line has:

| Field | Options |
|---|---|
| **Name** | Label for the expense (e.g. "Rent", "Netflix", "Car payment") |
| **Amount** | The cost |
| **Frequency** | **Mo** (monthly), **Yr** (yearly ÷ 12), or **N** (every N months ÷ N) |
| **Priority** | **H** High, **M** Medium, **L** Low |

All frequencies are converted to a **monthly equivalent** automatically. The budget flow summary, category totals, and Hibernation View all use these monthly equivalents.

### N — custom interval frequency

Selecting **N** reveals a number input. Enter the number of months between payments (2–24). The monthly equivalent is amount ÷ N.

Category cards with any non-monthly expense lines show a **· interval items** label as a reminder.

Tap **+ Add expense** at the bottom of any category to add a line. Tap **×** to remove one.

Priority affects how the **rainy day buffer** is distributed — higher priority categories receive a larger share.

### Set aside monthly

Yearly and custom-interval expense lines show a **Set aside monthly towards this expense** checkbox. When checked, the line is included in the **Bill set-aside** total — the amount you need to put aside each month so the lump sum is ready when the bill comes due. Uncheck it for expenses billed in installments to avoid double-counting.

---

## Recurring bill coverage

Each category card shows a **Recurring bills** summary row when any recurring bills are assigned to that category. This row compares actual committed bill spending against the budgeted amount:

| Indicator | Meaning |
|---|---|
| **$X/mo ✓** (green) | Total monthly equivalent of recurring bills is within the category budget |
| **$X/mo · $Y over** (amber) | Recurring bills exceed the category budget — consider increasing the budget |

---

## Budget flow summary

A summary bar shows total income → total expenses → surplus or deficit. The bar turns amber when expenses exceed 85% of income, red when over income.

---

## Rainy day buffer

Your monthly surplus is distributed across categories as a reserve, weighted by priority and monthly cost. This is a planning guide — not a rule enforced by the app.

---

## Managing categories

Tap **Manage categories** to expand the category manager.

### Default categories

The six default categories cannot be removed, but their colors are customizable:

- 🏠 Home
- 🚗 Transportation
- 🛍 Shopping
- 🔧 Services
- 💳 Debts
- 💰 Savings

### Custom categories

- **+ Add category** — creates a new custom category
- **Rename** — click the name and type directly
- **Change color** — click the color swatch
- **Assign type** — Expense, Savings, or Investment (visible when Den Preview is enabled)
- **Reorder** — use the ↑↓ arrows
- **Remove** — click **×** (receipts in that category move to Shopping)

### Reset to defaults

Restores the original six categories and their default colors. Custom categories are removed.

---

## Export and backup

Backup, restore, and export options live in **Settings → Data** — tap the **Export & backup →** link at the bottom of the planner to jump there directly.

| Action | What it does |
|---|---|
| **Save local** | Downloads a timestamped `.json` backup file |
| **Restore local** | Loads any Open Hedgie `.json` backup |
| **Export decrypted backup** | Exports plain JSON regardless of encryption state |
| **Export CSV** | Downloads the budget plan as a `.csv` file |
| **Copy for Sheets** | Copies tab-separated data ready to paste into Google Sheets or Excel |
| **Export archived receipts** | Downloads a CSV of all archived receipt data |

See [[Data Management]] for details on auto-archive, retention, and the data health panel.

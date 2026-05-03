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

All frequencies are converted to a **monthly equivalent** automatically. Yearly and N-month items show their monthly equivalent in the rightmost column. The budget flow summary, category totals, and Hibernation View all use these monthly equivalents.

### N — custom interval frequency

Selecting **N** reveals a number input below the toggle. Enter the number of months between payments (2–24) — this is the number of months between payments. The monthly equivalent is calculated as amount ÷ N.

> Hover over the **N** button to see a reminder tooltip.

Category cards that contain any non-monthly expense lines display a **· interval items** label next to the category name as a reminder.

Tap **+ Add expense** at the bottom of any category section to add a line. Tap **×** to remove one.

Priority affects how the **rainy day buffer** is distributed — higher priority categories receive a larger share of the surplus.

### Set aside monthly

Yearly and custom-interval expense lines show a **Set aside monthly towards this expense** checkbox. When checked, the line is included in the **Bill set-aside** total — the amount you need to put aside each month so the lump sum is ready when the bill comes due. Uncheck it for expenses that are billed in installments (e.g. a car payment already billed monthly) so they aren't double-counted.

---

## Recurring bill coverage

Each category card shows a **Recurring bills** summary row below its expense lines whenever any recurring bills (from the Log receipt tab) are assigned to that category. This row compares your actual committed bill spending against your budgeted amount:

| Indicator | Meaning |
|---|---|
| **$X/mo ✓** (green) | Total monthly equivalent of recurring bills is within the category budget |
| **$X/mo · $Y over** (amber) | Recurring bills exceed the category budget by $Y/mo — consider increasing the budget |

The monthly equivalent shown includes all recurring bill types: monthly, yearly (÷ 12), and custom interval (÷ N).

---

## Budget flow summary

A summary bar shows:
- **Total income** → **Total expenses** → **Surplus / deficit**
- The bar turns amber when expenses exceed 85% of income, red when over income

---

## Rainy day buffer

Your monthly surplus (income minus all expense lines) is distributed across categories as a reserve, weighted by priority and actual monthly cost. This is a planning guide showing where extra money could go — not a rule enforced by the app.

---

## Managing categories

Tap **Manage categories** to expand the category manager.

### Default categories

The six default categories cannot be removed but their colors are customizable. Each has a pre-assigned type: Home, Transportation, Shopping, Services, and Debts are **Expense**; Savings is **Savings**.

- 🏠 Home
- 🚗 Transportation
- 🛍 Shopping
- 🔧 Services
- 💳 Debts
- 💰 Savings

### Custom categories

- **+ Add category** — creates a new custom category
- **Rename** — click the name on any custom category and type directly
- **Change color** — click the color swatch next to any category
- **Assign type** — use the type selector (Expense, Savings, Investment) to classify the category; visible when Den Preview is enabled in Settings
- **Reorder** — use the ↑↓ arrows
- **Remove** — click **×** (any receipts in that removed category are moved to Shopping)

### Reset to defaults

The **Reset to defaults** button restores the original six categories and their default colors. Custom categories are removed. Any receipts tagged to a removed custom category are moved to Shopping.

---

## Save and export

| Button | What it does |
|---|---|
| **Save local** | Downloads a timestamped `.json` backup file |
| **Restore local** | Loads any Open Hedgie `.json` backup |
| **Export CSV** | Downloads your budget plan as a `.csv` file |
| **Copy for Sheets** | Copies tab-separated data ready to paste into Google Sheets or Excel |

---

## Support Open Hedgie

A **Support Open Hedgie** button appears at the bottom of the planner (and on all three tabs) linking to the Liberapay donation page. Open Hedgie is free and open-source — contributions help sustain continued development.

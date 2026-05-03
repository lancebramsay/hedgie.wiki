# Log Receipt

The Log receipt tab is your day-to-day view for capturing purchases as they happen.

---

## Logging a purchase

| Field | Notes |
|---|---|
| **Category** | Pick from your active categories. The last-used category is remembered. |
| **Amount ($)** | Dollar amount. Decimals supported. |
| **Vendor / store** | Optional but recommended — Open Hedgie remembers vendors automatically. |
| **Note** | Optional freeform note (e.g. "weekly grocery run"). |
| **Date** | Defaults to today. Tap to change. |
| **Recurring** | **One-time** (default), **Monthly**, **Yearly**, or **Custom**. |

Tap **Add to log** to save. The form resets and is ready for the next entry.

---

## Vendor memory

Once you log a purchase at a vendor, Open Hedgie remembers the name and the category. Next time you start typing that vendor's name, it auto-suggests and pre-fills the category — tapping the suggestion fills both fields instantly.

Vendor memory is stored per-device and synced in the cloud payload when sync is enabled.

---

## Recurring bills

Toggle any receipt to one of three recurring modes before saving:

### Monthly
Set the **day of the month** the bill is due. Open Hedgie auto-logs the bill on or after that day each time you open the app in a new month. Bills set to day 29, 30, or 31 are clamped to the last day of shorter months.

### Yearly
Set the **month and day** the bill is due each year (e.g. June 15 for an annual insurance premium). Open Hedgie auto-logs the bill once per calendar year on or after that date.

### Custom
Enter the **number of months between payments** (2–24). Open Hedgie tracks when the bill was last logged and auto-logs the next occurrence once that many months have passed. Use this for quarterly (3), semi-annual (6), or any other irregular cadence.

All recurring entries display a purple badge showing the frequency — **↺ recurring** for monthly, **↺ yearly**, **↺ every 6mo**, etc.

**Notes on recurring bills:**
- Auto-logging runs once per period — opening the app multiple times in the same period won't duplicate entries
- Recurring bills appear in the upcoming bills notification within your configured reminder window, including the monthly set-aside amount
- Bills can be deleted from within the receipt edit form — past receipts are kept, future auto-logging stops

---

## Filtering receipts

Use the **category pill filters** above the receipt list to show only receipts from one category. The **All** pill (selected by default) shows everything.

Use the **month selector** in the top-right of the receipt list to browse any past month's receipts.

---

## Exporting receipts

Tap **Export CSV** to download the current month's receipts as a `.csv` file compatible with Excel, Google Sheets, and Numbers.

To export receipts from a past month, use the month selector to navigate there first, then export.

---

## Editing a receipt

Tap the **✏️ pencil button** on any receipt row to expand an inline edit form. All fields are editable: category, amount, vendor, note, and date.

- Tap **Save** to apply changes
- Tap **Cancel** to discard

**Editing a recurring receipt** shows additional fields depending on the bill type:
- **Monthly** — due day field; saving updates the template so future auto-logged entries use the new values
- **Yearly** — month and day selectors; saving updates the annual due date
- **Custom** — interval field (months between payments); saving updates the cadence

If Den Preview is enabled, a **Payment Towards** field also appears on recurring receipt edits — changing it updates the bill template so all future auto-logged receipts carry the same financing tag.

A purple info banner shows the bill type and the recommended monthly set-aside (amount ÷ interval).

**Delete recurring bill** — visible only on recurring receipt rows. Removes the bill template so it stops auto-logging in future periods. Existing past receipts are kept and just lose the recurring badge.

---

## This month's summary metrics

Metric cards appear below the log form:

| Metric | Description |
|---|---|
| **Spent [month]** | Total spent for the selected month |
| **Total budgeted** | Sum of all expense line monthly equivalents |
| **Budget used** | Percentage of total budget consumed — green below 80%, amber at 80–99%, red at 100%+ |
| **Income remaining** | Total income minus all non-savings spending — green when positive, red when over |
| **Bill set-aside** | Monthly provision needed across all non-monthly planner expenses marked "Set aside monthly" — green when income remaining ≥ 120% of the set-aside total, amber at 100–120%, red below 100% |

---

## Receipt notes

Long notes are truncated in the receipt list. Tap the note text to expand it inline and read the full content. Tap again to collapse.

---

**→ Next:** [[Monthly Report]] — Monthly budget report

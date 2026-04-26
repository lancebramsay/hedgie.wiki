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
| **Recurring** | Toggle to **Monthly** to set up a recurring bill. |

Tap **Add to log** to save. The form resets and is ready for the next entry.

---

## Vendor memory

Once you log a purchase at a vendor, Open Hedgie remembers the name and the category. Next time you start typing that vendor's name, it auto-suggests and pre-fills the category — tapping the suggestion fills both fields instantly.

Vendor memory is stored per-device and synced in the cloud payload when sync is enabled.

---

## Recurring bills

Toggle any receipt to **Monthly** before saving to mark it as a recurring bill. You'll also set the **day of the month** it's due.

Open Hedgie auto-logs recurring bills on or after their due date each time you open the app in a new month. Recurring entries display a purple **↺ recurring** badge.

**Notes on recurring bills:**
- Bills set to day 29, 30, or 31 are automatically clamped to the last day of shorter months
- Auto-logging only runs once per month — opening the app multiple times in the same month won't duplicate entries
- Recurring bills show up in the upcoming bills notification within your configured reminder window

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

**Editing a recurring receipt** also shows the **due day** field. Saving updates the recurring bill template so future auto-logged entries use the new values.

**Delete recurring bill** — visible only on recurring receipt rows. Removes the bill template so it stops auto-logging in future months. Existing past receipts are kept and just lose the recurring badge.

---

## This month's summary metrics

Four metric cards appear below the log form:

| Metric | Description |
|---|---|
| **Spent [month]** | Total spent for the selected month |
| **Total budgeted** | Sum of all expense line monthly equivalents |
| **Budget used** | Percentage of total budget consumed — green below 80%, amber at 80–99%, red at 100%+ |
| **Income remaining** | Total income minus all non-savings spending — green when positive, red when over |

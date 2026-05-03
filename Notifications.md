# Notifications

Open Hedgie has a built-in notification system that surfaces budget alerts, sync reminders, and custom rules. The bell icon in the tab bar shows a badge when there are active notifications.

---

## Badge color

The badge color reflects the **highest-priority** active notification in the queue:

| Color | Urgency |
|---|---|
| 🔴 Red | High |
| 🟡 Amber | Medium |
| 🟢 Green | Low |
| 🔵 Blue | Info / Heads up |

---

## Built-in notification types

| Icon | Name | Urgency | When it fires |
|---|---|---|---|
| 📅 | Upcoming recurring bill | High | A recurring bill (monthly, yearly, or custom interval) is due within your reminder window — shows the due date and recommended monthly set-aside |
| 🔴 | Budget warning | Medium | A category has reached 80% or more of its monthly budget (expense categories only — savings and investment categories are exempt) |
| ☁️ | Sync staleness | Low | No cloud sync push in 7+ days with a provider configured |
| ↓ | Sync prompt | Info | Session opened with no local data and a sync provider is configured |
| 💾 | Monthly local backup reminder | Info | 1st of the month and data exists — reminder to save a local backup |
| ✏️ | Logging nudge | Low | Past day 20, budget data exists, but no receipts logged yet this month |

---

## Toggling built-in notifications

Settings → **Notifications** → toggle any type on or off individually.

You can also set your **bill reminder window** — 1 week or 2 weeks before a bill is due.

---

## Dismissing notifications

- Tap **×** on any notification to dismiss it for the current session
- Tap **Dismiss all** to clear all active notifications
- Dismissed notifications reappear next session if the triggering condition is still true (except bill notifications — monthly bills dismiss per-month, yearly bills dismiss per-year, custom-interval bills dismiss per-occurrence)

---

## Custom notifications

Build your own alert rules based on your spending patterns.

### Creating a rule

Settings → **Notifications** → **Custom notifications** → **+ Add**

Each rule has:

| Setting | Options |
|---|---|
| **Label** | Name shown in the notification (e.g. "Leisure over $150") |
| **Urgency** | Low, Medium, or High |
| **Join** | **AND** — all conditions must match / **OR** — any condition matches |
| **Conditions** | Up to 3 conditions |

### Available condition fields

| Field | Operators | Notes |
|---|---|---|
| Receipt category | is / is not | |
| Vendor | is / is not / contains | |
| Receipt amount ($) | exceeds / is under | Matches any single receipt |
| Receipt note | contains | Matches if any receipt has that text in its note |
| Logged by | is / is not / contains | |
| Month total spent ($) | exceeds / is under | Sum of all receipts this month |
| Month total by category ($) | exceeds / is under | Sum for one category + category picker |
| Receipt count this month | exceeds / is under | |
| Category budget used (%) | exceeds / is under | Percentage of category budget used + category picker |
| Days since last receipt | exceeds | |
| Expense line amount ($) | exceeds / is under | Matches any planned expense line |
| **Note keyword total ($)** | **exceeds / is under** | **Sum of receipts whose note contains a keyword — enter the keyword and a dollar threshold** |

**Note keyword total** example: keyword `groceries`, exceeds `$500` — fires when the combined total of all receipts with "groceries" in the note field exceeds $500 for the month. Useful for tracking spending tagged by note rather than category.

### Managing rules

Saved rules appear in the Custom notifications section. Each rule can be:
- **Toggled on/off** without deleting
- **Edited** inline
- **Deleted** with the × button

---

## Notification sort order

Notifications are always sorted by urgency: High → Medium → Low → Info. Within the same urgency level, they appear in the order they were added.

---

**→ Next:** [[PWA Install]] — Install to home screen
